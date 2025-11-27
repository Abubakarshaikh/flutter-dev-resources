Firebase Storage CORS Configuration
Firebase Storage ke liye CORS file banayee:
cors.json file create kren:
json[
  {
    "origin": ["*"],
    "method": ["GET", "POST", "PUT", "DELETE"],
    "maxAgeSeconds": 3600,
    "responseHeader": ["Content-Type", "Authorization"]
  }
]

CORS configuration deploy kren:
bash# Google Cloud SDK install kren (agar nahi hai)
# https://cloud.google.com/sdk/docs/install

# Authentication
gcloud auth login

# Project set kren
gcloud config set project YOUR_PROJECT_ID

# CORS apply kren
gsutil cors set cors.json gs://YOUR_PROJECT_ID.appspot.com
2. Firebase Storage Rules Update
javascript// storage.rules
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}