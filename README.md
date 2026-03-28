# chat-sdk

Shared React Native chat UI and Firestore helpers for consumer and partner apps.

## Install

**Monorepo / local folder:**

```json
"chat-sdk": "file:../chat-sdk"
```

**From Git** (after the repo exists on GitHub):

```json
"chat-sdk": "git+https://github.com/rishika0711/chat-sdk.git#main"
```

Pin to a tag:

```json
"chat-sdk": "git+https://github.com/rishika0711/chat-sdk.git#v1.0.0"
```

Then run `npm install` in the app.

## First-time: push this folder to GitHub

1. Create an empty repo, e.g. `chat-sdk`.

2. In this directory:

```bash
cd chat-sdk
git init -b main
git add .
git commit -m "Initial commit: chat-sdk"
git remote add origin https://github.com/rishika0711/chat-sdk.git
git push -u origin main
```

3. Optional release tag:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Local development

```bash
cd chat-sdk && npm link
cd ../your-app && npm link chat-sdk
```

Or temporarily use `"chat-sdk": "file:../chat-sdk"` in the app `package.json`.

## Peer dependencies

See `package.json` — React Native, React, and `@react-native-firebase/*` are peers.
