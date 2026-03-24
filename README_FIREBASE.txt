# Google-login + save

## Gör så här
1. Skapa ett Firebase-projekt
2. Lägg till en Web App
3. Aktivera Google under Authentication -> Sign-in method
4. Aktivera Firestore Database
5. Fyll i firebase-config.js med dina riktiga värden

## Firestore-regler
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/app/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}

## Filnamn
Byt namn på dessa nya filer om du vill ersätta din gamla app:
- index_google_firebase.html -> index.html
- style_google_firebase.css -> style.css
- script_google_firebase.js -> script.js
