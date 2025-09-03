# Two-Person Live Class Layout Feature

## Overview

This feature automatically optimizes the video layout when there are exactly 2 participants in a live class, creating a more engaging and professional experience similar to popular video conferencing platforms.

## Features

### 🎯 **Automatic Layout Detection**
- Automatically detects when there are exactly 2 participants (local + 1 remote)
- Switches to optimized two-person layout seamlessly
- Returns to standard grid layout when more participants join

### 🎥 **Main Video Display**
- Local participant video is prominently displayed in the center
- Larger, more focused view for the primary speaker
- Enhanced visual styling with rounded corners and shadows

### 📱 **Thumbnail Video**
- Remote participant appears as a smaller thumbnail in bottom-right corner
- Smooth hover effects with scale animation
- Semi-transparent overlay with participant name
- Responsive sizing for different screen sizes

### 🎨 **Visual Enhancements**
- "2-Person Mode" indicator in the header
- Smooth transitions and animations
- Professional styling with gradients and shadows
- Responsive design for mobile and tablet devices

## Implementation Details

### CSS Classes Added

```css
/* Two-person layout container */
.remote-videos-grid.two-person-layout

/* Main video styling */
.local-video-container.two-person-main

/* Thumbnail video styling */
.remote-video-container.two-person-thumbnail

/* Header indicator */
.two-person-indicator
```

### JavaScript Logic

The layout automatically activates when:
```javascript
Array.from(remoteStreams.keys()).length === 1
```

This condition checks for exactly one remote participant, meaning there are 2 total participants (local + remote).

## Responsive Design

### Desktop (1200px+)
- Main video: Full width/height
- Thumbnail: 200x150px in bottom-right

### Tablet (768px - 1199px)
- Main video: Full width/height
- Thumbnail: 150x112px in bottom-right

### Mobile (480px - 767px)
- Main video: Full width/height
- Thumbnail: 120x90px in bottom-right

## Usage

### Automatic Activation
The feature activates automatically when exactly 2 participants are in the class. No manual configuration required.

### Demo Component
Use the `TwoPersonLayoutDemo` component to test the feature:

```jsx
import TwoPersonLayoutDemo from './components/LiveClassRoom/TwoPersonLayoutDemo';

// In your app
<TwoPersonLayoutDemo />
```

### Manual Testing
1. Start a live class with mock data enabled
2. The layout will automatically switch to two-person mode
3. Add more participants to see it return to grid layout

## Benefits

1. **Better Focus**: Main participant gets more screen real estate
2. **Professional Appearance**: Similar to popular video platforms
3. **Improved UX**: Clear visual hierarchy and better engagement
4. **Responsive**: Works well on all device sizes
5. **Automatic**: No user intervention required

## Technical Notes

- Uses CSS Grid and Flexbox for layout
- Implements smooth CSS transitions
- Responsive breakpoints for different screen sizes
- Maintains accessibility with proper contrast ratios
- Compatible with existing video controls and features

## Future Enhancements

Potential improvements for future versions:
- Customizable thumbnail position
- Picture-in-picture mode toggle
- Drag-and-drop thumbnail repositioning
- Multiple layout options for 2-person scenarios
- Enhanced participant switching animations
