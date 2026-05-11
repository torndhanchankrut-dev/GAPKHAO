# GAPKHAO - Thai Street Food Website

## 📁 Project Structure

```
GAPKHAO/
├── index.html                          # Main homepage
├── css/                                # Stylesheets
│   ├── style.css                       # Main styles
│   ├── homepage-sections.css           # New homepage sections
│   └── must-try.css                    # Must-try dishes section
├── js/                                 # JavaScript files
│   ├── main.js                         # Main functionality
│   ├── homepage-sections.js            # Homepage interactions
│   ├── must-try.js                     # Must-try section interactions
│   └── explore-map.js                  # Map functionality
├── pages/                              # Additional pages
│   ├── explore.html                    # Explore page
│   ├── street-life.html                # Street life page
│   ├── stories.html                    # Stories page
│   └── planer.html                     # Planner page
├── images/                             # Static images
│   ├── street-food-1.jpg
│   ├── street-food-2.jpg
│   ├── street-food-3.jpg
│   └── street-food-4.jpg
├── must-try-images/                    # Custom dish images folder
│   ├── README.txt
│   ├── IMAGE-GUIDE.md
│   ├── pad-thai.jpg                    # (add your images here)
│   ├── som-tam.jpg
│   ├── boat-noodles.jpg
│   └── mango-sticky-rice.jpg
├── docs/                               # Documentation
│   ├── HOMEPAGE-SECTIONS-GUIDE.md      # Homepage design guide
│   ├── MUST-TRY-SECTION-UPDATE.md      # Must-try section guide
│   └── INSTRUCTIONS.txt                # Original instructions
├── assets/                             # Reserved for future assets
├── config/                             # Reserved for configuration
├── .vscode/                            # VS Code settings
└── README.md                           # This file
```

---

## 🚀 Quick Start

### 1. **Open the Website**
   - Open `index.html` in your browser
   - Or use a local server: `python -m http.server 8000`

### 2. **Add Custom Images**
   - Place dish images in `must-try-images/` folder
   - Required filenames:
     - `pad-thai.jpg`
     - `som-tam.jpg`
     - `boat-noodles.jpg`
     - `mango-sticky-rice.jpg`

### 3. **Customize Content**
   - Edit HTML files in root and `pages/` folder
   - Modify CSS in `css/` folder
   - Update JavaScript in `js/` folder

---

## 📄 File Descriptions

### **Root Files**
- **index.html** - Main homepage with hero banner and new sections

### **CSS Files** (`css/`)
- **style.css** - Main stylesheet (navbar, footer, base styles)
- **homepage-sections.css** - New homepage sections (Polaroid cards, map, planner, community)
- **must-try.css** - Must-try dishes section styling

### **JavaScript Files** (`js/`)
- **main.js** - Core functionality (navbar, scroll effects, hamburger menu)
- **homepage-sections.js** - Interactive elements (map pins, buttons, animations)
- **must-try.js** - Must-try section interactions
- **explore-map.js** - Interactive map functionality

### **Pages** (`pages/`)
- **explore.html** - Street food exploration with interactive map
- **street-life.html** - Street life gallery and stories
- **stories.html** - Blog and vendor stories
- **planer.html** - Trip planner tool

### **Images** (`images/`)
- Hero banner images (street-food-1.jpg through street-food-4.jpg)

### **Custom Images** (`must-try-images/`)
- Folder for your own dish photos
- See `IMAGE-GUIDE.md` for specifications

### **Documentation** (`docs/`)
- **HOMEPAGE-SECTIONS-GUIDE.md** - Complete guide to new homepage design
- **MUST-TRY-SECTION-UPDATE.md** - Must-try section documentation
- **INSTRUCTIONS.txt** - Original project instructions

---

## 🎨 Design Features

### **Homepage Sections**
1. **Hero Banner** - Full-screen intro with image grid
2. **Ticker Strip** - Scrolling text with Thai culture keywords
3. **Must-Try Dishes** - 4-column Polaroid-style cards
4. **Trending Destinations** - CSS-illustrated Bangkok map with pins
5. **Tips & Etiquette** - CSS notepad with ordering tips
6. **Quick Planner** - Dark section with tuk-tuk and itinerary
7. **Community Memory Wall** - Scattered Polaroid cards

### **Color Palette**
- **#FFE4A0** - Golden yellow (highlight)
- **#F5C97A** - Warm amber (background)
- **#D96B45** - Terra cotta (darker background)
- **#2C2520** - Deep charcoal (header/dark sections)

### **Typography**
- **Playfair Display** - Headers and elegant titles
- **Kanit** - Body text and Thai content
- **Noto Serif Thai** - Thai dish names
- **Dancing Script** - Script headings
- **Lato** - English names and labels

---

## 🔧 How to Customize

### **Change Colors**
Edit `css/style.css` and `css/homepage-sections.css`:
```css
:root {
  --color-highlight: #FFE4A0;  /* Change this */
  --color-background: #F5C97A;
  --color-darker-bg: #D96B45;
  --color-header: #2C2520;
}
```

### **Update Navigation Links**
Edit the `<nav>` section in:
- `index.html` (root level)
- `pages/explore.html` (uses `../` for parent directory)
- `pages/street-life.html`
- `pages/stories.html`
- `pages/planer.html`

### **Add New Pages**
1. Create new HTML file in `pages/` folder
2. Update navigation links in all HTML files
3. Link to `../css/style.css` for styles
4. Link to `../js/main.js` for functionality

### **Modify Animations**
Edit timing and effects in:
- `css/homepage-sections.css` - Scroll animations, hover effects
- `js/homepage-sections.js` - Interactive behaviors

---

## 📱 Responsive Breakpoints

- **Desktop** (1024px+) - Full layout with all features
- **Tablet** (768px - 1024px) - Adjusted grid columns
- **Mobile** (<768px) - Single column, optimized spacing

---

## 🎯 Key Features

✅ **Responsive Design** - Works on all devices
✅ **CSS Illustrations** - Map, tuk-tuk, notepad, jars (no images needed)
✅ **Interactive Elements** - Buttons, pins, cards with animations
✅ **Smooth Animations** - Scroll effects, hover transitions
✅ **Thai Typography** - Proper fonts for Thai text
✅ **Organized Structure** - Clean folder organization
✅ **Well Documented** - Comprehensive guides included

---

## 📚 Documentation Files

Read these for detailed information:

1. **HOMEPAGE-SECTIONS-GUIDE.md** - Complete guide to new homepage design
   - Section breakdown
   - CSS illustrations explained
   - Customization instructions
   - Troubleshooting tips

2. **MUST-TRY-SECTION-UPDATE.md** - Must-try dishes section
   - Design features
   - How to add images
   - Interactive functionality

3. **IMAGE-GUIDE.md** (in must-try-images/) - Image specifications
   - Required image names
   - Recommended sizes
   - Where to find images

---

## 🚀 Deployment

### **Local Testing**
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000
```

### **Upload to Server**
1. Upload all files maintaining folder structure
2. Ensure CSS and JS paths are correct
3. Test all links and images
4. Verify responsive design on mobile

---

## 🐛 Troubleshooting

### **Images Not Showing**
- Check file paths (use `../` for pages folder)
- Verify image files exist in correct folders
- Check browser console for errors

### **Styles Not Applied**
- Clear browser cache (Ctrl+F5)
- Verify CSS file paths
- Check for CSS conflicts

### **Links Not Working**
- Verify relative paths (use `../` from pages folder)
- Check file names match exactly
- Test in different browsers

### **Animations Not Working**
- Ensure JavaScript files are loaded
- Check browser console for errors
- Verify Intersection Observer support

---

## 📞 Support

For issues or questions:
1. Check the documentation files in `docs/`
2. Review the specific section guide (HOMEPAGE-SECTIONS-GUIDE.md)
3. Check browser console for error messages
4. Verify file paths and folder structure

---

## 📝 Notes

- All CSS illustrations use pure CSS (no image files)
- JavaScript uses modern APIs (Intersection Observer, etc.)
- Fully responsive and mobile-friendly
- Optimized for performance
- Clean, maintainable code structure

---

## 🎉 Enjoy!

Your GAPKHAO website is ready to showcase Thai street food culture! 🍜✨

Last Updated: May 11, 2026
