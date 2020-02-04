## Deploying the app to [Firebase](https://firebase.google.com/)

#### 1. Create a new [Firebase project](https://console.firebase.google.com)

#### 2. Install [Firebase CLI](https://firebase.google.com/docs/cli/) and authenticate (`firebase login`)

#### 3. Setup Auth-Methods [Google](https://firebase.google.com/docs/auth/web/google-signin) and [Facebook](https://firebase.google.com/docs/auth/web/facebook-login) 

#### 4. Setup the firestore and add your first collection `users` with a fake user:
```json
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john@example.com"
}
```

#### 5. Change the firestore security to this:
```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if false;
    }
    match /users/{userId} {
      allow read, update, delete: if request.auth.uid == userId;
      allow create: if request.auth.uid != null;
    }
  }
}
```

#### 6. Setup Storage and create the folder `users`

#### 7. Go to your firebase console and grap your firebase SDK config an replace it in `/src/app/firebase/firebase.ts`

```javascript
const firebaseConfig = {
  apiKey: "xxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  authDomain: "xxxxxx.firebaseapp.com",
  databaseURL: "https://xxxxxx.firebaseio.com",
  projectId: "xxxxxx",
  storageBucket: "xxxxxx.appspot.com",
  messagingSenderId: "xxxxxx",
  appId: "xxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
  measurementId: "xxxxxx"
};
```

#### 8. Setup your repository [GitHub Actions](https://help.github.com/en/actions/automating-your-workflow-with-github-actions):

1. Copy the workflow `main.yml` from `/.github/workflows/main.yml`
2. Setup your repository `Secrets` under repository settings: `FIREBASE_TOKEN`, `PROJECT_ID`
3. Commit to `master`