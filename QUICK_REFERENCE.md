# 🚀 Quick Reference - Anu Consultancy Services

## 📞 Your Contact Information
- **Email**: info@anuconsultancy.com
- **Mobile**: +91 8112287006  
- **WhatsApp**: +91 8112287006

## 📸 Add Demo Screenshots (3 Steps)

1. **Optimize** your screenshot:
   - Go to [squoosh.app](https://squoosh.app)
   - Upload screenshot → Select WebP → Quality 80% → Download

2. **Save** as `images/demo1.webp`

3. **Update** `index.html` (line ~298):
   ```html
   <div class="demo-image">
       <img src="images/demo1.webp" alt="Your Demo">
   </div>
   ```

## 🔧 Quick Edits

### Change Demo URL
**File**: `index.html` (line ~305)
```html
<a href="https://YOUR-SITE.com" target="_blank" class="demo-link">
```

### Change Email
**File**: `index.html` (line ~372)
```html
<a href="mailto:YOUR-EMAIL@domain.com">YOUR-EMAIL@domain.com</a>
```

### Change Mobile Number
**File**: `index.html` (line ~381)
```html
<a href="tel:+91YOUR-NUMBER">+91 YOUR-NUMBER</a>
```

### Change WhatsApp Number
**File**: `index.html` (lines ~390, 422)
```html
https://wa.me/91YOUR-NUMBER?text=...
```

### Change Logo Font
**File**: `style.css` (line ~38)
```css
--font-logo: 'Orbitron', sans-serif; /* Change 'Orbitron' */
```

## 📁 Project Structure
```
anu-consultancy/
├── images/          ← Put screenshots here
├── index.html       ← Main file
├── style.css        ← Styles
├── script.js        ← Functionality
├── README.md        ← Overview
├── CUSTOMIZATION.md ← Design guide
├── DEPLOYMENT.md    ← Hosting guide
├── SCREENSHOTS_GUIDE.md ← Image guide
└── UPDATES.md       ← What's new
```

## 🌐 Local Server
```bash
# Start server (if not running)
cd C:\Users\dks89\.gemini\antigravity\scratch\anu-consultancy
npx -y http-server -p 8000

# View site
http://localhost:8000

# Stop server
Ctrl + C
```

## 🚀 Deploy (Netlify - Easiest)
1. Go to [netlify.com](https://netlify.com)
2. Drag `anu-consultancy` folder
3. Done! Site is live

## 📄 Documentation Quick Links
- **New Features**: `UPDATES.md`
- **Add Screenshots**: `SCREENSHOTS_GUIDE.md`
- **Customize**: `CUSTOMIZATION.md`
- **Deploy**: `DEPLOYMENT.md`
- **Overview**: `README.md`

## ✅ Pre-Deploy Checklist
- [ ] Add demo screenshots
- [ ] Update demo URLs
- [ ] Update contact email
- [ ] Test WhatsApp links
- [ ] Test on mobile
- [ ] Proofread content

## 🎨 Current Features
✅ Hero with floating elements  
✅ 6 Project cards  
✅ 3 Pricing tiers  
✅ Technology belt (infinite scroll)  
✅ **4 Live demo cards** ← NEW!  
✅ **Contact info panel** ← NEW!  
✅ **WhatsApp buttons (2)** ← NEW!  
✅ **Orbitron logo font** ← NEW!  
✅ Contact form (Web3Forms)  
✅ SEO optimized  
✅ Mobile responsive  

## 💡 Pro Tips
1. **Screenshots**: Keep under 200KB each
2. **Demo Links**: Test before deploying
3. **Mobile**: Check on phone after changes
4. **Contact**: Update email before going live
5. **WhatsApp**: Pre-filled message works great

## 🆘 Need Help?
- **Images not showing?** Check `SCREENSHOTS_GUIDE.md`
- **Want to customize?** Check `CUSTOMIZATION.md`
- **Ready to deploy?** Check `DEPLOYMENT.md`
- **General questions?** Check `README.md`

---

**Website**: http://localhost:8000  
**Status**: ✅ Ready for screenshots & deploy!
