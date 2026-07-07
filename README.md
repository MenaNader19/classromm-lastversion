# ClassStream — Advanced Live Teaching Sessions

Full-featured 1-to-many classroom with screen share, PDF sharing, bidirectional video, and teacher moderation controls.

## New Features

| Feature | Who | Description |
|---|---|---|
| **Screen Share** | Teacher | Share your entire screen or a specific window/tab |
| **PDF Share** | Teacher | Upload & present a PDF with page navigation |
| **Student Camera & Mic** | Student | Students can enable their own cam/mic to participate |
| **Mute Student Mic** | Teacher | Instantly mute/unmute any student's microphone |
| **Mute Student Camera** | Teacher | Instantly turn off/on any student's camera |
| **Student Video Strip** | Teacher | See all active student streams in a bottom strip |
| **PiP Self-View** | Student | Students see their own camera in a picture-in-picture overlay |

## Files

| File | Purpose |
|---|---|
| `index.html` | Entry page — Teacher creates session, Student joins |
| `teacher.html` | Teacher broadcast room with full moderation controls |
| `student.html` | Student viewer with cam/mic participation |
| `agora-rtm-sdk-1.5.1.js` | Agora RTM signaling SDK |

## Running Locally

Serve over a local HTTP server (camera/screen share require it):

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then open: `http://localhost:8080`

## Signaling Message Types

| Type | Direction | Description |
|---|---|---|
| `offer` | Teacher → Student | WebRTC offer |
| `answer` | Student → Teacher | WebRTC answer |
| `candidate` | Both ways | ICE candidate exchange |
| `student-info` | Student → Teacher | Student name registration |
| `hand-raise` | Student → Teacher | Hand raised/lowered |
| `session-ended` | Teacher → Student | Session terminated |
| `screen-share` | Teacher → Student | Screen share started/stopped |
| `pdf-share` | Teacher → Student | PDF shared notification |
| `mute-cmd` | Teacher → Student | Mute/unmute mic or camera |

## Architecture

- Teacher maintains a `peers` map: `{ memberId → { pc, name, handRaised, micMuted, camMuted, remoteStream } }`
- Students are now **bidirectional**: they send their cam/mic back to the teacher
- Teacher's control bar: Camera, Mic, Screen Share, PDF Upload, End Session
- Student's control bar: Camera, Mic, Raise Hand, Leave
- PDF rendering uses PDF.js (CDN) — no backend required
- Screen share uses `getDisplayMedia()` and swaps the video track in all active peer connections

## Agora App ID

Replace `APP_ID` in `teacher.html` and `student.html` with your own from https://console.agora.io
