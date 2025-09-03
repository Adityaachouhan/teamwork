# Host-Only Video Streaming Feature

## Overview

This feature implements a host-only video streaming system where only the teacher's (host's) video is broadcast to all participants in a live class. Students can see the teacher's video but their own videos are not shared with the teacher or other students.

## Architecture

### Backend Components

1. **HostVideoService** (`backend/src/services/hostVideoService.js`)
   - Manages host registration and participant tracking
   - Handles WebRTC signaling for host video streaming
   - Maintains active host streams and participant mappings

2. **Socket Handlers** (`backend/learning.js`)
   - `register_host_video`: Register teacher as host for video streaming
   - `join_host_video`: Add participant to receive host video
   - `host_video_offer`: Handle WebRTC offer from host to participants
   - `host_video_answer`: Handle WebRTC answer from participants to host
   - `host_video_ice_candidate`: Handle ICE candidate exchange
   - `leave_host_video`: Remove participant from host video stream
   - `unregister_host_video`: Unregister host when class ends

### Frontend Components

1. **HostVideoStream** (`src/components/LiveClassRoom/HostVideoStream.js`)
   - Main component for host-only video streaming
   - Handles WebRTC connections for host and participants
   - Manages local video, host video, and screen sharing

2. **HostVideoDemo** (`src/components/LiveClassRoom/HostVideoDemo.js`)
   - Demo component for testing host-only video streaming
   - Allows switching between teacher and student roles

## How It Works

### For Teachers (Hosts)

1. **Registration**: When a teacher joins a live class, they register as the host for video streaming
2. **Video Broadcasting**: The teacher's local video stream is broadcast to all participants
3. **WebRTC Connection**: A single WebRTC peer connection is created to broadcast video to all participants

### For Students (Participants)

1. **Joining**: When students join a live class, they register to receive the host's video stream
2. **Video Reception**: Students receive and display the teacher's video stream
3. **Local Video**: Students can see their own video locally but it's not shared with others

## Key Features

- **One-Way Video**: Only host video is streamed to participants
- **Real-time Communication**: Uses WebRTC for low-latency video streaming
- **Scalable**: Can handle multiple participants receiving host video
- **Screen Sharing**: Host can share their screen with participants
- **Chat Integration**: Built-in chat functionality for communication
- **Participant Management**: Track and display participant list

## Usage

### Testing with Demo

1. Open the demo in two browser windows/tabs
2. In the first window, select "Teacher (Host)" role
3. In the second window, select "Student (Participant)" role
4. Use the same Class ID and Room ID in both windows
5. Click "Join Class" in both windows
6. The teacher's video will be streamed to the student

### Integration with Existing Live Classes

Replace the existing `LiveClassRoom` component with `HostVideoStream`:

```jsx
// Instead of:
<LiveClassRoom classId={classId} isTeacher={isTeacher} />

// Use:
<HostVideoStream classId={classId} isTeacher={isTeacher} />
```

## API Endpoints

### Socket Events

#### Host Events
- `register_host_video`: Register as host for video streaming
- `host_video_offer`: Send WebRTC offer to all participants
- `host_video_answer`: Receive WebRTC answer from participant
- `host_video_ice_candidate`: Exchange ICE candidates with participants
- `unregister_host_video`: Unregister as host

#### Participant Events
- `join_host_video`: Join host video stream
- `host_video_offer`: Receive WebRTC offer from host
- `host_video_answer`: Send WebRTC answer to host
- `host_video_ice_candidate`: Exchange ICE candidates with host
- `leave_host_video`: Leave host video stream

## Benefits

1. **Reduced Bandwidth**: Only one video stream is transmitted to all participants
2. **Better Performance**: Less network overhead and processing
3. **Simplified UI**: Cleaner interface without multiple participant videos
4. **Scalability**: Can handle large numbers of participants efficiently
5. **Focus on Content**: Students focus on teacher's content rather than other participants

## Technical Details

### WebRTC Configuration
```javascript
const rtcConfiguration = {
    iceServers: [
        { urls: 'stun:stun.l.google.com:19302' },
        { urls: 'stun:stun1.l.google.com:19302' }
    ]
};
```

### Video Constraints
```javascript
const videoConstraints = {
    width: { ideal: 1280 },
    height: { ideal: 720 },
    frameRate: { ideal: 30 }
};
```

### Audio Constraints
```javascript
const audioConstraints = {
    echoCancellation: true,
    noiseSuppression: true,
    autoGainControl: true
};
```

## Future Enhancements

1. **Recording**: Add ability to record host video streams
2. **Quality Settings**: Allow participants to adjust video quality
3. **Multiple Hosts**: Support for co-hosts or presenter switching
4. **Analytics**: Track video streaming metrics and performance
5. **Fallback**: Implement fallback mechanisms for poor connections

## Troubleshooting

### Common Issues

1. **Video Not Showing**: Check camera permissions and WebRTC support
2. **Connection Issues**: Verify STUN server connectivity
3. **Audio Problems**: Check microphone permissions and echo cancellation
4. **Performance Issues**: Reduce video quality or check network bandwidth

### Debug Mode

Enable debug mode in the component to see detailed connection information and troubleshoot issues.

## Security Considerations

1. **Authentication**: Ensure only authorized users can join classes
2. **Encryption**: WebRTC provides end-to-end encryption for video streams
3. **Access Control**: Verify user roles before allowing host registration
4. **Rate Limiting**: Implement rate limiting for WebRTC signaling

## Dependencies

- **Backend**: Socket.IO, WebRTC signaling
- **Frontend**: React, WebRTC API, Socket.IO client
- **Browser Support**: Modern browsers with WebRTC support
