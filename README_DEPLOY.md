# Flutter Web App Deployment to Firebase Hosting

This guide provides step-by-step instructions for deploying your Flutter web application to Firebase Hosting using the terminal.

## Prerequisites

1. Make sure you have the following installed:
   - Flutter SDK
   - Firebase CLI
   - Git
   - A Firebase account

## Step 1: Prepare your Flutter web app for production

```bash
# Navigate to your Flutter project directory
cd /path/to/your/flutter/project

# Make sure your app is set up for web
flutter config --enable-web

# Build the web version of your app in release mode
flutter build web --release
```

## Step 2: Install Firebase CLI (if not already installed)

```bash
# Install Firebase CLI globally using npm
npm install -g firebase-tools

# Verify installation
firebase --version
```

## Step 3: Login to Firebase

```bash
# Login to your Firebase account
firebase login
```

## Step 4: Initialize Firebase in your project

```bash
# Make sure you're in your project directory
cd /path/to/your/flutter/project

# Initialize Firebase
firebase init
```

During initialization:
1. Select "Hosting: Configure files for Firebase Hosting"
2. Select your Firebase project or create a new one
3. Set the public directory to "build/web"
4. Configure as a single-page app: "Yes"
5. Set up automatic builds and deploys: Usually "No" for manual deployments

## Step 5: Deploy to Firebase Hosting

```bash
# Deploy your app to Firebase Hosting
firebase deploy --only hosting
```

## Step 6: Access your deployed app

After successful deployment, Firebase will provide a URL where your app is hosted. It will look something like:
- https://your-project-name.web.app
- https://your-project-name.firebaseapp.com

## Additional Commands

### Deploy specific features

```bash
# Deploy only specific Firebase features (e.g., hosting, functions)
firebase deploy --only hosting
firebase deploy --only functions

# Deploy everything
firebase deploy
```

### View your Firebase projects

```bash
firebase projects:list
```

### Preview your app locally before deployment

```bash
firebase serve --only hosting
```

## Troubleshooting

1. If you encounter CORS issues, check your firebase.json and cors.json files
2. For permission errors, make sure you're logged in with the correct Firebase account
3. For build errors, check your Flutter web build configuration

## Regular Updates

To update your deployed app:

```bash
# Build the latest version
flutter build web --release

# Deploy the updated build
firebase deploy --only hosting
```