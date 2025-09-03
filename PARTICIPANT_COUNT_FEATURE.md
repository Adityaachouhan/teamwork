# Live Class Participant Count Feature

## Overview
The participant count feature displays the number of participants currently joined in a live class, along with the maximum capacity. This provides real-time visibility into class attendance and helps manage class capacity.

## Features

### 1. Real-time Participant Count Display
- Shows current participants vs maximum capacity (e.g., "15 / 500 participants")
- Updates automatically when participants join or leave
- Displays in the live class header for easy visibility

### 2. Visual Indicators
- **Normal State**: Shows current/max participant count
- **Full Capacity**: Displays "Full" indicator with blinking animation when class reaches maximum capacity
- **Pagination**: Shows page information when participants are paginated (e.g., "Page 1/3")

### 3. Interactive Elements
- **Hover Tooltip**: Shows detailed information on hover
  - Live participant count
  - Maximum capacity
  - Current page information
- **Animation**: Smooth pulse animation when count updates
- **Professional Styling**: Clean, modern design with hover effects

### 4. Backend Integration
- Fetches real participant data from the database
- Updates count when participants join/leave via WebSocket events
- Handles both database users and socket-only users
- Maintains accurate count across all connected clients

## Technical Implementation

### Frontend Components
- **LiveClassRoom.js**: Main component with participant count display
- **State Management**: 
  - `totalParticipants`: Current participant count from backend
  - `currentParticipants`: Alternative count tracking
  - `backendMaxParticipants`: Maximum capacity from backend
  - `isUpdatingCount`: Animation state for count updates

### Backend Services
- **liveSubClassService.js**: Manages participant data and count
- **WebSocket Events**: 
  - `class_participants_updated`: Broadcasts participant count changes
  - `get_class_participants`: Requests current participant data

### CSS Styling
- Professional appearance with background, border, and shadow
- Hover effects with smooth transitions
- Animation for count updates
- Responsive design

## Usage

### For Teachers
- Monitor class attendance in real-time
- See when class reaches capacity
- Track participant engagement

### For Students
- See how many others are in the class
- Know if class is at full capacity
- Understand class size and engagement

### For Administrators
- Monitor class capacity utilization
- Track attendance patterns
- Manage class size limits

## Configuration

### Maximum Participants
- Default: 500 participants per class
- Configurable via backend settings
- Displayed as "current / max" format

### Update Frequency
- Real-time updates via WebSocket
- Automatic refresh when participants join/leave
- Manual refresh available via participant panel

## Testing

A test page is available at `frontend/test-participant-count.html` to verify:
- Count display functionality
- Animation effects
- Capacity indicators
- Hover tooltips

## Future Enhancements

1. **Detailed Participant List**: Click to view all participants
2. **Role-based Counts**: Separate counts for teachers vs students
3. **Historical Data**: Track attendance over time
4. **Notifications**: Alert when class reaches certain thresholds
5. **Export Data**: Download participant lists and statistics

## Troubleshooting

### Common Issues
1. **Count not updating**: Check WebSocket connection
2. **Incorrect count**: Verify backend participant data
3. **Animation not working**: Check CSS animations are enabled

### Debug Information
- Debug mode shows detailed participant information
- Console logs track participant updates
- WebSocket event monitoring available

## Files Modified

### Frontend
- `frontend/src/components/LiveClassRoom/LiveClassRoom.js`
- `frontend/src/components/LiveClassRoom/LiveClassRoom.css`
- `frontend/test-participant-count.html` (test file)

### Backend
- `backend/src/services/liveSubClassService.js` (participant management)
- WebSocket event handlers in `backend/learning.js`

## API Endpoints

- `GET /api/live-class/:id/participants` - Get class participants
- `POST /api/live-class/:id/join` - Join live class
- `POST /api/live-class/:id/leave` - Leave live class

## WebSocket Events

- `join_live_class` - Join a live class
- `leave_live_class` - Leave a live class
- `get_class_participants` - Request participant data
- `class_participants_updated` - Receive updated participant data
- `student_joined_class` - Notification when student joins
- `student_left_class` - Notification when student leaves
