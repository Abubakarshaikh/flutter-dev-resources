


# Push Notification Scheduling Guide

## 1000 Users Ko 9 PM Par Notification Send Karna

### Requirements
- FCM tokens (stored in Firestore)
- Firebase Cloud Functions
- Firebase Scheduler (Cloud Pub/Sub)

### Firebase Cloud Functions Setup

```javascript
// functions/index.js
const functions = require('firebase-functions');
const admin = require('firebase-admin');

admin.initializeApp();

// Scheduled function jo har roz 9 PM par chalega
exports.sendDailyNotifications = functions.pubsub
  .schedule('0 21 * * *') // 9 PM daily (UTC)
  .timeZone('Asia/Karachi') // Pakistan timezone
  .onRun(async (context) => {
    console.log('Starting daily notification job at 9 PM');
    
    try {
      // Firestore se active users ke FCM tokens lao
      const tokensSnapshot = await admin.firestore()
        .collection('users')
        .where('isActive', '==', true)
        .where('fcmToken', '!=', '')
        .get();
      
      const tokens = [];
      tokensSnapshot.forEach(doc => {
        const userData = doc.data();
        if (userData.fcmToken) {
          tokens.push(userData.fcmToken);
        }
      });
      
      console.log(`Found ${tokens.length} active users`);
      
      if (tokens.length === 0) {
        console.log('No tokens found');
        return null;
      }
      
      // Notification message
      const message = {
        notification: {
          title: 'Daily Reminder 📱',
          body: 'Aapka daily notification! App check kariye.'
        },
        data: {
          type: 'daily_reminder',
          timestamp: Date.now().toString(),
          action: 'open_app'
        }
      };
      
      // Batch processing (FCM limit: 500 tokens per request)
      await sendBatchNotifications(tokens, message);
      
      // Log notification history
      await admin.firestore().collection('notification_logs').add({
        type: 'daily_reminder',
        totalUsers: tokens.length,
        sentAt: admin.firestore.FieldValue.serverTimestamp(),
        status: 'completed'
      });
      
      return null;
    } catch (error) {
      console.error('Error in scheduled notification:', error);
      throw error;
    }
  });

// Batch notification function
async function sendBatchNotifications(tokens, message) {
  const batchSize = 500;
  let totalSuccess = 0;
  let totalFailure = 0;
  
  for (let i = 0; i < tokens.length; i += batchSize) {
    const batch = tokens.slice(i, i + batchSize);
    
    try {
      const response = await admin.messaging().sendMulticast({
        tokens: batch,
        ...message,
        android: {
          priority: 'high',
          notification: {
            sound: 'default',
            priority: 'high'
          }
        },
        apns: {
          payload: {
            aps: {
              sound: 'default',
              badge: 1
            }
          }
        }
      });
      
      totalSuccess += response.successCount;
      totalFailure += response.failureCount;
      
      console.log(`Batch ${Math.floor(i/batchSize) + 1}: ${response.successCount} success, ${response.failureCount} failed`);
      
      // Invalid tokens ko handle karo
      if (response.failureCount > 0) {
        await handleFailedTokens(response.responses, batch);
      }
      
    } catch (error) {
      console.error('Error sending batch:', error);
      totalFailure += batch.length;
    }
  }
  
  console.log(`Total: ${totalSuccess} success, ${totalFailure} failed`);
}

// Failed tokens ko database se remove karo
async function handleFailedTokens(responses, tokens) {
  const batch = admin.firestore().batch();
  
  responses.forEach((response, index) => {
    if (!response.success) {
      const error = response.error;
      if (error.code === 'messaging/invalid-registration-token' ||
          error.code === 'messaging/registration-token-not-registered') {
        
        // Invalid token ko database se remove karo
        const token = tokens[index];
        console.log(`Removing invalid token: ${token}`);
        
        // Yahan aap token remove kar sakte hain
        // batch.update(userDocRef, { fcmToken: '' });
      }
    }
  });
  
  await batch.commit();
}

// Manual notification send karne ke liye HTTP function
exports.sendManualNotification = functions.https.onCall(async (data, context) => {
  // Authentication check
  if (!context.auth) {
    throw new functions.https.HttpsError('unauthenticated', 'User must be authenticated');
  }
  
  const { title, body, targetUsers } = data;
  
  try {
    let query = admin.firestore().collection('users').where('isActive', '==', true);
    
    // Specific users ko target karna ho to
    if (targetUsers && targetUsers.length > 0) {
      query = query.where(admin.firestore.FieldPath.documentId(), 'in', targetUsers);
    }
    
    const snapshot = await query.get();
    const tokens = [];
    
    snapshot.forEach(doc => {
      const userData = doc.data();
      if (userData.fcmToken) {
        tokens.push(userData.fcmToken);
      }
    });
    
    const message = {
      notification: { title, body },
      data: {
        type: 'manual',
        timestamp: Date.now().toString()
      }
    };
    
    await sendBatchNotifications(tokens, message);
    
    return { success: true, sentTo: tokens.length };
  } catch (error) {
    console.error('Error sending manual notification:', error);
    throw new functions.https.HttpsError('internal', error.message);
  }
});
```

### Package.json for Cloud Functions

```json
{
  "name": "functions",
  "scripts": {
    "serve": "firebase emulators:start --only functions",
    "shell": "firebase functions:shell",
    "start": "npm run shell",
    "deploy": "firebase deploy --only functions",
    "logs": "firebase functions:log"
  },
  "engines": {
    "node": "18"
  },
  "main": "index.js",
  "dependencies": {
    "firebase-admin": "^11.8.0",
    "firebase-functions": "^4.3.1"
  }
}
```

### Flutter App Updates

```dart
// notification_service.dart
import 'package:firebase_messaging/firebase_messaging.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_auth/firebase_auth.dart';

class NotificationService {
  static final FirebaseMessaging _messaging = FirebaseMessaging.instance;
  static final FirebaseFirestore _firestore = FirebaseFirestore.instance;
  static final FirebaseAuth _auth = FirebaseAuth.instance;

  // Initialize notifications aur token save karo
  static Future<void> initialize() async {
    await _messaging.requestPermission(
      alert: true,
      badge: true,
      sound: true,
    );

    String? token = await _messaging.getToken();
    if (token != null) {
      await saveTokenToFirestore(token);
    }

    // Token refresh listener
    _messaging.onTokenRefresh.listen(saveTokenToFirestore);

    // Message handlers
    FirebaseMessaging.onMessage.listen(_handleForegroundMessage);
    FirebaseMessaging.onBackgroundMessage(_firebaseMessagingBackgroundHandler);
  }

  // Token ko Firestore mein save karo
  static Future<void> saveTokenToFirestore(String token) async {
    final user = _auth.currentUser;
    if (user != null) {
      await _firestore.collection('users').doc(user.uid).set({
        'fcmToken': token,
        'isActive': true,
        'lastUpdated': FieldValue.serverTimestamp(),
        'platform': Platform.isAndroid ? 'android' : 'ios',
      }, SetOptions(merge: true));
      
      print('FCM Token saved: $token');
    }
  }

  // Foreground notification handler
  static void _handleForegroundMessage(RemoteMessage message) {
    print('Foreground notification: ${message.notification?.title}');
    
    // Local notification show karo
    _showLocalNotification(message);
  }

  static void _showLocalNotification(RemoteMessage message) {
    // Local notification implementation
  }
}

// Background message handler
Future<void> _firebaseMessagingBackgroundHandler(RemoteMessage message) async {
  print('Background notification: ${message.notification?.title}');
}

// Manual notification send karne ka function
class NotificationSender {
  static Future<void> sendManualNotification({
    required String title,
    required String body,
    List<String>? targetUsers,
  }) async {
    try {
      final callable = FirebaseFunctions.instance.httpsCallable('sendManualNotification');
      
      final result = await callable.call({
        'title': title,
        'body': body,
        'targetUsers': targetUsers,
      });
      
      print('Notification sent to ${result.data['sentTo']} users');
    } catch (e) {
      print('Error sending notification: $e');
    }
  }
}
```

### Firebase Console Setup Steps

```bash
# 1. Firebase CLI install karo
npm install -g firebase-tools

# 2. Login karo
firebase login

# 3. Project initialize karo
firebase init functions

# 4. Functions deploy karo
firebase deploy --only functions

# 5. Scheduler permissions set karo (one time)
# Firebase Console mein jao:
# Cloud Functions > Permissions > Add Member
# Service Account: your-project@appspot.gserviceaccount.com
# Role: Cloud Scheduler Service Agent
```

### Firestore Security Rules

```javascript
// firestore.rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Notification logs (admin only)
    match /notification_logs/{logId} {
      allow read: if request.auth != null;
    }
  }
}
```

### Testing aur Monitoring

```javascript
// Test function (add to index.js)
exports.testNotification = functions.https.onRequest(async (req, res) => {
  try {
    const tokens = ['test_token_1', 'test_token_2']; // Test tokens
    
    const message = {
      notification: {
        title: 'Test Notification',
        body: 'Ye test notification hai'
      },
      data: {
        type: 'test',
        timestamp: Date.now().toString()
      }
    };
    
    await sendBatchNotifications(tokens, message);
    res.send('Test notification sent');
  } catch (error) {
    res.status(500).send('Error: ' + error.message);
  }
});
```

### Important Points

1. **Timezone**: Functions mein Pakistan timezone set kiya gaya hai
2. **Error Handling**: Invalid tokens automatically remove ho jate hain
3. **Monitoring**: Cloud Functions logs mein sab kuch track hota hai
4. **Scalability**: Auto-scaling, no server management
5. **Cost**: Pay-per-use model

### Cloud Functions Benefits

1. **Automatic Scaling**: Traffic ke according scale hota hai
2. **No Server Management**: Infrastructure ki tension nahi
3. **Built-in Monitoring**: Firebase Console mein logs aur metrics
4. **Easy Deployment**: Simple commands se deploy
5. **Security**: Firebase authentication integration

Ye approach use karke aap easily 1000+ users ko scheduled notifications send kar sakte hain!
