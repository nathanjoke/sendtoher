# sendtoher (v1)

> **This is the first version.** The current version is
> [sendtoherv2](https://github.com/nathanjoke/sendtoherv2), which adds a server relay fallback,
> a link mode and large-file support, and runs from a single Node.js server.

Peer-to-peer file sharing with a 4-digit code. Files go directly between two browsers over WebRTC.
The signaling server only pairs the sender and the receiver and never stores or relays file data.

## Features

- 4-digit room codes, one sender and one receiver per room, rooms expire after 10 minutes
- Direct transfer over a reliable, ordered WebRTC DataChannel with backpressure handling
- Up to 5 GB of selected files per transfer
- Per-IP rate limiting on creating and joining rooms
- Optional TURN server for restrictive networks

## Tech stack

- **Frontend:** Next.js 14, React, TypeScript, Tailwind CSS
- **Signaling server:** Node.js, TypeScript, `ws` (WebSocket)
- **Deploy:** Vercel (frontend) and Render (signaling)

## Run locally

```bash
npm install
echo NEXT_PUBLIC_SIGNALING_URL=ws://localhost:3001 > .env.local

npm run signaling   # signaling server on :3001
npm run dev         # frontend on http://localhost:3000
```

Deployment steps are in [README-PRODUCTION.md](README-PRODUCTION.md).
