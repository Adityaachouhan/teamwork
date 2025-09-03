# Socket Connection Setup Guide

## Overview
This guide helps you ensure that the socket connection works properly in the Dashboard.

## Prerequisites
1. Backend server must be running on port 5858
2. Frontend must be running on port 3000
3. User must be logged in with valid session data

## Backend Server Setup

### 1. Start the Backend Server
```bash
cd backend
npm install
node learning.js
```

The server should start and display:
```
Server running on port 5858
Socket.IO enabled for real-time chat and live classes
```

### 2. Verify Backend is Running
Run the test script to verify the backend is accessible:
```bash
cd frontend
node test-backend-connection.js
```

You should see:
```
✅ HTTP connection successful: 200
✅ Socket.IO connection successful!
```

## Frontend Configuration

### 1. Environment Variables
Create a `.env` file in the frontend directory:
```
REACT_APP_SOCKET_URL=http://localhost:5858
REACT_APP_API_URL=http://localhost:5858/api
```

### 2. Start the Frontend
```bash
cd frontend
npm install
npm start
```

## Socket Connection Features

### Enhanced SocketProvider
The updated SocketProvider includes:
- **Multiple URL Fallbacks**: Tries different socket URLs if one fails
- **Better Error Handling**: Specific error messages for different failure types
- **Retry Logic**: Automatically retries failed connections
- **Connection Status**: Real-time display of connection status in Dashboard

### Connection Status Display
The Dashboard now shows:
- 🔌 **Connecting**: When attempting to connect
- ✅ **Connected**: When successfully connected
- ❌ **Error**: When connection fails with specific error message

## Troubleshooting

### Common Issues

1. **"Server is not running" Error**
   - Ensure backend server is started on port 5858
   - Check if port 5858 is not used by another application

2. **"Authentication failed" Error**
   - Log out and log back in to refresh session data
   - Check if user data is properly stored in sessionStorage

3. **"CORS error"**
   - Ensure backend CORS configuration includes frontend URL
   - Check if both servers are running on correct ports

4. **"Connection timeout" Error**
   - Check internet connection
   - Verify firewall settings
   - Try restarting both frontend and backend servers

### Debug Steps

1. **Check Browser Console**
   - Open Developer Tools (F12)
   - Look for socket connection logs
   - Check for any error messages

2. **Verify Session Data**
   ```javascript
   // In browser console
   console.log('User:', sessionStorage.getItem('user'));
   console.log('Token:', sessionStorage.getItem('token'));
   ```

3. **Test Socket Connection**
   ```javascript
   // In browser console
   console.log('Socket:', window.liveClassSocket);
   console.log('Connected:', window.liveClassSocket?.connected);
   ```

## Socket Events

The socket connection handles these events:
- `live_class_created` - When a new live class is created
- `live_class_joined` - When a user joins a live class
- `live_class_left` - When a user leaves a live class
- `new_class_message` - When a new message is sent in class
- `student_joined_class` - When a student joins a class
- `student_left_class` - When a student leaves a class

## Performance Notes

- Socket connection uses WebSocket with polling fallback
- Connection timeout is set to 15 seconds
- Maximum 5 reconnection attempts
- Automatic reconnection on network issues

## Security

- Socket authentication uses JWT tokens
- User data is validated before connection
- Rate limiting is applied to prevent abuse
- All socket events are logged for debugging
