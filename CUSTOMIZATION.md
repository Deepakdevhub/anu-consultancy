# 🎨 Customization Guide - Make It Yours!

This guide will help you customize every aspect of your Anu Consultancy Services website.

## 🎯 Quick Customization Checklist

### 1. Company Information (10 minutes)

**index.html** - Update these sections:

```html
<!-- Line 8-12: SEO Meta Tags -->
<title>YOUR COMPANY NAME | Your Tagline</title>
<meta name="description" content="Your company description">
<meta name="keywords" content="your, keywords, here">

<!-- Line 35: Logo -->
<a href="#" class="logo">Your Company Name</a>

<!-- Line 48-51: Hero Content -->
<p class="hero-subtitle">🚀 YOUR TAGLINE</p>
<h1>Your Company Name</h1>
<p class="hero-description">
    Your unique value proposition goes here...
</p>
```

### 2. Color Scheme (5 minutes)

**style.css** - Lines 8-24:

```css
:root {
  /* Primary Colors */
  --accent-blue: #4f46e5;      /* Change main accent */
  --accent-purple: #7c3aed;    /* Change secondary accent */
  --accent-pink: #ec4899;      /* Change highlight color */
  --accent-orange: #f97316;    /* Change call-to-action color */
  --accent-cyan: #06b6d4;      /* Change link color */
  
  /* Background Colors */
  --primary-bg: #0a0a0f;       /* Main background */
  --secondary-bg: #111118;     /* Section backgrounds */
}
```

**Popular Color Schemes:**

**Professional Blue:**
```css
--accent-blue: #2563eb;
--accent-purple: #3b82f6;
--accent-pink: #60a5fa;
--accent-cyan: #0ea5e9;
```

**Creative Purple:**
```css
--accent-blue: #7c3aed;
--accent-purple: #a855f7;
--accent-pink: #d946ef;
--accent-cyan: #c084fc;
```

**Bold Neon:**
```css
--accent-blue: #3b82f6;
--accent-purple: #8b5cf6;
--accent-pink: #ec4899;
--accent-cyan: #06b6d4;
```

**Warm Sunset:**
```css
--accent-blue: #f97316;
--accent-purple: #fb923c;
--accent-pink: #ec4899;
--accent-cyan: #fbbf24;
```

### 3. Projects Section

**index.html** - Lines 66-154:

```html
<div class="project-card">
    <div class="project-icon">YOUR_EMOJI</div>
    <h3 class="project-title">Your Project Name</h3>
    <p class="project-description">
        Detailed description of what you built...
    </p>
    <div class="project-tech">
        <span class="tech-tag">Technology 1</span>
        <span class="tech-tag">Technology 2</span>
        <span class="tech-tag">Technology 3</span>
    </div>
</div>
```

**Add Your Real Projects:**
1. Replace placeholder projects with actual work
2. Use relevant emojis or add real project images
3. List technologies used
4. Keep descriptions concise (2-3 sentences)

**Adding Project Images:**
```html
<div class="project-card">
    <img src="projects/project1.jpg" alt="Project Name" style="width: 100%; border-radius: 15px; margin-bottom: 1rem;">
    <h3 class="project-title">Your Project</h3>
    <!-- rest of content -->
</div>
```

### 4. Pricing Plans

**index.html** - Lines 159-231:

```html
<div class="pricing-card">
    <h3 class="pricing-name">YOUR PACKAGE NAME</h3>
    <div class="pricing-price">$XXX</div>
    <p class="pricing-period">One-time payment</p>
    <ul class="pricing-features">
        <li>Feature 1</li>
        <li>Feature 2</li>
        <li>Feature 3</li>
        <li>Delivery: X weeks</li>
    </ul>
    <a href="#contact" class="btn btn-primary">Get Started</a>
</div>
```

**Pricing Strategy Tips:**
- Keep 3 pricing tiers (good, better, best)
- Make the middle tier "featured" (most popular)
- Include clear deliverables
- Specify delivery timeline
- Add revision limits

### 5. Technology Stack

**index.html** - Lines 241-290:

Replace emojis with actual framework logos:

```html
<div class="framework-logo">
    <img src="logos/react.svg" alt="React" style="width: 60px;">
</div>
```

**Where to get logos:**
- [Simple Icons](https://simpleicons.org/) - Free SVG logos
- [DevIcon](https://devicon.dev/) - Developer icons
- [Logo.dev](https://logo.dev/) - Company logos

**Quick emoji replacements:**
- React: ⚛️
- Vue: 🅥
- Angular: 🅰️
- Node.js: 🟢
- Python: 🐍
- JavaScript: 💛
- TypeScript: 💙
- MongoDB: 🍃

### 6. Contact Form

**script.js** - Line 89:

```javascript
const WEB3FORMS_ACCESS_KEY = 'YOUR_ACTUAL_KEY';
```

Get your key from [web3forms.com](https://web3forms.com)

**Add more fields:**
```html
<!-- Add to index.html contact form -->
<div class="form-group">
    <label for="phone">Phone Number</label>
    <input type="tel" id="phone" name="phone" placeholder="+1 234 567 8900">
</div>

<div class="form-group">
    <label for="budget">Budget</label>
    <select id="budget" name="budget">
        <option value="">Select Budget</option>
        <option value="500-1500">$500 - $1,500</option>
        <option value="1500-5000">$1,500 - $5,000</option>
        <option value="5000+">$5,000+</option>
    </select>
</div>
```

## 🎨 Advanced Customization

### Typography

**Change fonts:**
```css
/* style.css - Line 2 */
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Montserrat:wght@600;700&display=swap');

:root {
  --font-primary: 'Poppins', sans-serif;
  --font-display: 'Montserrat', sans-serif;
}
```

**Popular font combinations:**
1. **Modern**: Inter + Space Grotesk (current)
2. **Professional**: Roboto + Playfair Display
3. **Creative**: Poppins + Montserrat
4. **Elegant**: Lato + Merriweather
5. **Bold**: Work Sans + Bebas Neue

### Animation Speed

**style.css** - Line 32:

```css
:root {
  --transition-smooth: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  /* Faster: 0.2s | Slower: 0.6s */
}
```

### Background Pattern

Add a subtle pattern:
```css
/* style.css - After line 76 */
body::after {
  content: '';
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    repeating-linear-gradient(
      45deg,
      transparent,
      transparent 10px,
      rgba(255,255,255,.02) 10px,
      rgba(255,255,255,.02) 20px
    );
  z-index: -1;
  pointer-events: none;
}
```

### Add Testimonials Section

```html
<!-- Add to index.html after projects section -->
<section id="testimonials" class="scroll-reveal">
    <div class="section-header">
        <h2 class="section-title">What Clients Say</h2>
        <p>Don't just take our word for it</p>
    </div>
    
    <div class="testimonials-grid">
        <div class="testimonial-card">
            <p class="testimonial-text">
                "Exceptional work! They delivered beyond our expectations."
            </p>
            <div class="testimonial-author">
                <strong>John Doe</strong>
                <span>CEO, Tech Company</span>
            </div>
        </div>
        <!-- Add more testimonials -->
    </div>
</section>
```

```css
/* Add to style.css */
.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--spacing-md);
}

.testimonial-card {
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 20px;
  padding: var(--spacing-md);
  backdrop-filter: blur(10px);
}

.testimonial-text {
  font-style: italic;
  margin-bottom: var(--spacing-sm);
  color: var(--text-secondary);
}

.testimonial-author {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.testimonial-author strong {
  color: var(--text-primary);
}

.testimonial-author span {
  color: var(--text-muted);
  font-size: 0.875rem;
}
```

### Add FAQ Section

```html
<section id="faq" class="scroll-reveal">
    <div class="section-header">
        <h2 class="section-title">Frequently Asked Questions</h2>
    </div>
    
    <div class="faq-container">
        <div class="faq-item">
            <h3 class="faq-question">How long does a project take?</h3>
            <p class="faq-answer">
                Timeline varies by project scope. Landing pages: 1 week, 
                Full websites: 2-4 weeks, Web apps: 4-8 weeks.
            </p>
        </div>
        <!-- Add more FAQs -->
    </div>
</section>
```

### Custom Cursor

```css
/* style.css */
body {
  cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20"><circle cx="10" cy="10" r="8" fill="%234f46e5"/></svg>'), auto;
}

a, button {
  cursor: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24"><circle cx="12" cy="12" r="10" fill="%23ec4899"/></svg>'), pointer;
}
```

### Dark/Light Mode Toggle

```html
<!-- Add to nav -->
<button id="theme-toggle" class="btn btn-secondary">🌙</button>
```

```javascript
// Add to script.js
const themeToggle = document.getElementById('theme-toggle');
let isDark = true;

themeToggle.addEventListener('click', () => {
    isDark = !isDark;
    
    if (!isDark) {
        // Light mode
        document.documentElement.style.setProperty('--primary-bg', '#ffffff');
        document.documentElement.style.setProperty('--text-primary', '#000000');
        themeToggle.textContent = '☀️';
    } else {
        // Dark mode
        document.documentElement.style.setProperty('--primary-bg', '#0a0a0f');
        document.documentElement.style.setProperty('--text-primary', '#ffffff');
        themeToggle.textContent = '🌙';
    }
});
```

## 📱 Mobile Optimization

### Adjust mobile spacing:
```css
@media (max-width: 768px) {
  :root {
    --spacing-lg: 3rem;
    --spacing-xl: 4rem;
  }
  
  h1 {
    font-size: 2.5rem;
  }
}
```

## 🎯 Content Writing Tips

### Hero Section
- Keep headline under 8 words
- Use action verbs
- Focus on benefits, not features
- Make it memorable

### Project Descriptions
- Start with the problem you solved
- Mention key technologies
- Include results/impact
- Keep it under 50 words

### Pricing Features
- Be specific (not "Fast delivery" but "7-day delivery")
- Include tangible items
- Mention what's NOT included
- Add social proof if possible

## 🔧 Troubleshooting Customizations

### Colors not changing?
- Clear browser cache (Ctrl + Shift + R)
- Check CSS specificity
- Verify variable names

### Layout broken after changes?
- Validate HTML: [validator.w3.org](https://validator.w3.org)
- Check browser console for errors
- Undo last change and retry

### Fonts not loading?
- Check Google Fonts URL
- Verify font names match exactly
- Allow time for font to load

## ✅ Before Going Live

- [ ] Replace all placeholder text
- [ ] Update meta tags and SEO
- [ ] Add Web3Forms access key
- [ ] Test contact form
- [ ] Update pricing
- [ ] Add real project examples
- [ ] Replace emojis with logos
- [ ] Test on mobile
- [ ] Check all links
- [ ] Proofread all content

## 🎨 Inspiration Resources

- [Awwwards](https://www.awwwards.com) - Award-winning designs
- [Dribbble](https://dribbble.com) - Design inspiration
- [Behance](https://www.behance.net) - Creative portfolios
- [SiteInspire](https://www.siteinspire.com) - Web design gallery

---

**Pro Tip**: Make small changes and test frequently. Save backups before major customizations!

Need help? Open an issue or check the main README.md for support resources.
