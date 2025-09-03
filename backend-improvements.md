# Backend Improvements for Chat System

## 1. Message Persistence

Add message storage to your backend:

```javascript
// Add to your backend
const ChatMessage = require('./src/models/ChatMessage.model');

// In your send_message handler, add:
socket.on('send_message', async (data) => {
  try {
    const { roomId, message, messageType = 'text' } = data;
    
    if (!message || message.trim() === '') {
      socket.emit('error', { message: 'Message cannot be empty' });
      return;
    }

    if (!roomId || !socket.rooms.has(roomId)) {
      socket.emit('error', { message: 'You are not in this room' });
      return;
    }

    const messageData = {
      id: `msg_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`,
      roomId,
      userId: socket.userId,
      username: socket.username,
      message: message.trim(),
      messageType,
      timestamp: new Date()
    };

    // Save message to database
    await ChatMessage.create({
      roomId: messageData.roomId,
      userId: messageData.userId,
      username: messageData.username,
      message: messageData.message,
      messageType: messageData.messageType,
      timestamp: messageData.timestamp
    });

    // Emit message to all users in the room
    io.to(roomId).emit('new_message', messageData);

    console.log(`Message sent in room ${roomId} by ${socket.username}: ${message}`);
  } catch (error) {
    console.error('Error sending message:', error);
    socket.emit('error', { message: 'Failed to send message' });
  }
});
```

## 2. Message History

Add message history retrieval:

```javascript
// Add this handler to your socket connection
socket.on('get_room_history', async (data) => {
  try {
    const { roomId, limit = 50 } = data;
    
    const messages = await ChatMessage.findAll({
      where: { roomId },
      order: [['timestamp', 'DESC']],
      limit: limit
    });

    socket.emit('room_history', messages.reverse());
  } catch (error) {
    console.error('Error fetching room history:', error);
    socket.emit('error', { message: 'Failed to load message history' });
  }
});
```

## 3. Room Management Improvements

```javascript
// Add room validation and access control
socket.on('join_room', async (data) => {
  try {
    const { roomId, roomName, isPrivate = false } = data;
    
    // Check if room exists in database
    const room = await ChatRoom.findOne({ where: { id: roomId } });
    
    if (!room) {
      socket.emit('error', { message: 'Room does not exist' });
      return;
    }

    // Check if user has access to private room
    if (room.isPrivate && room.createdBy !== socket.userId) {
      socket.emit('error', { message: 'Access denied to private room' });
      return;
    }

    // Rest of your existing join_room logic...
  } catch (error) {
    console.error('Error joining room:', error);
    socket.emit('error', { message: 'Failed to join room' });
  }
});
```

## 4. User Status Management

```javascript
// Add user status tracking
const userStatus = new Map();

socket.on('set_status', (data) => {
  const { status } = data;
  userStatus.set(socket.userId, {
    ...userStatus.get(socket.userId),
    status,
    lastSeen: new Date()
  });
  
  io.emit('user_status_changed', {
    userId: socket.userId,
    status,
    username: socket.username
  });
});

// Update disconnect handler
socket.on('disconnect', () => {
  console.log(`User disconnected: ${socket.userId} (${socket.id})`);
  
  // Update user status
  userStatus.set(socket.userId, {
    ...userStatus.get(socket.userId),
    status: 'offline',
    lastSeen: new Date()
  });
  
  // Remove from active users
  activeUsers.delete(socket.userId);
  
  // Emit updated user list
  io.emit('users_online', Array.from(activeUsers.values()));
  io.emit('user_status_changed', {
    userId: socket.userId,
    status: 'offline',
    username: socket.username
  });
});
```

## 5. Rate Limiting

```javascript
const rateLimit = require('express-rate-limit');

// Add rate limiting for messages
const messageRateLimit = new Map();

socket.on('send_message', async (data) => {
  const userId = socket.userId;
  const now = Date.now();
  const userMessages = messageRateLimit.get(userId) || [];
  
  // Remove messages older than 1 minute
  const recentMessages = userMessages.filter(time => now - time < 60000);
  
  if (recentMessages.length >= 10) {
    socket.emit('error', { message: 'Rate limit exceeded. Please wait before sending more messages.' });
    return;
  }
  
  recentMessages.push(now);
  messageRateLimit.set(userId, recentMessages);
  
  // Continue with your existing send_message logic...
});
```

## 6. Message Encryption (Optional)

```javascript
const crypto = require('crypto');

// Add encryption for private messages
const encryptMessage = (message, key) => {
  const cipher = crypto.createCipher('aes-256-cbc', key);
  let encrypted = cipher.update(message, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  return encrypted;
};

const decryptMessage = (encryptedMessage, key) => {
  const decipher = crypto.createDecipher('aes-256-cbc', key);
  let decrypted = decipher.update(encryptedMessage, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  return decrypted;
};
```

## 7. Database Models

Create these models for your database:

```javascript
// ChatMessage.model.js
module.exports = (sequelize, DataTypes) => {
  const ChatMessage = sequelize.define('ChatMessage', {
    id: {
      type: DataTypes.STRING,
      primaryKey: true
    },
    roomId: {
      type: DataTypes.STRING,
      allowNull: false
    },
    userId: {
      type: DataTypes.STRING,
      allowNull: false
    },
    username: {
      type: DataTypes.STRING,
      allowNull: false
    },
    message: {
      type: DataTypes.TEXT,
      allowNull: false
    },
    messageType: {
      type: DataTypes.STRING,
      defaultValue: 'text'
    },
    timestamp: {
      type: DataTypes.DATE,
      allowNull: false
    }
  });

  return ChatMessage;
};

// ChatRoom.model.js (if not already exists)
module.exports = (sequelize, DataTypes) => {
  const ChatRoom = sequelize.define('ChatRoom', {
    id: {
      type: DataTypes.STRING,
      primaryKey: true
    },
    roomName: {
      type: DataTypes.STRING,
      allowNull: false
    },
    description: {
      type: DataTypes.TEXT
    },
    isPrivate: {
      type: DataTypes.BOOLEAN,
      defaultValue: false
    },
    createdBy: {
      type: DataTypes.STRING,
      allowNull: false
    },
    createdAt: {
      type: DataTypes.DATE,
      allowNull: false
    }
  });

  return ChatRoom;
};
```

## 8. Error Handling Improvements

```javascript
// Add better error handling
socket.on('error', (error) => {
  console.error('Socket error:', error);
  
  // Log error to database or external service
  // await logError(error, socket.userId);
  
  socket.emit('error', {
    message: 'An error occurred',
    code: error.code || 'UNKNOWN_ERROR'
  });
});

// Add connection recovery
socket.on('disconnect', (reason) => {
  if (reason === 'io server disconnect') {
    // the disconnection was initiated by the server, you need to reconnect manually
    socket.connect();
  }
});
```

## 9. Performance Optimizations

```javascript
// Add message batching for high-traffic rooms
const messageQueue = new Map();

setInterval(() => {
  messageQueue.forEach((messages, roomId) => {
    if (messages.length > 0) {
      io.to(roomId).emit('batch_messages', messages);
      messageQueue.set(roomId, []);
    }
  });
}, 100); // Batch messages every 100ms

// In your send_message handler, add to queue instead of immediate emit
socket.on('send_message', async (data) => {
  // ... validation logic ...
  
  const queue = messageQueue.get(roomId) || [];
  queue.push(messageData);
  messageQueue.set(roomId, queue);
});
```

## 10. Security Improvements

```javascript
// Add input sanitization
const sanitizeInput = (input) => {
  return input.replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '');
};

// Add user authentication validation
const validateUser = async (token) => {
  try {
    // Verify JWT token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    return decoded;
  } catch (error) {
    throw new Error('Invalid token');
  }
};
```

These improvements will make your chat system more robust, secure, and scalable! 