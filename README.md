# J.A.R.V.I.S. — Starter Prototype

This is the first front-end prototype for the J.A.R.V.I.S. personal assistant.

## Included
- Responsive interface for desktop and mobile
- Holographic blue visual theme
- Overview, Assistant, Memory, Capabilities, and Settings screens
- Demo-only chat interaction
- PWA manifest and basic service worker

## Important current limitation
This is a user-interface prototype, not a functioning AI assistant. It does not connect to an AI model, save persistent memory, access files, control devices, or run background tasks. The demo chat deliberately makes this clear.

## Run locally
Open `index.html` in a browser. For PWA/service-worker testing, serve this folder from a local HTTPS development host or localhost.

## Next engineering phase
1. Create a secure backend API.
2. Connect an AI model through the backend (never expose API keys in browser code).
3. Add authentication and a private database for user-approved memory.
4. Add speech input/output with push-to-talk first.
5. Add permissions and confirmations for tools and external actions.
6. Deploy the web app and make it installable on iPhone and desktop.

Suggested stack for the production build:
- Front end: TypeScript + React / Next.js
- Backend: server-side API routes
- Database: PostgreSQL
- Authentication: managed secure authentication
- AI: model API behind the server
- Voice: speech-to-text and text-to-speech services
- Desktop: installable PWA first; native wrapper only if needed
