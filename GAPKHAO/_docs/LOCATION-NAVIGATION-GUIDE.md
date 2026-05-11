# 📍 Location Navigation Feature

## Overview

The location navigation feature allows users to click on location pins in the "Trending Street Food Destinations" section on the homepage and be automatically taken to the Explore page with that specific location displayed on the map.

---

## 🎯 How It Works

### User Flow
1. User visits the homepage
2. Scrolls to "Trending Street Food Destinations" section
3. Clicks on one of the three location pins:
   - **Chinatown** (left pin)
   - **Food Staller** (center pin)
   - **Street Lamp** (right pin)
4. Page navigates to `explore.html`
5. Map automatically centers on the selected location
6. Location detail panel opens automatically
7. Corresponding place card is highlighted in the sidebar

---

## 🔧 Technical Implementation

### Files Created/Modified

#### New Files
- **`js/trending-navigation.js`** - Handles click events and navigation

#### Modified Files
- **`js/explore-map.js`** - Added location detection on page load
- **`index.html`** - Added trending-navigation.js script
- **`explore.html`** - Fixed JavaScript paths
- **`css/trending-curiosity.css`** - Enhanced pin hover/active states

---

## 📋 Location Mappings

### Homepage Pins → Explore Locations

| Pin Name | Location ID | Explore Page Location | Coordinates |
|----------|-------------|----------------------|-------------|
| Chinatown | 2 | Yaowarat Night Walk | 13.7398, 100.5066 |
| Food Staller | 1 | Nai Ek Roll Noodle | 13.7563, 100.5018 |
| Street Lamp | 5 | Bang Rak Street Food | 13.7240, 100.5260 |

---

## 💻 Code Structure

### trending-navigation.js

```javascript
// Location mappings
const trendingLocations = {
  'chinatown': { id: 2, name: 'Yaowarat Night Walk', ... },
  'food-staller': { id: 1, name: 'Nai Ek Roll Noodle', ... },
  'street-lamp': { id: 5, name: 'Bang Rak Street Food', ... }
};

// Click handler
pin.addEventListener('click', function() {
  // Store location in sessionStorage
  sessionStorage.setItem('selectedLocation', JSON.stringify(location));
  
  // Navigate to explore page
  window.location.href = 'explore.html';
});
```

### explore-map.js (Updated)

```javascript
// Check for selected location on page load
const selectedLocationData = sessionStorage.getItem('selectedLocation');
if (selectedLocationData) {
  const locationData = JSON.parse(selectedLocationData);
  
  // Center map on location
  map.setView([locationData.lat, locationData.lng], locationData.zoom);
  
  // Show place detail
  showPlaceDetail(location);
  
  // Clear session storage
  sessionStorage.removeItem('selectedLocation');
}
```

---

## 🎨 Visual Feedback

### Hover State
- Pin scales to 1.3x
- Label scales to 1.1x
- Golden glow effect
- Smooth transition (0.3s)

### Active State (Click)
- Pin scales to 1.5x
- Enhanced shadow
- Stronger golden glow
- Brief animation before navigation

### CSS
```css
.location-pin:hover {
  transform: rotate(-45deg) scale(1.3);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3),
              0 0 8px rgba(255, 215, 0, 0.4);
}

.location-pin:active {
  transform: rotate(-45deg) scale(1.5);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.4),
              0 0 12px rgba(255, 215, 0, 0.6);
}
```

---

## 🔄 Data Flow

```
Homepage (index.html)
    ↓
User clicks location pin
    ↓
trending-navigation.js captures click
    ↓
Location data stored in sessionStorage
    ↓
Navigate to explore.html
    ↓
explore-map.js reads sessionStorage
    ↓
Map centers on location
    ↓
Detail panel opens
    ↓
Place card highlighted
    ↓
sessionStorage cleared
```

---

## 🎯 Features

### Automatic Map Centering
- Map zooms to level 15 (street level)
- Smooth animation to location
- 500ms delay for better UX

### Detail Panel Auto-Open
- Shows location information
- Displays images
- Shows ratings and distance
- Provides "Start Walking" button

### Sidebar Highlighting
- Corresponding place card highlighted
- Auto-scrolls into view
- Smooth scroll animation

### Session Management
- Uses sessionStorage (temporary)
- Data cleared after use
- No persistent storage

---

## 🔧 Customization

### Add New Location Mapping

Edit `js/trending-navigation.js`:

```javascript
const trendingLocations = {
  'new-location': {
    id: 7,  // Must match ID in explore-map.js locations array
    name: 'New Location Name',
    lat: 13.7500,
    lng: 100.5000,
    zoom: 15
  }
};
```

### Change Animation Timing

Edit `js/trending-navigation.js`:

```javascript
setTimeout(() => {
  window.location.href = 'explore.html';
}, 300);  // Change delay (milliseconds)
```

### Modify Zoom Level

Edit location mapping:

```javascript
'chinatown': {
  id: 2,
  zoom: 16  // Closer zoom (higher number)
}
```

---

## 🐛 Troubleshooting

### Pin Not Clickable
- Check if `trending-navigation.js` is loaded
- Verify pin has correct class name
- Check browser console for errors

### Navigation Not Working
- Verify `explore.html` path is correct
- Check sessionStorage is enabled
- Ensure JavaScript is not blocked

### Map Not Centering
- Check location ID matches in both files
- Verify coordinates are correct
- Check map initialization timing

### Detail Panel Not Opening
- Verify location exists in `locations` array
- Check `showPlaceDetail()` function
- Ensure panel HTML structure is correct

---

## 📱 Browser Compatibility

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers
- ✅ sessionStorage supported in all modern browsers

---

## 🚀 Performance

- **Lightweight**: ~2KB JavaScript
- **Fast**: Instant navigation
- **Efficient**: Uses sessionStorage (no server calls)
- **Smooth**: CSS transitions for visual feedback

---

## 🎯 User Experience

### Benefits
- ✅ Seamless navigation between pages
- ✅ Context preserved (selected location)
- ✅ Visual feedback on interaction
- ✅ Automatic map positioning
- ✅ No manual searching required

### Flow
1. **Discover** location on homepage
2. **Click** to explore
3. **View** on interactive map
4. **Learn** about the location
5. **Navigate** to the place

---

## 📝 Future Enhancements

### Possible Additions
- Add animation during page transition
- Store multiple locations for comparison
- Add "Back to Homepage" button with context
- Implement URL parameters for direct linking
- Add social sharing with location context
- Track popular locations with analytics

---

## ✅ Testing Checklist

- [ ] Click each pin (Chinatown, Food Staller, Street Lamp)
- [ ] Verify navigation to explore page
- [ ] Check map centers on correct location
- [ ] Confirm detail panel opens
- [ ] Verify place card is highlighted
- [ ] Test on mobile devices
- [ ] Check browser console for errors
- [ ] Verify sessionStorage is cleared

---

## 🎉 Summary

The location navigation feature provides a seamless connection between the homepage's "Trending Street Food Destinations" section and the Explore page's interactive map. Users can click on any location pin and be instantly taken to the detailed view of that location on the map, creating an intuitive and engaging user experience.

**Key Features:**
- ✨ One-click navigation
- 🗺️ Automatic map centering
- 📍 Location detail auto-display
- 🎯 Sidebar highlighting
- ⚡ Fast and responsive
- 📱 Mobile-friendly

