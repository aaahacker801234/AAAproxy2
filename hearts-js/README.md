# ❤️ <3us-JS

A lightweight, minimalist GUI framework for web projects. Inspired by Car Axle Client but cleaner, faster, and easier to customize.

![Version](https://img.shields.io/badge/version-1.0-ff1493?style=flat-square)
![License](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)
![Made with ❤️](https://img.shields.io/badge/made%20with-%E2%9D%A4%EF%B8%8F-ff1493?style=flat-square)

## ✨ Features

- 🎨 **Beautiful Dark Theme** - Hot pink accents with sleek dark background
- 📱 **Responsive Design** - Works on desktop, tablet, and mobile
- ⚡ **Lightweight** - No dependencies, pure vanilla JS
- 🔧 **Easy to Customize** - Simple CSS variables for theming
- 🎮 **Games Support** - Browse and play games
- 🛠️ **Built-in Tools** - Console, storage viewer, network info
- 🔐 **Proxy Support** - Proxy switcher and status checker
- 🎭 **Tab Cloak** - Disguise as another website
- 🔌 **Bookmarklet** - Load on any website instantly

## 📁 Files

```
hearts-js/
├── index.html       # Main HTML template
├── style.css        # Styling (customizable theme)
├── script.js        # Core HeartsJS class
├── bookmarklet.js   # Bookmarklet code
└── README.md        # This file
```

## 🚀 Quick Start

### Direct Usage

1. Download all files to your server
2. Include in your HTML:

```html
<link rel="stylesheet" href="hearts-js/style.css">
<script src="hearts-js/script.js"></script>
```

3. Open `hearts-js/index.html` in your browser

### Bookmarklet Usage

1. Create a new bookmark in your browser
2. Name it: `❤️ <3us-JS`
3. Paste this in the URL field:

```javascript
javascript:(function(){const s=document.createElement('script');s.src='https://cdn.jsdelivr.net/gh/aaahacker801234/AAAproxy2@hearts-js-gui/hearts-js/script.js';document.head.appendChild(s);const l=document.createElement('link');l.rel='stylesheet';l.href='https://cdn.jsdelivr.net/gh/aaahacker801234/AAAproxy2@hearts-js-gui/hearts-js/style.css';document.head.appendChild(l);const f=document.createElement('link');f.href='https://fonts.googleapis.com/css2?family=Comfortaa:wght@300;400;500;600;700&display=swap';f.rel='stylesheet';document.head.appendChild(f);const h=document.createElement('div');h.id='app-container';h.innerHTML='<div id="main-app" class="center-content w-max h-max font-main color-white fixed z-max" style="pointer-events: none"><div class="fixed layer1 z-max rounded-lg" id="hearts-app" style="pointer-events: all; width: 80%; height: 80%; display: flex; flex-direction: row;"><div class="sidebar"></div><div class="content"></div></div></div>';document.body.appendChild(h);})();
```

4. Click the bookmark on any website to load <3us-JS!

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `\` or `\|` | Toggle visibility |
| `F2` | About dialog |

## 🎨 Customization

### Theme Colors

Edit the CSS variables in `style.css`:

```css
:root {
    --primary: #ff1493;        /* Hot pink - main color */
    --primary-dark: #c71585;   /* Darker pink */
    --secondary: #1a1a1a;      /* Dark background */
    --tertiary: #2a2a2a;       /* Slightly lighter dark */
    --accent: #ffb800;         /* Gold accent */
    --text: #ffffff;           /* White text */
    --text-dim: #cccccc;       /* Dimmed text */
}
```

### Custom Modules

Extend the `HeartsJS` class in `script.js`:

```javascript
renderCustom() {
    return `
        <div class="module">
            <h3>My Custom Module</h3>
            <p>Description here</p>
            <button style="width: 100%;">Click Me</button>
        </div>
    `;
}
```

## 📋 Sections

### 🎮 Games
Browse and play a collection of games powered by Selenite

### 💥 Exploits  
Enable useful tricks:
- 🔒 Anti Force Reload - Prevent page from reloading
- ✂️ Better Force Select - Select unselectable text
- ⬇️ Quick Scroll - Scroll to bottom instantly
- 👻 Auto Hide - Hide when switching tabs

### 🛠️ Tools
- 💻 JavaScript Console - Execute JS code
- 💾 Storage Viewer - View local/session storage
- 🌐 Network Info - Check connection details

### 🔀 Proxies
- Proxy switcher with multiple options
- Proxy status checker
- Random proxy selection

### ⚙️ Settings
- 🎭 Tab Cloak - Disguise the page
- 🎨 Appearance - Theme customization
- ℹ️ About - Version info

## 🎯 Use Cases

- ✅ School/work site bypass
- ✅ Privacy tool
- ✅ Web development utility
- ✅ Personal dashboard
- ✅ Framework for other projects

## 📊 Browser Support

- Chrome/Chromium ✅
- Firefox ✅
- Safari ✅
- Edge ✅
- Mobile Browsers ✅

## 📝 License

AGPL-3.0 - See LICENSE file

## 🙌 Credits

**Made with ❤️ by [aaahacker801234](https://github.com/aaahacker801234)**

Inspired by Car Axle Client but built from scratch for simplicity and performance.

## ⚠️ Disclaimer

This tool is for **educational purposes only**. Use responsibly and in accordance with your school/workplace policies. The author is not responsible for misuse.

## 🤝 Contributing

Feel free to fork and submit pull requests!

---

**Status:** Active Development  
**Version:** 1.0.0  
**Last Updated:** 2026
