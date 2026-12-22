# IMA English Lab — MVP 0.1

Mobile-first installable PWA prototype for Android. Independent academic visual identity.

## Included
- 12-week B2-to-C1 course outline
- Daily habit checklist and local progress tracking
- Vocabulary recall cards
- Speaking prompts
- Five-minute focus timer
- Saturday masterclass outline and reflection journal
- JSON progress export
- Offline cache via service worker

## Run locally
Serve this folder over localhost (for example `python -m http.server 8080`) and open `http://localhost:8080`.

## Install on Android
Deploy the folder to an HTTPS static host. Open the URL in Chrome on Android, use the browser menu, then choose **Install app** or **Add to Home screen**. The service worker requires HTTPS (localhost is also allowed for local testing).

## Current limitations
- Progress is stored in the browser on the device; it does not sync across devices.
- No account system, cloud database, teacher dashboard, AI speech evaluation, or automated audio lessons yet.
- The course outline is an initial curriculum, not a formal CEFR certification assessment.