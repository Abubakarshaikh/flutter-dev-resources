# Firebase Security Rules (Roman Urdu)

Yeh file Firebase Security Rules ke baare me hai, khaas taur par Cloud Firestore aur Cloud Storage ke liye. Isme aapko samjhaya jayega ke rules kya hain, kaise kaam karte hain, aur aap inko apne project me kaise istemal kar sakte hain.

## Firebase Security Rules Kya Hain?

Firebase Security Rules aapke data ko mehfooz rakhne ka ek zariya hain. In rules ke zariye aap control kar sakte hain ke kaun aapke database (Firestore ya Realtime Database) ya storage buckets se data parh sakta hai, likh sakta hai, ya delete kar sakta hai. Yeh rules Firebase servers par enforce hote hain, isliye yeh aapke data ke liye ek mazboot security layer faraham karte hain.

---

## Cloud Firestore Security Rules

Firestore ek NoSQL document database hai. Iske security rules aapko har document aur collection level par access control faraham karte hain.

### Aapke Diye Gaye Rules Ka Matlab

Aapne jo rules diye hain, woh neeche diye gaye hain:

```
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

**Tafseel (Explanation):**

1.  `rules_version = '2';`: Yeh batata hai ke aap security rules ka version 2 istemal kar rahe hain.
2.  `service cloud.firestore`: Yeh rule Firestore service ke liye hai.
3.  `match /databases/{database}/documents`: Yeh aapke project ke andar tamam Firestore databases ko target karta hai.
4.  `match /{document=**}`: Yeh wildcard (`=**`) aapke database ke andar *tamam documents* ko match karta hai, chahe woh kisi bhi collection ya sub-collection me hon.
5.  `allow read, write: if false;`: Yeh sab se ahem hissa hai. Iska matlab hai ke **kisi ko bhi** (chahe woh authenticated user ho ya na ho) aapke database se data parhne (`read`) ya usme likhne (`write`) ki ijazat **nahi hai**.

**Khulasa:** Yeh rules aapke database ko mukammal tor par "lockdown" kar dete hain. Yeh ek achi security practice hai jab aap naya project shuru karte hain, kyunki yeh yaqeeni banata hai ke ghalti se aapka data public na ho jaye.

### Rules Ko Kaise Modify Karein?

Apne data tak رسائی (access) dene ke liye, aapko `if false;` ko aisi conditions se tabdeel karna hoga jo ek certain situation me `true` return karein.

**Example: Sirf Authenticated Users Ko Access Dena**

Agar aap chahte hain ke sirf woh users jinhone aapki app me sign in kiya hai, woh data parh aur likh sakein, to aap rules ko is tarah tabdeel kar sakte hain:

```
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      // Sirf authenticated users ko read/write ki ijazat dein
      allow read, write: if request.auth != null;
    }
  }
}
```

Isme `request.auth != null` check karta hai ke request karne wala user sign-in hai ya nahi.

---

## Cloud Storage Security Rules

Cloud Storage ke rules bhi Firestore se milte julte hain. Inke zariye aap control karte hain ke kaun aapki storage buckets me files upload, download, ya delete kar sakta hai.

**Example: Sirf Authenticated Users Ko Apne Folder Me Likhne Ki Ijazat Dena**

```
rules_version = '2';

service firebase.storage {
  match /b/{bucket}/o {
    // Sirf authenticated user ko apne user ID wale folder me likhne ki ijazat dein
    match /users/{userId}/{allPaths=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

Is rule me, ek user sirf `/users/{apna_user_id}/` folder ke andar files parh aur likh sakta hai.

---

## Rules Ko Deploy Kaise Karein?

Aap apne project ki root directory me `firestore.rules` aur `storage.rules` naam ki files banate hain. Jab aap inme apne rules likh lete hain, to aap Firebase CLI ke zariye unhe deploy kar sakte hain:

**Firestore rules deploy karne ke liye:**
`firebase deploy --only firestore:rules`

**Storage rules deploy karne ke liye:**
`firebase deploy --only storage:rules`

**Dono ek sath deploy karne ke liye:**
`firebase deploy --only firestore:rules,storage:rules`
