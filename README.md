# 🎨 Professional Portfolio Website

A modern, responsive, and customizable portfolio website built with HTML, CSS, and JavaScript. Perfect for showcasing your skills, experience, and projects.

## ✨ Features

- **Responsive Design** - Works perfectly on all devices (mobile, tablet, desktop)
- **Modern UI/UX** - Clean and professional design with smooth animations
- **Easy to Customize** - Simple HTML structure for easy content updates
- **SEO Friendly** - Optimized meta tags and semantic HTML
- **Fast Loading** - Minimal dependencies, optimized performance
- **Interactive Elements** - Smooth scrolling, hover effects, and animations
- **Contact Form** - Built-in contact form with validation
- **Social Links** - Easy integration with your social media profiles

## 🚀 Quick Start

### 1. Customize Your Content

Open `index.html` and replace the placeholder content with your personal information:

#### Hero Section
- Update your name and professional title
- Add your introduction and description
- Update social media links (LinkedIn, GitHub, Email, Twitter)

#### About Section
- Write your professional summary
- Add details about your background and expertise
- Ensure you have a `resume.pdf` file in the root directory for the download button

#### Skills Section
- List your programming languages
- Add web technologies you know
- Include tools and frameworks you use
- Mention relevant soft skills

#### Experience Section
- Add your work experiences
- Include job titles, company names, and dates
- Describe responsibilities and achievements
- Duplicate the `timeline-item` div for multiple experiences

#### Education Section
- Add your degrees and certifications
- Include university/college names and dates
- Mention relevant achievements

#### Projects Section
- Showcase your best projects
- Add project descriptions and technologies used
- Replace placeholder images with actual project screenshots
- Update project links (live demo and GitHub repository)
- Use your own images by placing them in an `images` folder

#### Contact Section
- Update your email address
- Add your phone number
- Update your location
- The contact form uses mailto: by default (consider integrating a backend service)

### 2. Customize Colors and Styling

Open `styles.css` and modify the CSS variables in the `:root` selector:

```css
:root {
    --primary-color: #2563eb;      /* Main brand color */
    --secondary-color: #1e40af;    /* Secondary brand color */
    --accent-color: #3b82f6;       /* Accent color */
    /* Modify other colors as needed */
}
```

### 3. Add Your Resume PDF

Place your resume PDF file in the root directory and name it `resume.pdf`, or update the link in `index.html`:

```html
<a href="your-resume-name.pdf" class="btn btn-primary download-btn" download>
```

### 4. Add Project Images

1. Create an `images` folder in the root directory
2. Add your project screenshots
3. Update the image paths in `index.html`:

```html
<img src="images/project1.jpg" alt="Project 1">
```

## 📦 Deploying to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository on GitHub**
   - Go to https://github.com/new
   - Name it `your-username.github.io` (replace `your-username` with your GitHub username)
   - Make it public
   - Don't initialize with README

2. **Upload your files**
   - Click "uploading an existing file"
   - Drag and drop all your portfolio files (index.html, styles.css, script.js, images folder, etc.)
   - Commit the changes

3. **Enable GitHub Pages**
   - Go to Settings → Pages
   - Under "Source", select "Deploy from a branch"
   - Select "main" branch and "/ (root)" folder
   - Click Save

4. **Access your portfolio**
   - Your portfolio will be live at `https://your-username.github.io`
   - It may take a few minutes for the first deployment

### Method 2: Using Git Command Line

1. **Initialize Git in your project folder**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Portfolio website"
   ```

2. **Create a new repository on GitHub**
   - Go to https://github.com/new
   - Name it `your-username.github.io`
   - Make it public
   - Don't initialize with README

3. **Push your code**
   ```bash
   git remote add origin https://github.com/your-username/your-username.github.io.git
   git branch -M main
   git push -u origin main
   ```

4. **Enable GitHub Pages**
   - Go to Settings → Pages
   - Select "main" branch and "/ (root)" folder
   - Click Save

5. **Access your portfolio**
   - Visit `https://your-username.github.io`

### Method 3: Using a Custom Domain

1. Follow either Method 1 or Method 2 above
2. In your repository, go to Settings → Pages
3. Under "Custom domain", enter your domain name
4. Add a CNAME record in your domain's DNS settings pointing to `your-username.github.io`

## 🛠️ Customization Tips

### Change Fonts
Add a Google Fonts link in the `<head>` of `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
```

Then update the font in `styles.css`:
```css
body {
    font-family: 'Poppins', sans-serif;
}
```

### Add More Sections
Duplicate any section in `index.html` and modify the content. Don't forget to:
1. Give it a unique `id`
2. Add a link in the navigation menu
3. Style it in `styles.css` if needed

### Integrate Contact Form with Backend
Replace the form handling in `script.js` with a service like:
- [Formspree](https://formspree.io/)
- [EmailJS](https://www.emailjs.com/)
- [Netlify Forms](https://www.netlify.com/products/forms/)

Example with Formspree:
```html
<form action="https://formspree.io/f/your-form-id" method="POST">
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📄 File Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
├── resume.pdf          # Your resume (add this)
├── images/             # Project images (create this folder)
│   ├── project1.jpg
│   ├── project2.jpg
│   └── ...
└── README.md          # This file
```

## 🎯 To-Do After Setup

- [ ] Replace all placeholder content with your information
- [ ] Add your resume PDF
- [ ] Upload project images
- [ ] Update social media links
- [ ] Customize colors to match your brand
- [ ] Test on different devices
- [ ] Add your actual email in contact form
- [ ] Set up a custom domain (optional)
- [ ] Add Google Analytics (optional)
- [ ] Create a favicon (optional)

## 🤝 Need Help?

If you encounter any issues:
1. Check that all files are in the correct location
2. Verify your GitHub Pages settings
3. Clear your browser cache
4. Wait a few minutes for GitHub to deploy changes

## 📝 License

This portfolio template is free to use for personal and commercial projects. Attribution is appreciated but not required.

## 🌟 Tips for a Great Portfolio

1. **Keep it simple** - Don't overcrowd with information
2. **Show your best work** - Quality over quantity
3. **Update regularly** - Keep your skills and projects current
4. **Proofread** - Check for spelling and grammar errors
5. **Get feedback** - Ask others to review your portfolio
6. **Be authentic** - Let your personality shine through
7. **Optimize images** - Compress images for faster loading
8. **Test thoroughly** - Check on different devices and browsers

## 🎨 Customization Ideas

- Add a blog section
- Include testimonials
- Add a certifications section
- Include a timeline of achievements
- Add dark mode toggle
- Include animated statistics/counters
- Add a photo gallery
- Include video demonstrations of projects

---

**Made with ❤️ by Guguloth Lavanya**

*Good luck with your portfolio!*
