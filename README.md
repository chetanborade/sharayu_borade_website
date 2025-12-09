# Sharayu Borade - Personal Academic Website

A professional academic website for Sharayu Borade, showcasing her research in Data Science and Computer Vision.

## 🌟 Features

- **Modern Design**: Clean, professional layout optimized for academic portfolios
- **Responsive**: Fully responsive design that works on all devices
- **Fast Loading**: Lightweight and optimized for performance
- **SEO Optimized**: Proper meta tags and structure for search engines
- **Academic Focus**: Sections tailored for research and academic achievements

## 🚀 Deployment Instructions

### Option 1: GitHub Pages (Recommended)

1. **Create a GitHub Repository**
   ```bash
   # Create a new repository named 'sharayuborade.github.io' on GitHub
   # This will automatically enable GitHub Pages at sharayuborade.github.io
   ```

2. **Upload Files**
   - Upload all files from this directory to your GitHub repository
   - Ensure the `.github/workflows/deploy.yml` file is included for automatic deployment

3. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: main / (root)
   - Save the settings

4. **Access Your Website**
   - Your site will be available at `https://sharayuborade.github.io`
   - It may take a few minutes for the first deployment

### Option 2: Custom Domain with GitHub Pages

1. **Purchase Domain**
   - Register `sharayuborade.com` from any domain registrar

2. **Configure DNS**
   - Add these DNS records at your domain registrar:
   ```
   Type: A
   Name: @
   Value: 185.199.108.153
   
   Type: A  
   Name: @
   Value: 185.199.109.153
   
   Type: A
   Name: @  
   Value: 185.199.110.153
   
   Type: A
   Name: @
   Value: 185.199.111.153
   
   Type: CNAME
   Name: www
   Value: sharayuborade.github.io
   ```

3. **Configure GitHub Pages**
   - In repository settings → Pages
   - Add custom domain: `sharayuborade.com`
   - Enable "Enforce HTTPS"

4. **Create CNAME file**
   - Add a file named `CNAME` (no extension) to your repository root
   - Content: `sharayuborade.com`

## 📁 File Structure

```
sharayu_borade_website/
├── index.html              # Main homepage
├── styles.css              # CSS styling
├── script.js               # JavaScript functionality
├── CNAME                   # Custom domain configuration
├── README.md              # This file
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Actions deployment
```

## ✏️ Customization Guide

### Personal Information
Update the following in `index.html`:

1. **Contact Information** (lines 47-52):
   - Update email address
   - Update social media links
   - Update LinkedIn, GitHub, Google Scholar profiles

2. **Publications Section** (lines 180-200):
   - Add actual publication details
   - Update paper titles, abstracts, and links
   - Add co-author names

3. **Research Description** (lines 120-140):
   - Update with actual research details
   - Add specific project descriptions
   - Update technology stacks

### Adding New Sections

To add new sections (e.g., Awards, Teaching):

1. Add navigation link in the navbar
2. Create new section in HTML
3. Add corresponding CSS styling
4. Update JavaScript for smooth scrolling

### Images

To add a profile picture:

1. Add your image file to the repository (e.g., `profile.jpg`)
2. Replace the placeholder in `index.html` line 65:
   ```html
   <img src="profile.jpg" alt="Sharayu Borade" class="profile-image">
   ```
3. Add CSS styling for `.profile-image`

## 🎨 Color Customization

Update the CSS variables in `styles.css` (lines 1-10) to change the color scheme:

```css
:root {
    --primary-color: #2563eb;    /* Main blue color */
    --secondary-color: #1e40af;  /* Darker blue */
    --accent-color: #f59e0b;     /* Orange accent */
}
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 🔧 Local Development

To test locally:

1. Open `index.html` in a web browser, or
2. Use a local server:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Node.js (with http-server)
   npx http-server
   ```

## 📞 Support

For any issues with deployment or customization:

1. Check GitHub Pages documentation
2. Verify DNS settings (for custom domains)
3. Ensure all files are properly uploaded
4. Check browser console for JavaScript errors

## 📄 License

This website template is open source and available under the MIT License.