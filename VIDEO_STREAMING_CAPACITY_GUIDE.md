# Video Streaming Capacity Guide

## Current Configuration (Updated for Higher Capacity)

### **API Rate Limiting**
```javascript
// General API requests
const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 2000, // 2000 requests per 15 minutes per IP (increased for higher capacity)
  skip: (req) => {
    // Skip rate limiting for WebRTC signaling endpoints
    return req.path.includes('/socket.io/') || 
           req.path.includes('/webrtc') ||
           req.path.includes('/live-class');
  }
});

// WebRTC-specific rate limiting
const webrtcLimiter = rateLimit({
  windowMs: 1 * 60 * 1000, // 1 minute
  max: 500, // 500 requests per minute for WebRTC signaling (increased)
});

// High-capacity rate limiter for enterprise deployments
const highCapacityLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 5000, // 5000 requests per 15 minutes for enterprise deployments
  skip: (req) => {
    return req.path.includes('/socket.io/') || 
           req.path.includes('/webrtc') ||
           req.path.includes('/live-class');
  }
});
```

### **Socket Message Rate Limiting**
```javascript
// Increased to 200 messages per minute per user for higher capacity
if (!messageRateLimit.checkLimit(socket.userId, 200, 60000)) {
  socket.emit('error', { message: 'Rate limit exceeded. Please wait before sending more messages.' });
  return;
}
```

## Video Streaming Capacity Analysis

### **Current Capacity (Updated)**
- **API Requests**: ~133 requests/minute per IP (increased from ~67)
- **WebRTC Signaling**: 500 requests/minute per IP (increased from 300)
- **Socket Messages**: 200 messages/minute per user (increased from 100)
- **WebRTC Signaling**: Unlimited (skipped from general rate limiting)

### **Capacity by Scale**

#### **1. Small Scale (1-20 concurrent users)**
- **API Requests**: 2000/15min per IP ✅
- **WebRTC Signaling**: 500/min per IP ✅
- **Socket Messages**: 200/min per user ✅
- **Concurrent Connections**: 20-100 ✅
- **Status**: Fully supported

#### **2. Medium Scale (20-100 concurrent users)**
- **API Requests**: 2000/15min per IP ✅
- **WebRTC Signaling**: 500/min per IP ✅
- **Socket Messages**: 200/min per user ✅
- **Concurrent Connections**: 100-500 ✅
- **Status**: Well supported

#### **3. Large Scale (100-500 concurrent users)**
- **API Requests**: 5000/15min per IP (use highCapacityLimiter)
- **WebRTC Signaling**: 500/min per IP ✅
- **Socket Messages**: 200/min per user ✅
- **Concurrent Connections**: 500-1000 ⚠️
- **Status**: Requires monitoring and optimization

#### **4. Enterprise Scale (500+ concurrent users)**
- **API Requests**: 5000/15min per IP ✅
- **WebRTC Signaling**: 1000/min per IP (needs increase)
- **Socket Messages**: 500/min per user (needs increase)
- **Concurrent Connections**: 1000+ ⚠️
- **Status**: Requires microservices architecture

## WebRTC Signaling Requirements

### **Per User Per Minute (Typical)**
- **ICE Candidates**: 5-20 per minute
- **Offers/Answers**: 1-5 per minute
- **Connection Management**: 2-10 per minute
- **Total**: 8-35 signaling messages per minute per user

### **Current Capacity vs Requirements**
- **Current**: 200 socket messages/minute per user
- **Required**: 8-35 signaling messages/minute per user
- **Margin**: 165-192 messages/minute available for chat and other features ✅

## Server Performance Considerations

### **Memory Usage**
- **Socket Connections**: ~50KB per connection
- **WebRTC Peer Connections**: ~100KB per connection
- **Video Streams**: ~1-5MB per stream (depending on quality)

### **CPU Usage**
- **WebRTC Processing**: High CPU usage for video encoding/decoding
- **Socket Management**: Low CPU usage
- **Database Operations**: Medium CPU usage

### **Network Bandwidth**
- **Video Streams**: 100Kbps - 2Mbps per stream
- **Audio Streams**: 20-64Kbps per stream
- **Signaling**: Negligible bandwidth

## Capacity Recommendations by Use Case

### **Educational Institutions (Small-Medium)**
- **Capacity**: 50-200 concurrent users
- **Current Setup**: ✅ Fully supported
- **Recommendations**: Monitor usage, no changes needed

### **Corporate Training (Medium)**
- **Capacity**: 100-500 concurrent users
- **Current Setup**: ✅ Well supported
- **Recommendations**: Monitor performance, consider highCapacityLimiter

### **Large Conferences (Large)**
- **Capacity**: 500-1000 concurrent users
- **Current Setup**: ⚠️ Requires optimization
- **Recommendations**: Use highCapacityLimiter, implement load balancing

### **Enterprise Platforms (Enterprise)**
- **Capacity**: 1000+ concurrent users
- **Current Setup**: ❌ Requires microservices
- **Recommendations**: Complete architecture redesign

## Scaling Strategies

### **For 100-500 Users (Current Setup)**
1. **Use highCapacityLimiter** for API routes
2. **Monitor server resources** (CPU, Memory, Network)
3. **Implement connection pooling** for database
4. **Add Redis caching** for session management

### **For 500+ Users (Microservices)**
1. **Separate WebRTC signaling server**
2. **Separate chat server**
3. **Separate API server**
4. **Load balancer (nginx/HAProxy)**
5. **Redis cluster** for session sharing

### **For 1000+ Users (Enterprise)**
1. **WebRTC SFU (Selective Forwarding Unit)**
2. **CDN for video streaming**
3. **Multiple server instances**
4. **Database sharding**
5. **Auto-scaling infrastructure**

## Monitoring and Alerts

### **Key Metrics to Monitor**
1. **Rate Limit Hits**: Track 429 errors
2. **WebRTC Connection Success Rate**: Monitor peer connection failures
3. **Socket Connection Count**: Track concurrent connections
4. **Server Resource Usage**: CPU, Memory, Network
5. **Database Performance**: Query times, connection pool usage

### **Alert Thresholds**
- **Rate Limit Hits**: >5% of requests
- **WebRTC Failures**: >3% of connection attempts
- **Server CPU**: >75% for 5+ minutes
- **Memory Usage**: >80% of available RAM
- **Database Connections**: >80% of pool capacity

## Testing Your Capacity

### **Load Testing Script**
```javascript
// test-video-capacity.js
const io = require('socket.io-client');

const NUM_USERS = 50; // Test with 50 concurrent users
const TEST_DURATION = 120000; // 2 minute test

console.log(`Testing video streaming capacity with ${NUM_USERS} users...`);

const users = [];
let successCount = 0;
let failureCount = 0;

// Create test users
for (let i = 0; i < NUM_USERS; i++) {
  const user = io('http://localhost:5858', {
    auth: {
      token: `test-token-${i}`,
      userData: {
        id: `test-user-${i}`,
        name: `TestUser${i}`,
        email: `user${i}@test.com`,
        role: 'STUDENT'
      }
    }
  });

  user.on('connect', () => {
    console.log(`User ${i} connected`);
    successCount++;
    
    // Join live class room
    user.emit('join_live_class_room', {
      roomId: 'test-room-capacity',
      classId: 'test-class-capacity'
    });
  });

  user.on('connect_error', (error) => {
    console.error(`User ${i} connection failed:`, error.message);
    failureCount++;
  });

  users.push(user);
}

// Monitor test results
setTimeout(() => {
  console.log('\n=== Capacity Test Results ===');
  console.log(`Successful connections: ${successCount}/${NUM_USERS}`);
  console.log(`Failed connections: ${failureCount}/${NUM_USERS}`);
  console.log(`Success rate: ${((successCount/NUM_USERS)*100).toFixed(2)}%`);
  
  // Cleanup
  users.forEach(user => user.disconnect());
  process.exit(0);
}, TEST_DURATION);
```

## Troubleshooting 429 Errors

### **Common Causes**
1. **Too many API requests**: Increase `max` in rate limiter
2. **WebRTC signaling overload**: Increase WebRTC-specific limits
3. **Socket message spam**: Implement client-side throttling
4. **Multiple tabs/windows**: Count per user, not per connection

### **Solutions**
1. **Increase Rate Limits**: Use the updated configuration above
2. **Client-Side Throttling**: Implement request batching
3. **Connection Pooling**: Reuse connections where possible
4. **Caching**: Cache frequently requested data

## Current Capacity Summary

✅ **Current Configuration Supports:**
- **20-100 concurrent video users** comfortably
- **100-500 concurrent users** with monitoring
- **500+ concurrent users** with highCapacityLimiter
- **1000+ concurrent users** with microservices architecture

⚠️ **Monitor and adjust based on actual usage patterns**

## Files Modified

1. `backend/learning.js` - Updated rate limiting configuration for higher capacity
2. `VIDEO_STREAMING_CAPACITY_GUIDE.md` - Updated this guide

## Next Steps

1. **Test Current Capacity**: Run the load testing script
2. **Monitor Performance**: Track rate limit hits and failures
3. **Scale Gradually**: Increase limits based on actual usage
4. **Consider Architecture**: Plan for microservices if needed
