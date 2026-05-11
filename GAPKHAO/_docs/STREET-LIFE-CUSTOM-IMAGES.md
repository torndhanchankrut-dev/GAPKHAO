# Street Life - Custom Images Feature ✅

## What Was Created

A dedicated folder system for adding custom images to the Street Life page with automatic fallback to placeholder images.

## Folder Structure

```
GAPKHAO/
└── street-life-images/          ← NEW FOLDER!
    ├── README.md                ← Full instructions
    ├── QUICK-GUIDE.txt          ← Quick reference
    ├── PLACEHOLDER.txt          ← Placeholder info
    ├── fried-rice-vendor.jpg    ← Your image 1 (add this)
    ├── temple-alley.jpg         ← Your image 2 (add this)
    ├── street-murals.jpg        ← Your image 3 (add this)
    ├── night-market.jpg         ← Your image 4 (add this)
    └── bangkok-night.jpg        ← Your image 5 (add this)
```

## 5 Images Needed

| # | File Name | Story | Category | Size |
|---|-----------|-------|----------|------|
| 1 | `fried-rice-vendor.jpg` | แม่ค้าข้าวผัดตำนานย่านเยาวราช | Food | 600x800px |
| 2 | `temple-alley.jpg` | ซอยวัดกลางเมือง | Culture | 600x600px |
| 3 | `street-murals.jpg` | จิตรกรรมฝาผนังซอย | Art | 600x600px |
| 4 | `night-market.jpg` | ตลาดกลางคืนบรรยากาศดี | Food | 600x600px |
| 5 | `bangkok-night.jpg` | Bangkok After Dark | City | 900x506px |

## How It Works

### Smart Fallback System
```html
<img src="street-life-images/fried-rice-vendor.jpg" 
     onerror="this.src='https://images.unsplash.com/photo-...'" />
```

1. **First**: Tries to load your custom image
2. **Fallback**: If not found, loads Unsplash placeholder
3. **Result**: No broken images, always shows something!

### User Experience
- ✅ Add images → Shows YOUR images
- ✅ No images → Shows placeholder images
- ✅ Partial images → Shows mix of yours and placeholders
- ✅ Wrong names → Shows placeholders for those cards

## Quick Start

### For Users
1. Get 5 photos of Thai street life
2. Rename them exactly as listed above
3. Copy to `street-life-images/` folder
4. Refresh page → See your images!

### File Requirements
- **Format**: JPG, JPEG, or PNG
- **Size**: Under 500KB each
- **Quality**: High resolution, well-lit
- **Names**: EXACTLY as listed (case-sensitive)

## Files Created

### Documentation
- ✅ `street-life-images/README.md` - Full guide (1000+ lines)
- ✅ `street-life-images/QUICK-GUIDE.txt` - Quick reference
- ✅ `street-life-images/PLACEHOLDER.txt` - Placeholder info
- ✅ `docs/STREET-LIFE-IMAGES-GUIDE.md` - Complete documentation
- ✅ `_docs/STREET-LIFE-CUSTOM-IMAGES.md` - This file

### Code Changes
- ✅ `street-life.html` - Updated image paths with fallback

## Technical Implementation

### HTML Changes
**Before:**
```html
<img src="https://images.unsplash.com/photo-..." />
```

**After:**
```html
<img src="street-life-images/fried-rice-vendor.jpg" 
     onerror="this.src='https://images.unsplash.com/photo-...'" />
```

### Benefits
- ✅ No broken images
- ✅ Graceful degradation
- ✅ Easy to add custom images
- ✅ No code changes needed
- ✅ Works offline (with custom images)

## Image Specifications

### Card 1: Fried Rice Vendor (Tall)
- **Aspect Ratio**: 3:4 (portrait)
- **Recommended**: 600x800px
- **Content**: Street food vendor cooking

### Cards 2-4: Temple, Murals, Market (Square)
- **Aspect Ratio**: 1:1 (square)
- **Recommended**: 600x600px
- **Content**: Various Thai street scenes

### Card 5: Bangkok Night (Wide)
- **Aspect Ratio**: 16:9 (landscape)
- **Recommended**: 900x506px
- **Content**: Bangkok skyline at night

## Testing

### Test Scenarios
1. **No images**: Shows all placeholders ✅
2. **All images**: Shows all custom images ✅
3. **Some images**: Shows mix ✅
4. **Wrong names**: Shows placeholders ✅
5. **Corrupted file**: Shows placeholder ✅

### Browser Compatibility
✅ Chrome/Edge
✅ Firefox
✅ Safari
✅ Mobile browsers

## User Instructions

### Step-by-Step
1. **Prepare**: Get 5 photos
2. **Rename**: Use exact file names
3. **Optimize**: Compress to <500KB
4. **Copy**: Place in `street-life-images/`
5. **Test**: Run server and view page
6. **Enjoy**: See your images!

### Troubleshooting
- **Images not showing**: Check file names (case-sensitive)
- **Stretched images**: Check aspect ratio
- **Slow loading**: Compress images
- **Wrong image**: Verify file name

## Documentation Hierarchy

1. **Quick Start**: `street-life-images/QUICK-GUIDE.txt`
2. **Full Guide**: `street-life-images/README.md`
3. **Technical**: `docs/STREET-LIFE-IMAGES-GUIDE.md`
4. **Summary**: `_docs/STREET-LIFE-CUSTOM-IMAGES.md` (this file)

## Benefits

### For Users
- ✅ Easy to add custom images
- ✅ No coding required
- ✅ Clear instructions
- ✅ Automatic fallback

### For Developers
- ✅ Simple implementation
- ✅ No database needed
- ✅ File-based system
- ✅ Graceful error handling

### For Project
- ✅ Customizable content
- ✅ Professional appearance
- ✅ User-friendly
- ✅ Well-documented

## Future Enhancements

- [ ] Image upload interface
- [ ] Image cropping tool
- [ ] Automatic compression
- [ ] Image gallery management
- [ ] Multiple image sets
- [ ] Image metadata editor

## Summary

Created a complete custom image system for the Street Life page:
- ✅ Dedicated folder (`street-life-images/`)
- ✅ 5 image slots with specific names
- ✅ Automatic fallback system
- ✅ Comprehensive documentation
- ✅ Easy to use (just copy files)
- ✅ No broken images ever

Users can now personalize the Street Life page with their own Thai street food photos!

---

**Status**: ✅ COMPLETE
**Folder**: `street-life-images/`
**Images Needed**: 5
**Fallback**: Automatic
**Last Updated**: May 11, 2026
