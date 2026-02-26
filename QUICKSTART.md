# ArchitectSF - Quick Start Guide

## Get Your Website Live in 5 Minutes

### Option 1: Local Testing (Fastest)

1. **Open in Browser**:
   ```bash
   open /Users/ashishjain/salesforce-consulting/index.html
   ```
   Or drag `index.html` into your browser

2. **View on Localhost**:
   ```bash
   cd /Users/ashishjain/salesforce-consulting
   python -m http.server 8000
   ```
   Then visit: `http://localhost:8000`

### Option 2: Deploy to GitHub Pages

```bash
cd /Users/ashishjain/salesforce-consulting

# Initialize git
git init
git add .
git commit -m "ArchitectSF - Premium Salesforce Consulting Website"

# Push to GitHub
git remote add origin https://github.com/YOUR-USERNAME/salesforce-consulting.git
git branch -M main
git push -u origin main
```

**Enable GitHub Pages**:
1. Go to GitHub repository Settings
2. Scroll to "Pages" section
3. Select "Deploy from a branch"
4. Choose `main` branch
5. Click Save

Live URL: `https://YOUR-USERNAME.github.io/salesforce-consulting/`

### Option 3: Deploy to Vercel (Recommended)

1. **Push code to GitHub** (see Option 2 above)

2. **Go to [vercel.com](https://vercel.com)**

3. **Import GitHub Repository**:
   - Click "New Project"
   - Select your `salesforce-consulting` repo
   - Click "Import"

4. **Deploy**:
   - Vercel automatically deploys
   - Get your live URL in seconds

5. **Custom Domain** (Optional):
   - Go to project settings
   - Add your domain
   - Configure DNS records

### Option 4: Quick Netlify Deploy

1. Go to [app.netlify.com](https://app.netlify.com)
2. Drag & drop the `salesforce-consulting` folder
3. Done! Your site is live

---

## 🎨 Quick Customizations

### 1. Change Company Name/Logo
- **File**: `index.html`
- **Line**: ~90
- **Find & Replace**:
  ```html
  <span class="sf-blue">Architect</span><span class="sf-slate">SF</span>
  ```

### 2. Update Contact Information
- **File**: `index.html`
- **Lines**: 660-670
- Update email, phone, location

### 3. Modify Your Stats
- **File**: `index.html`
- **Lines**: 160-175
- Change: Projects, Clients, Years of Experience

### 4. Update Case Studies
- **File**: `index.html`
- **Lines**: 280-500
- Replace with your actual projects and metrics

### 5. Change Colors
- **File**: `index.html`
- **Lines**: 18-19
- Edit Tailwind colors or update CSS variables

---

## 📊 File Structure

```
salesforce-consulting/
├── index.html          ← Main website (edit this!)
├── README.md           ← Full documentation
├── QUICKSTART.md       ← This file
├── .gitignore          ← Git settings
└── assets/             ← (Optional) Add images/logos here
```

---

## ✅ Pre-Launch Checklist

- [ ] Updated company name & logo
- [ ] Changed contact email & phone
- [ ] Updated case studies with your projects
- [ ] Changed team statistics (50+ projects, etc.)
- [ ] Updated color scheme (optional)
- [ ] Tested on mobile devices
- [ ] Form logic configured (backend API)
- [ ] Deployed to production

---

## 🆘 Troubleshooting

**Website looks broken?**
- Clear browser cache (Ctrl+Shift+Delete)
- Try different browser
- Check console for errors (F12)

**Styles not loading?**
- Check internet connection (Tailwind CSS is CDN-based)
- Verify Internet Explorer not used (use Chrome, Firefox, Safari)

**Form not working?**
- Backend integration needed (see line 780 in index.html)
- Update with your email service API

**Images not showing?**
- Place images in `/assets/` folder
- Update `src` path in HTML

---

## 🚀 Next Steps

1. **Customize the content** - Update all company information
2. **Add your projects** - Replace case studies
3. **Configure form** - Integrate Netlify Forms, Formspree, or your backend
4. **Deploy** - Choose Vercel, GitHub Pages, or Netlify
5. **Monitor** - Use Google Analytics or similar

---

## 🎓 Learning Resources

- Tailwind CSS: https://tailwindcss.com/docs
- HTML5: https://html.spec.whatwg.org/
- Web Dev: https://developer.mozilla.org/

---

**Questions?** Review the full README.md for detailed information.

