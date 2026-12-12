<html>
<body>
<!--StartFragment--><h1><span>📚 Assignment Planner — Project Wiki</span></h1><h2><span>1. 📋 Project Overview</span></h2><p><strong><span>Project:</span></strong><span> Assignment Planner</span><br><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/Pearinabag/Assignment-Planner"><span>Pearinabag/Assignment-Planner</span></a><br><strong><span>Live Website:</span></strong><span> </span><a href="https://pearinabag.github.io/Assignment-Planner/"><span>Assignment Planner</span></a><br><strong><span>Status:</span></strong><span> 🟢 Active development</span></p><div><hr></div><h2><span>2. 📁 Project Structure</span></h2><p><span>The project contains the following files:</span></p>
File | Purpose
-- | --
index.html | Main website structure and interface
style.css | Website styling and responsive design
planner.js | Main application functionality
icon.svg | 🎨 Logo for Google Chrome and desktop computers
icon.png | 📱 Logo for iOS home-screen shortcuts
README.md | Project documentation

<div><hr></div><p><strong><span>📝 Documentation Note:</span></strong><span> This wiki should be updated whenever new features, significant code changes, deployment changes, or bug fixes are introduced.</span></p><p><strong><span>🎯 Project Goal:</span></strong><span> Maintain a clear and accurate record of the Assignment Planner's development so future changes can be made without losing track of existing functionality or previous fixes.</span></p><!--EndFragment-->
</body>
</html># 📚 Assignment Planner — Project Wiki

## 1. 📋 Project Overview

**Project:** Assignment Planner  
**Repository:** [[Pearinabag/Assignment-Planner](https://github.com/Pearinabag/Assignment-Planner)](https://github.com/Pearinabag/Assignment-Planner)  
**Live Website:** [[Assignment Planner](https://pearinabag.github.io/Assignment-Planner/)](https://pearinabag.github.io/Assignment-Planner/)  
**Status:** 🟢 Active development

---

## 2. 📁 Project Structure

The project contains the following files:

| File | Purpose |
|---|---|
| `index.html` | Main website structure and interface |
| `style.css` | Website styling and responsive design |
| `planner.js` | Main application functionality |
| `icon.svg` | 🎨 Logo for Google Chrome and desktop computers |
| `icon.png` | 📱 Logo for iOS home-screen shortcuts |
| `README.md` | Project documentation |

### 🎨 Logo System

The project uses two different logo formats for different purposes.

**🖥️ SVG — `icon.svg`**

- Used as the website's browser favicon.
- Designed for Google Chrome and computers.
- Provides a scalable image that stays sharp at different sizes.

**📱 PNG — `icon.png`**

- Used when adding the website to an iPhone's home screen.
- Referenced through the `apple-touch-icon` HTML property.
- Recommended dimensions: 180 × 180 pixels.

### 💻 HTML Logo References

The HTML should contain:

```html
<link rel="icon" href="icon.svg" type="image/svg+xml">
<link rel="icon" href="icon.png" type="image/png">
<link rel="apple-touch-icon" href="icon.png">
```

⚠️ **Important:** Both files must remain in the repository's root directory alongside `index.html`.

Do not remove either icon, as they serve different purposes.

---

## 3. 📜 Development History

### 🚀 Initial Deployment

- Uploaded the project to GitHub.
- Configured GitHub Pages.
- First deployment succeeded.

### 🔧 Deployment 2 Onwards

- Added a custom SVG logo.
- Modified the HTML.
- Added logo references.
- Introduced the PNG logo for iOS home-screen support.

### ⚠️ Logo Filename Issues

During development, we identified filename mismatches.

- The SVG filename did not initially match its HTML reference.
- The PNG file also experienced a filename/reference issue.
- The references were corrected.
- Chrome successfully displayed the logo afterward.

### 📱 iOS Home-Screen Logo

Initially, the browser logo appeared correctly, but the logo did not appear when adding the website to an iPhone's home screen.

We identified that iOS uses a separate PNG image reference.

**Solution:**
- Added/fixed the `icon.png` reference.
- Used the `apple-touch-icon` property.
- Confirmed that the home-screen logo worked.

### 🌐 GitHub Pages Deployment Problems

The website experienced a 404 error during development.

We checked the GitHub Pages configuration:

| Setting | Value |
|---|---|
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | `/ (root)` |

These settings were correct.

Earlier deployment history also showed cancelled runs and a deployment timeout.

The exact cause of the original 404 was not conclusively established.

---

## 4. 🛠️ Logo Troubleshooting

If a logo stops appearing, check the following:

| Problem | What to check |
|---|---|
| Chrome favicon missing | Check `icon.svg` |
| Desktop browser icon missing | Check `icon.svg` |
| iOS home-screen icon missing | Check `icon.png` |
| Both logos missing | Check file locations and HTML references |

💡 Remember that changing one icon does not automatically change the other.

Both files should be updated separately whenever the application logo is redesigned.

---

## 5. 🚀 Hosting and Deployment

The project uses GitHub Pages.

**Repository:** [[Assignment Planner on GitHub](https://github.com/Pearinabag/Assignment-Planner)](https://github.com/Pearinabag/Assignment-Planner)

**Live Website:** [[Assignment Planner](https://pearinabag.github.io/Assignment-Planner/)](https://pearinabag.github.io/Assignment-Planner/)

### ⚙️ Current Deployment Configuration

| Setting | Configuration |
|---|---|
| Hosting | GitHub Pages |
| Source | Deploy from a branch |
| Branch | `main` |
| Folder | `/ (root)` |

### 📤 Updating the Website

Whenever changes are made:

1. Edit the relevant HTML, CSS, or JavaScript file.
2. Save your changes.
3. Upload or commit the updated files to GitHub.
4. Push the changes to `main`.
5. Wait for GitHub Pages to publish the update.
6. Open the live website and test it.

---

## 6. 📌 Important Development Notes

- Keep all main project files together.
- Keep filenames consistent with HTML references.
- Test the website after making changes.
- Test both desktop and mobile versions.
- Make sure both logos work.
- Check GitHub Pages after every deployment.
- Avoid removing existing functionality when adding new features.
- Update this wiki whenever significant changes are made.

---

## 7. 📊 Current Project Status

| Component | Status |
|---|---|
| HTML structure | ✅ Implemented |
| CSS styling | ✅ Implemented |
| JavaScript functionality | ✅ Implemented |
| GitHub Pages configuration | ✅ Configured |
| SVG browser logo | ✅ Working |
| PNG iOS home-screen logo | ✅ Working |
| Cloud synchronization | ⏳ Not implemented |

---

**📝 Documentation Note:** This wiki should be updated whenever new features, significant code changes, deployment changes, or bug fixes are introduced.

**🎯 Project Goal:** Maintain a clear and accurate record of the Assignment Planner's development so future changes can be made without losing track of existing functionality or previous fixes.