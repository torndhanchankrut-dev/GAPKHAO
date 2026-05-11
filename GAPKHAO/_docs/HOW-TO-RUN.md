# 🎬 How to Run Your Website - Step by Step

## ⚡ The Easiest Way (Recommended)

### **Step 1: Find the Starter Script**
Look in your `GAPKHAO` folder for a file named:
```
start-server.bat
```

### **Step 2: Double-Click It**
Double-click `start-server.bat` and a command window will open.

You'll see something like:
```
╔════════════════════════════════════════════════════════════╗
║         GAPKHAO - Local Server Starter                     ║
╚════════════════════════════════════════════════════════════╝

✅ Python found!

🚀 Starting local server...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📍 Open your browser and go to:

   http://localhost:8000

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Press Ctrl+C to stop the server
```

### **Step 3: Open Your Browser**
1. Open any web browser (Chrome, Firefox, Edge, etc.)
2. In the address bar, type:
   ```
   http://localhost:8000
   ```
3. Press Enter

### **Step 4: Enjoy!**
Your website loads with the background image! 🎉

---

## 🔧 Alternative Method (Manual)

If `start-server.bat` doesn't work, try this:

### **Step 1: Open Command Prompt**
1. Press `Windows Key + R`
2. Type: `cmd`
3. Press Enter

### **Step 2: Navigate to Your Folder**
In the command prompt, type:
```
cd c:\Users\HP\Downloads\GAPKHAO
```
Press Enter.

### **Step 3: Start the Server**
Type:
```
python -m http.server 8000
```
Press Enter.

You should see:
```
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
```

### **Step 4: Open Browser**
1. Open your browser
2. Go to: `http://localhost:8000`
3. Done! 🎉

---

## 🛑 Stopping the Server

When you're done:
1. Go back to the command window
2. Press `Ctrl + C`
3. Type `Y` and press Enter
4. The server stops

---

## ❓ Troubleshooting

### **"Python is not installed"**
- Install Python from: https://www.python.org/downloads/
- Make sure to check "Add Python to PATH"
- Restart your computer
- Try again

### **"Port 8000 already in use"**
- Another program is using port 8000
- Try a different port:
  ```
  python -m http.server 8001
  ```
- Then go to: `http://localhost:8001`

### **"Connection refused"**
- Make sure the server is running (check command window)
- Make sure you're using `http://` not `https://`
- Try refreshing the page (Ctrl+F5)

### **Background Image Not Showing**
- Make sure you're using `http://localhost:8000`
- Don't open HTML files directly (file://)
- Clear browser cache (Ctrl+F5)
- Check that `backgrounds/must-try-bg.jpg` exists

---

## 📋 Checklist

- [ ] Found `start-server.bat` in GAPKHAO folder
- [ ] Double-clicked it (or ran Python command)
- [ ] Command window opened
- [ ] Opened browser to `http://localhost:8000`
- [ ] Website loaded
- [ ] Background image visible in Must-Try section
- [ ] Navigation links work
- [ ] All sections display correctly

---

## 🎯 What You Should See

### **Homepage:**
- Hero banner with street food images
- Navigation menu at top

### **Must-Try Dishes Section:**
- **Background:** Thai street market image with golden overlay
- **Cards:** 4 Polaroid-style dish cards
- **Layout:** Responsive grid

### **Other Sections:**
- Trending Destinations with Bangkok map
- Tips & Etiquette with notepad design
- Quick Planner with tuk-tuk illustration
- Community Memory Wall with scattered cards

### **Navigation:**
- All links work (Home, Explore, Street Life, Stories, Planer)
- Pages load correctly

---

## 💡 Tips

1. **Keep the command window open** while using the website
2. **Don't close the command window** or the server stops
3. **To stop:** Press `Ctrl+C` in the command window
4. **To restart:** Double-click `start-server.bat` again
5. **Multiple tabs:** You can open multiple browser tabs to the same URL

---

## 🎉 You're Ready!

Your website is ready to run. Just follow these steps and enjoy! 🍜✨

**Questions?** Check the other guide files:
- `QUICK-START.md` - Quick overview
- `BACKGROUND-SETUP.md` - Background image details
- `FIX-SUMMARY.md` - What was fixed

