# Drake song ranking

A fan-made bracket game for ranking Drake's songs. Each bracket is 64 songs, either the current top 64 or a random draw, and every pick feeds one shared ranking.

- `index.html` is the whole site. GitHub Pages serves it as is.
- Votes are stored in a Firebase Realtime Database. Its URL goes in `FIREBASE_DB_URL` near the top of the script in `index.html`.
- `firebase-rules.json` holds the database rules: anyone can read votes and add new ones, and nobody can change or delete an entry.

Not affiliated with Drake, OVO Sound or Spotify.
