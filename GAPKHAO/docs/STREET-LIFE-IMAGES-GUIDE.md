# Street Life Images - Custom Image Guide

## Overview
You can now add your own custom images to the Street Life page! Simply place your images in the `street-life-images/` folder with the correct file names.

## Quick Start

### 1. Prepare Your Images
You need **5 images** with these exact file names:

| File Name | Story | Category | Recommended Size |
|-----------|-------|----------|------------------|
| `fried-rice-vendor.jpg` | แม่ค้าข้าวผัดตำนานย่านเยาวราช | Food | 600x800px (portrait) |
| `temple-alley.jpg` | ซอยวัดกลางเมือง | Culture | 600x600px (square) |
| `street-murals.jpg` | จิตรกรรมฝาผนังซอย | Art | 600x600px (square) |
| `night-market.jpg` | ตลาดกลางคืนบรรยากาศดี | Food | 600x600px (square) |
| `bangkok-night.jpg` | Bangkok After Dark | City | 900x506px (landscape) |

### 2. Add Images to Folder
1. Copy your 5 images
2. Paste them into: `c:\Users\HP\Downloads\GAPKHAO\street-life-images\`
3. Make sure file names match exactly (case-sensitive!)

### 3. View Your Images
1. Run `start-server.bat`
2. Open `http://localhost:8000/street-life.html`
3. Your images will appear on the cards!

## Image Specifications

### File Format
- **Supported**: JPG, JPEG, PNG
- **Recommended**: JPG (smaller file size)
- **Avoid**: GIF, BMP, WEBP

### File Size
- **Maximum**: 1MB per image
- **Recommended**: 200-500KB per image
- **Tip**: Use compression tools like TinyPNG

### Dimensions

#### Cards 1-4 (Regular Cards)
- **Minimum Width**: 600px
- **Recommended**: 600x600px or 600x800px
- **Aspect Ratio**: 1:1 (square) or 3:4 (portrait)

#### Card 5 (Wide Card - Bangkok After Dark)
- **Minimum Width**: 900px
- **Recommended**: 900x506px or 1200x675px
- **Aspect Ratio**: 16:9 (landscape)

### Quality
- **Resolution**: 72-150 DPI
- **Clarity**: Sharp, well-focused
- **Lighting**: Well-lit, not too dark
- **Colors**: Vibrant, natural colors

## Image Content Suggestions

### 1. fried-rice-vendor.jpg (Food - Tall Card)
**What to Show:**
- Thai street food vendor cooking
- Fried rice preparation
- Wok with flames
- Vendor at work
- Yaowarat/Chinatown atmosphere

**Photography Tips:**
- Capture action (cooking, stirring)
- Show the vendor's face/hands
- Include the food being prepared
- Night scene preferred (street lights)

### 2. temple-alley.jpg (Culture)
**What to Show:**
- Thai temple in urban setting
- Traditional alley with temple
- Buddhist architecture
- Temple entrance or courtyard
- Community atmosphere

**Photography Tips:**
- Show temple details (roof, spires)
- Include surrounding buildings
- Capture daily life around temple
- Golden hour lighting ideal

### 3. street-murals.jpg (Art)
**What to Show:**
- Thai street art/murals
- Colorful wall paintings
- Urban art in Bangkok
- Community art projects
- Graffiti or traditional art

**Photography Tips:**
- Full view of mural
- Vibrant colors
- Include some context (street, people)
- Straight-on angle

### 4. night-market.jpg (Food)
**What to Show:**
- Night market atmosphere
- Food stalls at night
- Busy market scene
- Multiple vendors
- Customers browsing

**Photography Tips:**
- Capture the bustling atmosphere
- Show variety of food
- Include lights and colors
- Wide angle preferred

### 5. bangkok-night.jpg (City - Wide Card)
**What to Show:**
- Bangkok skyline at night
- City lights and buildings
- Urban nightlife scene
- Wide panoramic view
- Iconic Bangkok landmarks

**Photography Tips:**
- Shoot from elevated position
- Capture city lights
- Long exposure for light trails
- Wide landscape format

## Fallback System

### How It Works
The page uses a smart fallback system:
1. **First**: Tries to load your custom image from `street-life-images/`
2. **Fallback**: If image not found, loads Unsplash placeholder
3. **Seamless**: No broken images, always shows something

### Technical Details
```html
<img src="street-life-images/fried-rice-vendor.jpg" 
     onerror="this.src='https://images.unsplash.com/photo-...'" 
     alt="Thai street food vendor" />
```

The `onerror` attribute automatically loads the fallback image if your custom image isn't found.

## Step-by-Step Tutorial

### Option 1: Use Your Own Photos
1. **Take Photos**: Visit Thai street food locations
2. **Select Best**: Choose 5 photos matching descriptions
3. **Edit**: Crop and adjust brightness if needed
4. **Compress**: Reduce file size to <500KB
5. **Rename**: Use exact file names listed above
6. **Copy**: Place in `street-life-images/` folder
7. **Test**: Refresh the page to see your images

### Option 2: Use Stock Photos
1. **Find Photos**: Search stock photo sites
   - Unsplash.com
   - Pexels.com
   - Pixabay.com
2. **Download**: Get high-resolution versions
3. **Check License**: Ensure free for use
4. **Follow Steps 3-7** from Option 1

### Option 3: Commission Photos
1. **Hire Photographer**: Find local Thai photographer
2. **Brief**: Share this guide with them
3. **Receive**: Get photos in correct format
4. **Follow Steps 4-7** from Option 1

## Image Optimization

### Compression Tools
- **TinyPNG**: https://tinypng.com/ (online, free)
- **ImageOptim**: https://imageoptim.com/ (Mac)
- **RIOT**: https://riot-optimizer.com/ (Windows)
- **Squoosh**: https://squoosh.app/ (online, Google)

### Editing Tools
- **Photoshop**: Professional editing
- **GIMP**: Free alternative to Photoshop
- **Canva**: Easy online editor
- **Photopea**: Free online Photoshop alternative

### Cropping Guide
1. Open image in editor
2. Set aspect ratio:
   - Cards 1-4: 1:1 or 3:4
   - Card 5: 16:9
3. Crop to focus on main subject
4. Export as JPG, quality 80-90%

## Troubleshooting

### Images Not Showing
**Problem**: Page shows Unsplash images instead of yours

**Solutions**:
- ✅ Check file names match exactly (case-sensitive)
- ✅ Verify images are in `street-life-images/` folder
- ✅ Ensure file format is JPG/JPEG/PNG
- ✅ Clear browser cache (Ctrl+F5 or Cmd+Shift+R)
- ✅ Check file isn't corrupted (open in image viewer)

### Images Look Stretched
**Problem**: Images appear distorted or stretched

**Solutions**:
- ✅ Check aspect ratio matches recommendations
- ✅ Crop images to correct dimensions
- ✅ Use higher resolution images

### Images Load Slowly
**Problem**: Page takes long to load

**Solutions**:
- ✅ Compress images (aim for <500KB each)
- ✅ Use JPG format instead of PNG
- ✅ Reduce image dimensions if too large
- ✅ Use online compression tools

### Wrong Image Shows
**Problem**: Different image appears than expected

**Solutions**:
- ✅ Check file name spelling
- ✅ Verify correct image is in folder
- ✅ Clear browser cache
- ✅ Restart local server

## File Structure

```
GAPKHAO/
├── street-life-images/          ← Your images go here!
│   ├── README.md                ← Instructions
│   ├── PLACEHOLDER.txt          ← Info about placeholders
│   ├── fried-rice-vendor.jpg    ← Your image 1
│   ├── temple-alley.jpg         ← Your image 2
│   ├── street-murals.jpg        ← Your image 3
│   ├── night-market.jpg         ← Your image 4
│   └── bangkok-night.jpg        ← Your image 5
├── street-life.html             ← Page that displays images
└── start-server.bat             ← Run this to test
```

## Testing Checklist

- [ ] All 5 images added to folder
- [ ] File names match exactly
- [ ] File formats are JPG/JPEG/PNG
- [ ] File sizes under 1MB each
- [ ] Images look good in image viewer
- [ ] Server running (`start-server.bat`)
- [ ] Page loaded (`http://localhost:8000/street-life.html`)
- [ ] All 5 cards show your images
- [ ] Images not stretched or distorted
- [ ] Page loads quickly
- [ ] Images look good on mobile (resize browser)

## Example File Names (Correct)

✅ `fried-rice-vendor.jpg`
✅ `temple-alley.jpg`
✅ `street-murals.jpg`
✅ `night-market.jpg`
✅ `bangkok-night.jpg`

## Example File Names (Wrong)

❌ `Fried-Rice-Vendor.jpg` (wrong capitalization)
❌ `fried_rice_vendor.jpg` (underscores instead of hyphens)
❌ `fried-rice-vendor.JPG` (uppercase extension)
❌ `1-fried-rice-vendor.jpg` (extra prefix)
❌ `fried-rice-vendor.png` (wrong extension, use .jpg)

## Tips for Best Results

### Photography
- Use natural lighting when possible
- Capture authentic moments
- Show people and activity
- Include context (surroundings)
- Avoid overly posed shots

### Composition
- Follow rule of thirds
- Keep horizon level
- Fill the frame
- Watch for distracting backgrounds
- Use leading lines

### Editing
- Adjust brightness/contrast
- Enhance colors slightly
- Sharpen if needed
- Don't over-edit
- Keep it natural

## Where to Find Images

### Free Stock Photos
- **Unsplash**: https://unsplash.com/s/photos/thai-street-food
- **Pexels**: https://www.pexels.com/search/bangkok-street/
- **Pixabay**: https://pixabay.com/images/search/thailand-food/

### Paid Stock Photos
- **Shutterstock**: High quality, large selection
- **Getty Images**: Professional photos
- **Adobe Stock**: Integrated with Adobe apps

### Your Own Photos
- Visit Bangkok street food areas
- Yaowarat (Chinatown)
- Khao San Road
- Chatuchak Market
- Local night markets

## Summary

1. **Create 5 images** with exact file names
2. **Place in folder**: `street-life-images/`
3. **Run server**: `start-server.bat`
4. **View page**: `http://localhost:8000/street-life.html`
5. **Enjoy**: Your custom images on the cards!

---

**Folder Location**: `c:\Users\HP\Downloads\GAPKHAO\street-life-images\`
**Status**: ✅ Ready for your images
**Last Updated**: May 11, 2026
