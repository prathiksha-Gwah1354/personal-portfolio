# Personal Profile & Portfolio Website

A modern, fast, responsive personal portfolio website built with semantic HTML5, CSS3 (Custom Properties & Glassmorphism), and Vanilla JavaScript.

---

## 🚀 Features

- **🌓 Dark & Light Theme**: Seamless toggle with local storage persistence and OS color-scheme detection.
- **✨ Dynamic Typing Effect**: Engaging typewriter animation for multiple titles and roles.
- **📱 Fully Responsive**: Optimized for desktops, tablets, and smartphones with mobile drawer navigation.
- **⚡ Zero External Dependencies**: Runs entirely offline in any modern browser without npm packages or complex build steps.
- **🎨 Glassmorphism & Micro-animations**: Modern frosted-glass aesthetic with scroll-reveal transitions.
- **📋 Copy-to-Clipboard & Interactive Forms**: One-click email copying and interactive contact form with toast notifications.

---

## 📂 Project Structure

```
personal-portfolio/
├── index.html       # Semantic HTML layout and sections
├── style.css        # CSS variables, themes, animations, and responsive layout
├── script.js        # Dynamic features (theme switcher, typing, scroll spy, toast)
└── README.md        # Documentation and customization guide
```

---

## 🛠️ How to View & Run Locally

### Option 1: Direct File Opening
Double-click `index.html` or drag it into any web browser (Chrome, Edge, Firefox, Safari).

### Option 2: Local Python Web Server
Open PowerShell / Command Prompt in this folder and run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

---

## ✏️ How to Customize Your Details

1. **Your Name & Tagline**:
   - Open `index.html` and search for `Prathiksha A` to replace with your name.
   - In `script.js`, update the `roles` array to customize the animated typing subtitles.

2. **Your Profile Photo**:
   - Place your profile photo (e.g. `profile.jpg`) in this directory.
   - In `index.html`, locate the `.avatar-placeholder` inside `.avatar-wrapper` and replace it with:
     ```html
     <img src="profile.jpg" alt="Your Name" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
     ```

3. **Skills & Projects**:
   - Edit the skills in `<section id="skills">` to match your exact technical stack.
   - Update project titles, descriptions, and links in `<section id="projects">`.

4. **Contact Info & Social Links**:
   - Update your email address in `<section id="contact">` and `<div class="hero-socials">`.
   - Update the GitHub, LinkedIn, and Twitter profile URLs with your real usernames.

---

## 🌐 Free Hosting & Deployment

You can publish this portfolio live to the web for free using:
- **GitHub Pages**: Create a repository named `<your-username>.github.io` and push these files.
- **Vercel / Netlify**: Drag and drop this folder directly into [netlify.com/drop](https://app.netlify.com/drop) or connect your GitHub repository to Vercel.
