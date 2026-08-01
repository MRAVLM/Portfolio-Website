# Portfolio Website

A personal portfolio website showcasing skills, projects, certifications, and professional presence.

---

## Features

- **Fully Responsive** – Works on desktop, tablet, and mobile
- **Semantic HTML5** – Clean, accessible markup
- **CSS Flexbox & Grid** – Modern layout techniques
- **Smooth Scrolling** – Navigation with smooth transitions
- **Active Section Highlighting** – Shows current section in navbar
- **Contact Form** – With validation and submission handling
- **Animated Elements** – Scroll-triggered animations
- **Professional Design** – Clean, modern color scheme

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/MRAVLM/portfolio-website.git
cd portfolio-website

# Open in browser
open index.html

# Or use Live Server in VS Code
```

---

## Preview

### Desktop View
```
+--------------------------------------------------+
|  [AM]  [About] [Skills] [Projects] [Contact]     |
+--------------------------------------------------+
|                                                    |
|  👋 Hi, I'm Amirali Marjani                        |
|  Python Developer | Problem Solver                 |
|                                                    |
|  [GitHub] [LinkedIn] [Email]                      |
|                                                    |
+--------------------------------------------------+
|  About Me                                          |
|  Developer with 3+ years experience...            |
+--------------------------------------------------+
|  Skills                                            |
|  [Python] [JavaScript] [HTML/CSS] [Git] [SQL]    |
+--------------------------------------------------+
|  Projects                                          |
|  [Smart File Organizer] [Password Analyzer]       |
|  [Portfolio Website]                              |
+--------------------------------------------------+
|  Certifications                                    |
|  [Python Developer] [Web Dev] [Git/GitHub]       |
+--------------------------------------------------+
|  Contact                                           |
|  [Name] [Email] [Message]                         |
|  [Send Message]                                   |
|                                                    |
|  © 2024 Amirali Marjani                            |
+--------------------------------------------------+
```

### Mobile View
```
+----------+
| [☰] AM   |
+----------+
| 👋 Hi    |
| Amirali  |
| Marjani  |
| [GitHub] |
| [LinkedIn]|
+----------+
| About    |
| ...      |
+----------+
| Skills   |
| [Python] |
| [JS]     |
| [HTML]   |
| [Git]    |
+----------+
| Projects |
| [Project]|
| [Project]|
+----------+
| Contact  |
| [Email]  |
| [Send]   |
+----------+
```

---

## Sections

### 1. Navigation
- Fixed navbar with smooth scrolling
- Mobile hamburger menu
- Active section highlighting

### 2. Hero Section
- Professional introduction
- Role/title display
- Social media links (GitHub, LinkedIn, Email)

### 3. About Me
- Professional summary
- Experience highlights
- Personal mission statement

### 4. Skills
- Technical skills display
- Interactive hover effects
- Clean grid layout

### 5. Projects
- Project cards with:
  - Project title
  - Description
  - Technology tags
  - GitHub links

### 6. Certifications
- Certificate cards
- Issuing organization
- Year earned

### 7. Contact
- Contact form
- Direct email option
- Professional footer

---

## Customization Guide

### Update Personal Information

1. **Name & Title**: Edit hero section
2. **About Text**: Modify paragraph content
3. **Skills**: Add/remove skill items
4. **Projects**: Update project cards
5. **Certifications**: Add your certificates
6. **Social Links**: Update URLs

### Change Colors

```css
/* Edit in css/style.css */
nav {
    background: #2c3e50;  /* Dark blue */
}

#hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.skill-item:hover {
    background: #3498db;  /* Blue */
}
```

### Add New Projects

```html
<div class="project-card">
    <h3>Your Project Name</h3>
    <p>Brief description of your project</p>
    <span class="tech-tag">Technology</span>
    <div class="project-links">
        <a href="https://github.com/yourusername/project" target="_blank">GitHub</a>
    </div>
</div>
```

---

## Technologies Used

- **HTML5** – Semantic markup
- **CSS3** – Flexbox, Grid, Animations
- **JavaScript** – Navigation, animations, form handling
- **Google Fonts** – Professional typography (optional)

---

## Deployment Options

### Option 1: GitHub Pages

```bash
# Push to GitHub
git push origin main

# Enable Pages in Settings
Settings > Pages > Select branch > Save
```

### Option 2: Netlify

1. Sign up at netlify.com
2. Drag and drop your project folder
3. Or connect GitHub repository
4. Auto-deploy on push

### Option 3: Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel
```

---

## Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | Latest | ✅ |
| Firefox | Latest | ✅ |
| Safari | Latest | ✅ |
| Edge | Latest | ✅ |
| Opera | Latest | ✅ |
| Mobile Browsers | All | ✅ |

---

## Project Structure

```
portfolio-website/
├── index.html              # Main page
├── css/
│   ├── style.css          # Main styles
│   └── responsive.css     # Media queries
├── js/
│   └── main.js            # JavaScript functionality
├── assets/                 # Images and icons
└── README.md              # This file
```

---

## Accessibility

- ✅ Semantic HTML elements
- ✅ Proper heading hierarchy
- ✅ Alt text for images
- ✅ Keyboard navigation
- ✅ Focus indicators
- ✅ Sufficient color contrast
- ✅ ARIA labels where needed

---

## Performance Optimizations

- ✅ Optimized CSS
- ✅ Minified JavaScript
- ✅ No external dependencies
- ✅ Lightweight and fast loading
- ✅ Mobile-first approach

---

## Future Enhancements

- [ ] Dark/Light mode toggle
- [ ] Blog section
- [ ] Project filtering
- [ ] Downloadable resume
- [ ] Newsletter signup
- [ ] Analytics integration
- [ ] Multi-language support

---

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing`)
3. Commit changes (`git commit -m 'Add something amazing'`)
4. Push to branch (`git push origin feature/amazing`)
5. Open a Pull Request

---

## License

MIT License – Use it freely for personal or commercial projects.

---

## Connect with Me

- 🔗 **LinkedIn:** [linkedin.com/in/Amirali-Marjani](https://linkedin.com/in/Amirali-Marjani)
- 🐙 **GitHub:** [github.com/MRAVLM](https://github.com/MRAVLM)
- 📧 **Email:** Amiralimarjany@gmail.com

---

**⭐ Star this repo if you found it helpful!**

---

*Built with ❤️ by Amirali Marjani*