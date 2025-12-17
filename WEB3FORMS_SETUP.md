# 📧 Web3Forms Setup Guide

## Quick Setup (5 Minutes)

### Step 1: Get Your Access Key

1. **Visit Web3Forms**: Go to [https://web3forms.com](https://web3forms.com)

2. **Sign Up**: 
   - Click "Get Started Free"
   - Enter your email address
   - Verify your email

3. **Create Access Key**:
   - After login, click "Create New Form"
   - Choose a name (e.g., "Anu Consultancy Contact Form")
   - Copy your Access Key (looks like: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)

### Step 2: Add Key to Your Website

1. **Open script.js**
2. **Find line 89** (or search for `YOUR_WEB3FORMS_ACCESS_KEY_HERE`)
3. **Replace** with your actual key:

```javascript
// Before:
const WEB3FORMS_ACCESS_KEY = 'YOUR_WEB3FORMS_ACCESS_KEY_HERE';

// After:
const WEB3FORMS_ACCESS_KEY = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx';
```

### Step 3: Configure Email Settings (Optional)

In your Web3Forms dashboard, you can:
- Set custom email subject lines
- Add CC/BCC recipients
- Enable auto-reply messages
- Customize success/error messages
- Add spam protection (reCAPTCHA)
- Set up webhooks

### Step 4: Test Your Form

1. Open your website in a browser
2. Scroll to the Contact section
3. Fill out the form
4. Click "Send Message"
5. Check your email for the submission

## Advanced Features

### Add reCAPTCHA Protection

1. **In Web3Forms Dashboard**:
   - Go to your form settings
   - Enable reCAPTCHA
   - Get your site key

2. **In index.html** (add before closing `</head>`):
```html
<script src="https://www.google.com/recaptcha/api.js" async defer></script>
```

3. **In contact form** (add before submit button):
```html
<div class="g-recaptcha" data-sitekey="YOUR_RECAPTCHA_SITE_KEY"></div>
```

### Custom Thank You Page

After form submission, redirect to a custom page:

```javascript
if (data.success) {
    window.location.href = '/thank-you.html';
}
```

### Add More Fields

You can add any custom fields to the form:

```html
<div class="form-group">
    <label for="phone">Phone Number</label>
    <input type="tel" id="phone" name="phone" placeholder="+1 234 567 8900">
</div>

<div class="form-group">
    <label for="budget">Budget Range</label>
    <select id="budget" name="budget">
        <option value="">Select Budget</option>
        <option value="500-1000">$500 - $1,000</option>
        <option value="1000-5000">$1,000 - $5,000</option>
        <option value="5000+">$5,000+</option>
    </select>
</div>
```

### File Uploads

Web3Forms supports file attachments:

```html
<div class="form-group">
    <label for="attachment">Attach File</label>
    <input type="file" id="attachment" name="attachment" accept=".pdf,.doc,.docx">
</div>
```

Update script.js:
```javascript
const formData = new FormData(contactForm);
// Files are automatically included in FormData
```

## Troubleshooting

### Form Not Sending
- **Check Access Key**: Ensure it's correctly pasted in script.js
- **Check Console**: Open browser DevTools (F12) and look for errors
- **Verify Email**: Make sure you verified your email in Web3Forms

### Not Receiving Emails
- **Check Spam Folder**: Submissions might be in spam
- **Verify Recipient**: Confirm email in Web3Forms dashboard
- **Check Quota**: Free plan has 250 submissions/month

### CORS Errors
- Web3Forms API accepts requests from any domain
- If you see CORS errors, check if you're blocking third-party requests

## Free vs Paid Plans

### Free Plan
- ✅ 250 submissions per month
- ✅ Email notifications
- ✅ Basic spam protection
- ✅ File uploads (5MB limit)
- ✅ Custom redirects

### Pro Plan ($10/month)
- ✅ 10,000 submissions per month
- ✅ All free features
- ✅ Priority support
- ✅ Advanced spam protection
- ✅ Webhook integrations
- ✅ Custom branding removal
- ✅ Export submissions

## Alternative: Direct Email (No Service Needed)

If you prefer not to use Web3Forms, you can use `mailto:` as a basic alternative:

```html
<form action="mailto:your@email.com" method="post" enctype="text/plain">
    <!-- form fields -->
</form>
```

**Note**: This opens the user's email client and is less reliable.

## Integration Examples

### Google Sheets Integration

1. In Web3Forms, enable Webhooks
2. Use a service like Zapier or Make (Integromat)
3. Connect Web3Forms webhook to Google Sheets

### Slack Notifications

```javascript
// Add to script.js after successful submission
if (data.success) {
    // Send to Slack webhook
    await fetch('YOUR_SLACK_WEBHOOK_URL', {
        method: 'POST',
        body: JSON.stringify({ text: 'New contact form submission!' })
    });
}
```

### Database Storage

Use webhooks to send form data to your own API:

1. Set up webhook URL in Web3Forms dashboard
2. Create an API endpoint to receive data
3. Store in your database (MongoDB, PostgreSQL, etc.)

## Security Best Practices

1. **Never expose API keys in frontend** - Web3Forms Access Key is safe to expose
2. **Enable reCAPTCHA** - Prevent spam submissions
3. **Use HTTPS** - Always serve your site over HTTPS in production
4. **Validate inputs** - Add client-side validation
5. **Rate limiting** - Web3Forms has built-in rate limiting

## Support Resources

- **Documentation**: https://docs.web3forms.com
- **Support Email**: support@web3forms.com
- **Status Page**: https://status.web3forms.com

## Quick Reference

```javascript
// Minimal working example
fetch('https://api.web3forms.com/submit', {
    method: 'POST',
    body: JSON.stringify({
        access_key: 'YOUR_ACCESS_KEY',
        name: 'John Doe',
        email: 'john@example.com',
        message: 'Hello!'
    }),
    headers: {
        'Content-Type': 'application/json'
    }
});
```

---

**Need Help?** Check the [Web3Forms Documentation](https://docs.web3forms.com) or open an issue in the repository.
