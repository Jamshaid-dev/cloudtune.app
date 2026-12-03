# CloudTune — Firebase / YouTube setup

`index.html` is a framework-free, single-page capstone application. It uses Firebase Auth, Firestore real-time listeners, YouTube Data API v3, and the YouTube IFrame Player API—no Node.js backend is required.

## 1. Configure Firebase

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/).
2. Add a **Web app** and copy its config object.
3. In `index.html`, replace all `YOUR_...` values in `firebaseConfig`.
4. In **Authentication → Sign-in method**, enable **Email/Password**.
5. In **Firestore Database**, create a production database.
6. In **Authentication → Settings → Authorized domains**, add the domain you deploy this static site to (for example, GitHub Pages, Firebase Hosting, or your university-hosted site).

You can keep local values in `.env` (see `.env.example`); `.env` is ignored by Git and must not be committed. This project is a static browser app and does not load `.env` automatically. Its Firebase and YouTube settings are sent to the browser, so they are visible to visitors; restrict the YouTube key by HTTP referrer and quota, and rely on Firebase Security Rules for access control. A build step or server-side config endpoint is needed to inject environment variables—do not serve `.env` publicly.

## 2. Apply Firestore Security Rules

Paste the following into **Firestore Database → Rules**, then publish. These rules scope profiles, playlists, and nested tracks to their owners. They also require a signed-in owner to claim a username index document.

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allows only an exact username availability lookup before authentication.
    // List queries stay private; the final signup-time `users` query runs after Auth creates the user.
    match /usernames/{username} {
      allow get: if true;
      allow list: if false;
      allow create: if request.auth != null
                    && request.resource.data.uid == request.auth.uid;
      allow update, delete: if false;
    }

    match /users/{userId} {
      // Collection query for usernameLower is performed by an authenticated new user.
      allow read: if request.auth != null;
      allow create: if request.auth != null && request.auth.uid == userId;
      allow update, delete: if request.auth != null && request.auth.uid == userId;

      match /playlists/{playlistId} {
        allow read, write: if request.auth != null && request.auth.uid == userId;
        match /tracks/{trackId} {
          allow read, write: if request.auth != null && request.auth.uid == userId;
        }
      }
    }
  }
}
```

> **Important:** A client-only app cannot make a globally unique name absolutely administrator-proof because its rules cannot enforce a cross-document uniqueness invariant by themselves. The app first queries `users`, then uses a Firestore transaction to atomically reserve `/usernames/{username}`. For a large public production service, make that reservation in a trusted Cloud Function instead.

## 3. Configure YouTube

1. In Google Cloud Console, enable **YouTube Data API v3** for the same or a separate project.
2. Create a browser API key and restrict it to your deployment URLs.
3. Replace `YOUR_YOUTUBE_DATA_API_KEY` in `index.html`.
4. The **YouTube IFrame Player API** is loaded automatically when a listener presses Play.

## 4. Run / deploy as a static site

Open through any static web server while developing, then deploy the single `index.html` file to Firebase Hosting, GitHub Pages, Netlify, Cloudflare Pages, or a university static server.

Example with Python (no Node dependency):

```bash
python3 -m http.server 8080
```

Do not open the file with a `file://` URL: Firebase Auth and ES module loading should run from an HTTP(S) origin.

## Firestore data layout

```text
users/{uid}
  email, username, usernameLower, createdAt
users/{uid}/playlists/{playlistId}
  name, coverSymbol, coverSeed, createdAt, updatedAt
users/{uid}/playlists/{playlistId}/tracks/{youtubeVideoId}
  videoId, title, artist, thumbnail, publishedAt, addedAt
usernames/{normalisedUsername}
  uid, username, createdAt
```

## Capstone demo checklist

- Sign up with a unique username, then try the same username with a second account.
- Refresh the page to demonstrate Firebase Auth local session persistence.
- Search and play a YouTube music video.
- Create a playlist, add tracks, and show them update live in a second browser session for the same account.
- Remove a track and delete a playlist to demonstrate Firestore writes.
