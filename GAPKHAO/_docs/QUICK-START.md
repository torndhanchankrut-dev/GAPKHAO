# 🚀 GAPKHAO - Quick Start Guide

## ⚡ Get Started in 30 Seconds

### **Windows Users - Easiest Way:**

1. **Double-click** `start-server.bat` in your project folder
2. A command window opens
3. **Copy this URL** and paste in your browser:
   ```
   http://localhost:8000
   ```
4. Done! Your website is running with the background image! 🎉

---

## 🎯 What You'll See

- ✅ Homepage with hero banner
- ✅ Must-Try Dishes section with **Thai street market background image**
- ✅ Trending Destinations with Bangkok map
- ✅ Tips & Etiquette section
- ✅ Quick Planner with tuk-tuk illustration
- ✅ Community Memory Wall
- ✅ All navigation links working

---

## 📋 Alternative Methods

### **Method 1: Python Command (Manual)**

```bash
cd c:\Users\HP\Downloads\GAPKHAO
python -m http.server 8000
```

Then open: `http://localhost:8000`

### **Method 2: Node.js**

```bash
cd c:\Users\HP\Downloads\GAPKHAO
npx http-server
```

Then open: `http://localhost:8080`

### **Method 3: VS Code Live Server**

1. Install "Live Server" extension
2. Right-click `index.html`
3. Click "Open with Live Server"

---

## 🎨 Background Image

- **Location:** `backgrounds/must-try-bg.jpg`
- **Size:** 554 KB
- **Style:** Muted Thai street market image with golden overlay
- **Effect:** Fixed background that stays in place when scrolling

### **Change the Background:**

1. Replace `backgrounds/must-try-bg.jpg` with your own image
2. Keep the filename the same
3. Refresh browser (Ctrl+F5)

---

## 📁 Project Structure

```
GAPKHAO/
├── 📄 index.html              ← Main page
├── 📄 explore.html            ← Explore page
├── 📄 street-life.html        ← Street Life page
├── 📄 stories.html            ← Stories page
├── 📄 planer.html             ← Planner page
├── 📄 start-server.bat        ← Click to start server ⭐
├── 📁 css/                    ← Stylesheets
│   ├── style.css
│   ├── homepage-sections.css
│   └── must-try.css
├── 📁 js/                     ← JavaScript files
│   ├── main.js
│   ├── homepage-sections.js
│   ├── must-try.js
│   └── explore-map.js
├── 📁 images/                 ← Street food images
├── 📁 must-try-images/        ← Dish images
└── 📁 backgrounds/            ← Background images
    └── must-try-bg.jpg        ← Thai street market
```

---

## ✨ Features

### **Must-Try Dishes Section**
- 4-column responsive grid
- Polaroid-style cards with rotation
- Thai street market background
- "Find Near Me" buttons

### **Trending Destinations**
- CSS-illustrated Bangkok map
- River path and location pins
- Interactive hover effects

### **Tips & Etiquette**
- CSS notepad design
- Ordering tips with bullet points
- Decorative condiment jars

### **Quick Planner**
- Dark cobblestone texture
- Tuk-tuk illustration
- 2-hour itinerary with ratings

### **Community Memory Wall**
- 6 scattered Polaroid cards
- User memory placeholders
- Responsive grid layout

---

## 🔧 Troubleshooting

### **Background Image Not Showing?**

1. **Use local server** - Don't open HTML directly
2. **Clear cache** - Press `Ctrl+F5`
3. **Check file** - Verify `backgrounds/must-try-bg.jpg` exists
4. **Check console** - Press `F12` for errors

### **Pages Not Loading?**

1. All pages are at root level
2. Navigation links are correct
3. CSS and JS paths use `css/` and `js/`

### **Styles Look Wrong?**

1. Clear browser cache (`Ctrl+F5`)
2. Check CSS files are loading (F12 → Network tab)
3. Verify all CSS files are linked in HTML

---

## 📞 Need Help?

1. **Check BACKGROUND-SETUP.md** - Detailed background setup
2. **Check FINAL-SETUP.md** - Complete project setup
3. **Check README.md** - Project documentation
4. **Check browser console** - Press `F12` for errors

---

## 🎉 You're Ready!

Your GAPKHAO website is fully set up with:
- ✅ All sections designed and styled
- ✅ Background image configured
- ✅ Navigation working
- ✅ Responsive design
- ✅ Interactive elements

**Just run `start-server.bat` and enjoy!** 🍜✨

