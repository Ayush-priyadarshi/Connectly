## Connectly - Video Conferencing Application

**Overview:**

Connectly is a real-time video conferencing application that enables users to connect through video and audio calls with integrated text chat functionality. Built with Node.js and Express, it uses WebRTC for peer-to-peer video communication and Socket.io for real-time messaging.

## Key Features

- **Real-time video and audio communication:** Users can connect and interact with others through audio and video streams
- **Room-based sessions:** Automatic room creation with unique UUID-based room IDs
- **Text chat:** Real-time messaging within video calls
- **Media controls:** Mute/unmute audio and start/stop video functionality
- **Peer-to-peer connection:** Direct WebRTC connections between users for low-latency communication

## Technologies Used

- **Backend:** Node.js, Express.js
- **Real-time Communication:** Socket.io (signaling and chat), Peer.js (WebRTC)
- **Frontend:** EJS templating, JavaScript, jQuery
- **Styling:** CSS, Bootstrap, Font Awesome

## Prerequisites

- Node.js (version 14 or later)
- npm (Node Package Manager)

## Installation & Setup

1. **Clone or download the repository:**
   ```bash
   cd Connectly
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

## Running the Application

### Development Mode (Recommended)
Runs the server with auto-reload on file changes:
```bash
npm run dev
```

### Production Mode
Runs the server normally:
```bash
npm start
```
or
```bash
npm run start:backend
```

## Accessing the Application

1. After starting the server, open your web browser
2. Navigate to: `http://localhost:3030`
3. The application will automatically create a new room and redirect you
4. Share the room URL with others to invite them to join

## Troubleshooting

### Port Already in Use Error
If you encounter `EADDRINUSE: address already in use :::3030`:

**Windows:**
```bash
netstat -ano | findstr :3030
taskkill /PID <PID_NUMBER> /F
```

**Mac/Linux:**
```bash
lsof -ti:3030 | xargs kill -9
```

### Browser Permissions
- Make sure to allow camera and microphone permissions when prompted
- Use HTTPS in production (required for WebRTC in most browsers)
