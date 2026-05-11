# Stories Page - YouTube Video Player

## Overview
Responsive YouTube video player with clickable thumbnails that play videos in the main player area.

## Features

### 🎥 Main Video Player
- Embedded YouTube iframe player
- 16:9 aspect ratio (responsive)
- Auto-play when thumbnail clicked
- Smooth scrolling to player
- Video title, channel, and views display

### 📺 Video Thumbnails
- 3 clickable video thumbnails
- Real YouTube thumbnail images
- Play button overlay
- Video duration badges
- Hover effects (lift and scale)
- Active state indicator

### 📱 Fully Responsive
- **Desktop**: 3-column thumbnail grid
- **Tablet**: 3-column grid (stacked layout)
- **Mobile (768px)**: 2-column grid
- **Small Mobile (480px)**: 1-column grid

## Videos Included

### 1. ริมทางบางกอก Bangkok Street Food
- **Channel**: GoodDayOfficial
- **Views**: 561k
- **ID**: fEHnX0ED1dI
- **Default**: Loads first

### 2. ตลาดพลู จากชุมชนสวนพลู
- **Channel**: GoodDayOfficial
- **Views**: 175k
- **ID**: r2QGqN8LyU4

### 3. $100 Thailand Street Food Challenge
- **Channel**: Best Ever Food Review Show
- **Views**: 5.1m
- **ID**: 4ehNo4zhwkQ

### 4. INSANE THAI STREET FOOD SKILLS
- **Channel**: FOOD WALK ASIA and FOOD DILEX
- **Views**: 39k
- **ID**: JkXJEzxYt5I

## Technical Implementation

### HTML Structure
```html
<!-- Main Player -->
<div class="video-player">
  <iframe id="mainVideoIframe" src="..."></iframe>
</div>
<div class="video-meta">
  <h4 id="mainVideoTitle">Title</h4>
  <p id="mainVideoChannel">Channel</p>
  <span id="mainVideoViews">Views</span>
</div>

<!-- Thumbnails -->
<div class="video-thumbs-row">
  <div class="video-thumb-sm" 
       data-video-id="..." 
       data-title="..." 
       data-channel="..." 
       data-views="...">
    <img src="https://img.youtube.com/vi/{ID}/mqdefault.jpg" />
    <button class="play-btn--sm">▶</button>
    <div class="video-duration">12:45</div>
  </div>
</div>
```

### JavaScript Functionality
```javascript
class VideoPlayer {
  playVideo(thumbnail) {
    // Get video data
    const videoId = thumbnail.getAttribute('data-video-id');
    
    // Update iframe
    this.mainIframe.src = `https://www.youtube.com/embed/${videoId}?autoplay=1`;
    
    // Update metadata
    this.mainTitle.textContent = title;
    this.mainChannel.textContent = channel;
    this.mainViews.textContent = views;
    
    // Scroll to player
    document.getElementById('mainVideoPlayer').scrollIntoView();
  }
}
```

### CSS Features
- **16:9 Aspect Ratio**: `padding-bottom: 56.25%`
- **Responsive Grid**: CSS Grid with media queries
- **Hover Effects**: Transform and box-shadow
- **Active State**: Border highlight
- **Smooth Transitions**: 0.3s ease

## User Experience

### Click Flow
1. User sees 3 video thumbnails below main player
2. User clicks on any thumbnail
3. Main player updates with new video (auto-plays)
4. Page smoothly scrolls to center player
5. Clicked thumbnail gets active state (border)
6. Video metadata updates (title, channel, views)

### Visual Feedback
- **Hover**: Thumbnail lifts up, scales image, shows gradient overlay
- **Click**: Active border appears, video loads
- **Play Button**: Changes color on hover
- **Duration Badge**: Shows video length

## Responsive Breakpoints

### Desktop (1024px+)
- 3-column thumbnail grid
- Full-size player
- Side-by-side video/blog layout

### Tablet (768px-1024px)
- 3-column thumbnail grid
- Stacked video/blog layout
- Slightly smaller fonts

### Mobile (480px-768px)
- 2-column thumbnail grid
- Smaller play buttons
- Compact metadata

### Small Mobile (<480px)
- 1-column thumbnail grid
- Full-width thumbnails
- Smallest fonts

## YouTube Integration

### Thumbnail Images
```
https://img.youtube.com/vi/{VIDEO_ID}/mqdefault.jpg
```
- Medium quality (320x180)
- Automatically fetched from YouTube
- No API key required

### Embed URL
```
https://www.youtube.com/embed/{VIDEO_ID}?autoplay=1
```
- Autoplay parameter for seamless playback
- Allows fullscreen, controls, etc.

## Files

### Created
- `css/stories-video.css` - Video player styles
- `js/stories-video.js` - Video player functionality
- `docs/STORIES-VIDEO-PLAYER.md` - This documentation

### Modified
- `stories.html` - Updated with video player HTML

## Browser Support

✅ Chrome/Edge (latest)
✅ Firefox (latest)
✅ Safari (latest)
✅ Mobile browsers (iOS Safari, Chrome Mobile)

Requires:
- JavaScript enabled
- YouTube embeds allowed
- CSS Grid support

## Performance

- **Lazy Loading**: YouTube iframe loads on demand
- **Optimized Images**: Medium quality thumbnails
- **Smooth Animations**: Hardware-accelerated transforms
- **Minimal JavaScript**: Simple click handlers

## Accessibility

- **ARIA Labels**: Play buttons have aria-label
- **Keyboard Navigation**: Tab through thumbnails
- **Focus States**: Visible outline on focus
- **Alt Text**: Images have descriptive alt text

## Future Enhancements

- [ ] Add more videos (scrollable carousel)
- [ ] Video playlist functionality
- [ ] Save watch history
- [ ] Like/favorite videos
- [ ] Share video functionality
- [ ] Video categories/filters
- [ ] Search videos
- [ ] Related videos suggestions

## Testing Checklist

- [ ] Main video loads on page load
- [ ] Clicking thumbnail 1 plays video 1
- [ ] Clicking thumbnail 2 plays video 2
- [ ] Clicking thumbnail 3 plays video 3
- [ ] Video auto-plays when clicked
- [ ] Page scrolls to player smoothly
- [ ] Metadata updates correctly
- [ ] Active state shows on clicked thumbnail
- [ ] Hover effects work on all thumbnails
- [ ] Responsive on desktop (3 columns)
- [ ] Responsive on tablet (3 columns, stacked)
- [ ] Responsive on mobile (2 columns)
- [ ] Responsive on small mobile (1 column)
- [ ] Play buttons visible and clickable
- [ ] Duration badges display correctly
- [ ] No console errors

## Troubleshooting

### Video Not Playing
- Check internet connection
- Verify YouTube video ID is correct
- Check if YouTube embeds are blocked
- Try different browser

### Thumbnails Not Loading
- Check YouTube thumbnail URL format
- Verify video ID is correct
- Check if images are blocked

### Layout Issues
- Clear browser cache
- Check CSS file is loaded
- Verify responsive breakpoints
- Test on different screen sizes

## Credits

- **Videos**: YouTube creators (GoodDayOfficial, Best Ever Food Review Show, FOOD WALK ASIA)
- **Thumbnails**: YouTube automatic thumbnails
- **Design**: Thai Streetfood Softpower theme
- **Implementation**: Responsive video player with vanilla JavaScript

---

**Status**: ✅ Complete
**Responsive**: ✅ Yes
**Videos**: 4 Thai street food videos
**Last Updated**: May 11, 2026
