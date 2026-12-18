# WatchTogether

Watch a YouTube video with friends in a shared room. One host controls playback while everyone can chat. Each browser plays the video locally, so the server only exchanges room events and playback positions.

**Node.js · Express · Socket.IO · YouTube IFrame Player API**  
[Room server](server.js) · [Player and chat](public/room.js) · [Room UI](public/room.html)

## Try it in two browser windows

```sh
npm ci
npm start
```

1. Open [localhost:3000](http://localhost:3000) and create a room. Copy the room code.
2. Join with a second name in a private window. Choose an embeddable YouTube video as the host.
3. Pause, resume and seek in the first window. Watch the second player follow. Send a chat message back.
4. Close the host window. The remaining participant should gain playback controls.

## How playback stays in sync

```mermaid
sequenceDiagram
    participant H as Host
    participant S as Room server
    participant G as Guest
    H->>S: Set video
    S-->>G: Video changed
    G->>S: Request sync when ready
    S-->>G: Current state and position
    H->>S: Seek to 45 seconds
    S-->>G: Seek to 45 seconds
    H->>S: Disconnect
    S-->>G: Transfer host role
```

The server checks the host socket ID before accepting playback changes. While playing, the host sends its position every three seconds. Guests can request the latest saved position when the player becomes ready. Network delay and buffering can still introduce drift.

## Operational limits

The server keeps rooms in memory and removes each room when its last participant leaves. Restarting the process clears all rooms. Running multiple instances would require shared room state and cross-instance messaging.

The server reads `PORT` and defaults to 3000. [GET /health](http://localhost:3000/health) returns the process status and active room count.
