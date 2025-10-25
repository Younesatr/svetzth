# Solar Energy Technician Portfolio

A professional portfolio website for a Solar Energy Technician, showcasing experience, education, skills, certifications, and multilingual capabilities.

## 🌟 Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Professional Aesthetic**: Clean, minimal design with solar-inspired color palette
- **Multiple Pages**: 
  - About/Profile
  - Professional Experience
  - Education
  - Technical & Soft Skills
  - Language Proficiency
  - Certifications
  - Contact Form
- **Interactive Elements**: Smooth animations, hover effects, and mobile navigation
- **Downloadable Content**: CV download button and certificate downloads
- **Contact Integration**: Contact form with mailto functionality

## 🎨 Design

### Color Palette
- **Solar Yellow**: `#FFB703` - Primary accent color
- **Energy Blue**: `#0057B8` - Secondary accent color
- **White**: `#FFFFFF` - Base background
- **Dark Gray**: `#1A1A1A` - Primary text color

### Typography
- **Font Family**: Inter (Google Fonts)
- Clean, professional, and highly readable

## 📁 Project Structure

\`\`\`
portfolio/
├── index.html              # Home/About page
├── experience.html         # Professional experience
├── education.html          # Educational background
├── skills.html            # Technical and soft skills
├── languages.html         # Language proficiency
├── certifications.html    # Professional certifications
├── contact.html           # Contact information and form
├── assets/
│   ├── css/
│   │   └── style.css      # Main stylesheet
│   ├── js/
│   │   └── main.js        # JavaScript functionality
│   ├── images/            # Images and photos (placeholders)
│   │   ├── profile-photo.jpg
│   │   ├── project-*.jpg
│   │   ├── diploma-*.jpg
│   │   └── cert-*.jpg
│   └── case-studies/      # PDF case studies (placeholders)
│       └── case-study-*.pdf
└── README.md              # This file
\`\`\`

## 🚀 Deployment to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository (e.g., `solar-portfolio` or `username.github.io` for a user site)
4. Choose "Public" visibility
5. Click "Create repository"

### Step 2: Upload Your Files

**Option A: Using GitHub Web Interface**
1. Click "uploading an existing file"
2. Drag and drop all your portfolio files
3. Commit the changes

**Option B: Using Git Command Line**
\`\`\`bash
# Navigate to your portfolio folder
cd path/to/your/portfolio

# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Solar portfolio website"

# Add remote repository
git remote add origin https://github.com/yourusername/your-repo-name.git

# Push to GitHub
git branch -M main
git push -u origin main
\`\`\`

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "main" branch
5. Click "Save"
6. Your site will be published at: `https://yourusername.github.io/repository-name/`

### Step 4: Add Your Content

Replace the placeholder content with your actual information:

1. **Profile Photo**: Replace `assets/images/profile-photo.jpg` with your headshot
2. **Project Images**: Add your installation photos to `assets/images/`
3. **Diplomas**: Add scanned diplomas to `assets/images/`
4. **Certificates**: Add certificate images/PDFs to `assets/images/`
5. **Case Studies**: Add PDF case studies to `assets/case-studies/`
6. **CV**: Add your CV PDF as `assets/cv.pdf`
7. **Contact Info**: Update email, phone, location, and social links in all HTML files
8. **Personal Content**: Replace all placeholder text with your actual experience, education, etc.

## 🔧 Customization

### Updating Colors

Edit the CSS variables in `assets/css/style.css`:

\`\`\`css
:root {
    --color-solar-yellow: #FFB703;
    --color-energy-blue: #0057B8;
    /* Add your custom colors */
}
\`\`\`

### Updating Content

All content is in plain HTML. Simply open the HTML files in a text editor and update:
- Company names and dates
- Job descriptions
- Skills and proficiencies
- Language levels
- Certification details

### Adding New Sections

Follow the existing HTML structure and use the CSS classes already defined for consistent styling.

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This portfolio template is free to use for personal and commercial projects.

## 🤝 Support

For issues or questions about deployment:
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Community Forum](https://github.community/)

## ✨ Tips for Success

1. **Optimize Images**: Compress images before uploading to improve load times
2. **Update Regularly**: Keep your portfolio current with new projects and certifications
3. **Test Responsiveness**: Check your site on multiple devices
4. **SEO**: Update meta descriptions in each HTML file for better search visibility
5. **Analytics**: Consider adding Google Analytics to track visitors

---

**Ready to launch your professional solar energy portfolio!** 🌞

For any customization needs, simply edit the HTML, CSS, and JavaScript files. The code is clean, well-commented, and easy to modify.
