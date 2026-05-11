# 🖼️ Background Image Setup Guide

## ✅ What's Done

The background image system is now set up and ready to use:

- ✅ Image file: `backgrounds/must-try-bg.jpg` (Thai street market image)
- ✅ CSS configured: `css/homepage-sections.css`
- ✅ Path updated to work with local server
- ✅ Test file created: `test-background.html`

---

## 🚀 How to View the Website

### **Option 1: Use Python (Recommended - Easiest)**

1. Open Command Prompt (cmd)
2. Navigate to your project folder:
   ```
   cd c:\Users\HP\Downloads\GAPKHAO
   ```
3. Run this command:
   ```
   python -m http.server 8000
   ```
4. Open your browser and go to:
   ```
   http://localhost:8000
   ```
5. The background image should now appear! 🎉

### **Option 2: Use Node.js**

1. Open Command Prompt (cmd)
2. Navigate to your project folder:
   ```
   cd c:\Users\HP\Downloads\GAPKHAO
   ```
3. Run this command:
   ```
   npx http-server
   ```
4. Open your browser and go to:
   ```
   http://localhost:8080
   ```

### **Option 3: Use Live Server (VS Code)**

1. Install "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"
4. Browser opens automatically with the background image working

---

## 🧪 Test the Background Image

1. Open `test-background.html` in your browser (via local server)
2. You should see the Thai street market image behind the white box
3. If you see it, the background is working correctly!

---

## 📁 File Structure

```
GAPKHAO/
├── index.html                    ← Main page
├── explore.html
├── street-life.html
├── stories.html
├── planer.html
├── test-background.html          ← Test file for background
├── css/
│   ├── style.css
│   ├── homepage-sections.css     ← Contains background CSS
│   └── must-try.css
├── js/
│   ├── main.js
│   ├── homepage-sections.js
│   ├── must-try.js
│   └── explore-map.js
├── images/                       ← Street food images
│   ├── street-food-1.jpg
│   ├── street-food-2.jpg
│   ├── street-food-3.jpg
│   └── street-food-4.jpg
├── must-try-images/              ← Dish images
│   ├── pad-thai.jpg
│   ├── boat-noodles.jpg
│   ├── som-tam.jpg
│   └── mango-sticky-rice.jpg
└── backgrounds/                  ← Background images
    └── must-try-bg.jpg           ← Thai street market image
```

---

## 🎨 Customizing the Background

### **Change the Background Image**

1. Replace `backgrounds/must-try-bg.jpg` with your own image
2. Make sure it's named exactly `must-try-bg.jpg`
3. Refresh your browser (Ctrl+F5)

### **Adjust the Overlay**

Edit `css/homepage-sections.css` and find this section:

```css
.must-try-section {
  background-image: 
    linear-gradient(135deg, rgba(255, 228, 160, 0.75) 0%, rgba(253, 217, 138, 0.75) 100%),
    url('../backgrounds/must-try-bg.jpg');
}
```

- Change `0.75` to make overlay lighter (0.5) or darker (0.9)
- The gradient creates the golden overlay effect

---

## ❓ Troubleshooting

### **Image Still Not Showing?**

1. **Clear browser cache**: Press `Ctrl+F5`
2. **Check file exists**: Look in `backgrounds/` folder
3. **Use local server**: Don't open HTML directly (file://)
4. **Check console**: Press `F12` and look for errors

### **Image Shows But Looks Wrong?**

This is normal! The image has:
- Golden overlay applied
- Reduced saturation for muted look
- Brightness adjustment

---

## 💡 Tips

- Always use a **local server** (Python, Node, or Live Server)
- Don't open HTML files directly with `file://` protocol
- The background image is **fixed** - it stays in place when scrolling
- The overlay ensures text is readable over the image

---

## ✨ You're All Set!

Your background image is ready to go. Just run a local server and enjoy! 🍜

