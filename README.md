# QuasiCare

A prototype web application with Firebase authentication, browser-based pages, Cloud Functions and a separate Flask moderation endpoint. The moderation endpoint checks messages for keyword patterns; it is not a clinical assessment, crisis service or reliable safety classifier.

## Source layout

- Root HTML and JavaScript files: the browser application.
- `functions-new/`: Firebase Cloud Functions (Node.js 22).
- `app.py`: Flask POST endpoint at `/moderate`.
- `firebase.json`: hosting and functions configuration.

## Local development

For the Flask endpoint:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Use only synthetic test messages. The separate Functions package can be installed with `npm ci` in `functions-new/`; its emulator command requires the Firebase CLI and an isolated project.

## Before deployment

This repository is a prototype, not a production service. Check Firebase access rules, authentication and authorization, resource limits, data retention and the moderation system's false positives and false negatives. The existing Flask endpoint permits all origins. Do not expose it to real users without a deployment and safety review.

The default Firebase hosting directory is the repository root. Do not publish server code, configuration, lockfiles or development files as static assets. Never commit user conversations, real account details or private credentials.
