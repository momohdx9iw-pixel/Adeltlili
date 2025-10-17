# Digital Marketing Pro - Payoneer Verification Website

## Overview
This is a professional business website designed for Payoneer verification. The website showcases digital marketing services and includes personal/business information required by Payoneer.

## File Structure
```
payoneer-verification/
├── index.html       # Main homepage with contact information
├── offers.html      # Services page with API offers
├── styles.css       # CSS styling
└── README.md        # This file
```

## Features
- ✅ Fully responsive design
- ✅ Professional modern UI
- ✅ Contact information section (required for Payoneer)
- ✅ Services/offers page with API integration
- ✅ Clean and professional appearance

## Important: Customize Your Information

### Before deploying, you MUST update the following information:

#### In `index.html`:
1. **Line 47**: Replace `"Your Full Name"` with your actual name
2. **Line 48**: Update the role if needed
3. **Line 79**: Replace `"Your First Name Your Last Name"` with your full name
4. **Line 91**: Update email to `yourname@yourdomain.com`
5. **Line 103**: Update phone number (use your actual number)
6. **Line 115**: Update business address with your actual address
7. **Line 127**: Update company name if different

#### In `offers.html`:
- The offers are automatically loaded from the API (already configured)

#### Profile Picture:
- Currently using a generated avatar
- Line 42 in `index.html`: Replace the image URL with your actual photo:
  ```html
  <img src="your-photo.jpg" alt="Profile Picture">
  ```

## How to Deploy

### Option 1: Free Hosting Platforms
1. **Netlify** (Recommended):
   - Drag and drop the entire folder to netlify.com/drop
   
2. **GitHub Pages**:
   - Create a GitHub repository
   - Push these files
   - Enable GitHub Pages in settings

3. **Vercel**:
   - Upload via vercel.com

### Option 2: Web Hosting
Upload all files to your web hosting via FTP/cPanel

## Testing Locally
1. Simply open `index.html` in your web browser
2. Navigate to offers page using the menu

## What Payoneer Will See
The website displays:
- ✓ Your full name
- ✓ Your email address  
- ✓ Your phone number
- ✓ Your business address
- ✓ Your photo/picture
- ✓ Company name
- ✓ Your services/business description

This meets Payoneer's requirement of showing "at least two" of the listed items.

## API Information
The offers are loaded from the CrakRevenue API with your credentials already configured in `offers.html`.

## Support
If you need to modify anything or have questions, feel free to ask!
