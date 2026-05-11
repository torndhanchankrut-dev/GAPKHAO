# Street Life Stories - Modal System Guide

## Overview
The Street Life Stories feature provides an immersive modal experience for 5 different stories about Thai street food culture. Each story opens in a full-screen modal with rich content, images, quotes, and interactive elements.

## Features

### 🎨 Design Elements
- **Full-screen modal overlay** with smooth animations
- **Hero section** with large image and overlay text
- **Thai typography** using Noto Serif Thai and Playfair Display fonts
- **Color palette** matching Thai Streetfood Softpower theme:
  - Terracotta: #D96B45
  - Cream: #FFE4A0, #F5E6D3
  - Gold: #F5C97A
  - Dark: #2C2520

### 📖 Story Structure
Each story includes:
1. **Hero Section**: Large image with category badge, title (Thai), subtitle (English), and intro
2. **Content Sections**: Multiple sections with titles and detailed content
3. **Quote Section**: Highlighted quote with decorative elements
4. **Highlights Grid**: Key facts with icons (4 items per story)
5. **Map Section**: Location information with placeholder map

### 🎯 5 Stories

#### 1. แม่ค้าข้าวผัดตำนานย่านเยาวราช (Fried Rice Legend)
- **Category**: Food
- **Theme**: 30-year legendary fried rice vendor in Yaowarat
- **Highlights**: 30 years, 4.8/5 rating, 200+ customers/day, 50-80 baht

#### 2. ซอยวัดกลางเมือง (Temple Alley)
- **Category**: Culture
- **Theme**: 150-year-old temple alley preserving community life
- **Highlights**: 150+ years old, 80 households, 12 annual ceremonies, 5 large trees

#### 3. จิตรกรรมฝาผนังซอย (Street Murals)
- **Category**: Art
- **Theme**: Community street art project telling local stories
- **Highlights**: 25 murals, 12 artists, 500 sqm area, 6 months project

#### 4. ตลาดกลางคืนบรรยากาศดี (Night Market)
- **Category**: Food
- **Theme**: Night market as community gathering space
- **Highlights**: 50+ food stalls, 1,000+ visitors/day, Fri-Sun 17:00-23:00, live music Saturdays

#### 5. Bangkok After Dark
- **Category**: City
- **Theme**: Bangkok's vibrant nightlife and 24-hour culture
- **Highlights**: 50+ rooftop bars, 200+ 24-hour restaurants, 10,000+ night taxis
- **Special**: Dark theme styling

## Technical Implementation

### Files
```
css/street-life-stories.css    - Complete modal styling
js/street-life-stories.js       - Story data and modal functionality
street-life.html                - Updated with CSS/JS links
```

### JavaScript Structure

#### StoryModal Class
```javascript
class StoryModal {
  constructor()     // Initialize modal and event listeners
  init()            // Create overlay and attach handlers
  attachCardHandlers() // Add click events to all 5 cards
  open(storyId)     // Open modal with specific story
  close()           // Close modal and restore scroll
  render(story)     // Generate modal HTML from story data
}
```

#### Story Data Object
```javascript
storiesData = {
  'story-id': {
    category: 'Food|Culture|Art|City',
    title: 'Thai title',
    subtitle: 'English subtitle',
    intro: 'Introduction text',
    heroImage: 'Image URL',
    theme: 'dark' (optional),
    sections: [
      { title: 'Section title', content: 'Content...' }
    ],
    quote: {
      text: 'Quote text',
      author: 'Author name'
    },
    highlights: [
      { icon: '🎨', label: 'Label', value: 'Value' }
    ],
    mapText: 'Location information'
  }
}
```

### CSS Features

#### Animations
- Fade in overlay: `opacity 0.4s ease`
- Slide up modal: `transform translateY(50px) → 0`
- Staggered section animations: `fadeInUp` with delays
- Hover effects on cards and gallery images

#### Responsive Design
- Desktop: Full-width modal with max-width 1200px
- Mobile: Full-screen modal, adjusted padding and font sizes
- Hero height: 70vh desktop, 50vh mobile

#### Special Styling
- **Bangkok After Dark**: Dark theme with gradient background
- **Quote section**: Large decorative quotation mark
- **Highlights**: Grid layout with icons and values
- **Gallery**: Auto-fit grid with hover zoom effect

## User Interactions

### Opening a Story
1. User clicks any of the 5 story cards
2. Modal overlay fades in (0.4s)
3. Modal slides up from bottom
4. Body scroll is disabled
5. Content sections animate in with stagger

### Closing a Story
Multiple ways to close:
1. Click the ✕ close button (top-right)
2. Click outside the modal (on overlay)
3. Press ESC key
4. Modal fades out and body scroll is restored

### Keyboard Navigation
- **ESC**: Close modal
- **Tab**: Navigate through content (native browser behavior)

## Content Guidelines

### Thai Text
- Use **Noto Serif Thai** for body text
- Use **Playfair Display** for English subtitles
- Maintain proper Thai typography spacing

### Images
- Hero images: 1200px width minimum
- Aspect ratio: 16:9 or wider for hero
- Gallery images: 4:3 aspect ratio
- Use high-quality, relevant images

### Content Length
- Intro: 1-2 sentences
- Section content: 2-3 paragraphs
- Quote: 2-4 sentences
- Highlights: 4 items per story

## Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Requires JavaScript enabled
- CSS Grid and Flexbox support

## Performance
- Lazy loading for images
- Modal content generated on-demand
- Smooth 60fps animations
- Minimal DOM manipulation

## Future Enhancements
- [ ] Add real map integration (Google Maps/Leaflet)
- [ ] Add photo gallery lightbox
- [ ] Add social sharing buttons
- [ ] Add "Related Stories" section
- [ ] Add story bookmarking feature
- [ ] Add print-friendly version

## Testing Checklist
- [ ] All 5 cards open correct stories
- [ ] Modal closes with all 3 methods (button, overlay, ESC)
- [ ] Animations are smooth
- [ ] Thai text displays correctly
- [ ] Responsive on mobile devices
- [ ] Images load properly
- [ ] No console errors
- [ ] Body scroll disabled when modal open

## Troubleshooting

### Modal doesn't open
- Check if `street-life-stories.js` is loaded
- Check browser console for errors
- Verify story IDs match in data and cards

### Thai text not displaying
- Check if Noto Serif Thai font is loaded
- Verify UTF-8 encoding in HTML
- Check font-family CSS declarations

### Animations not smooth
- Check if hardware acceleration is enabled
- Reduce animation complexity on low-end devices
- Test on different browsers

## Credits
- Design: Thai Streetfood Softpower Theme
- Fonts: Google Fonts (Noto Serif Thai, Playfair Display, Lato)
- Images: Unsplash (placeholder images)
