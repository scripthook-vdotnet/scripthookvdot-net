╔════════════════════════════════════════════════════════════════════════════╗
║                   SCRIPT HOOK V .NET WEBSITE                                ║
║                 Professional Multi-Page Website                             ║
║                      Created with HTML, CSS & JavaScript                    ║
╚════════════════════════════════════════════════════════════════════════════╝

═══════════════════════════════════════════════════════════════════════════════
                            📁 FILE STRUCTURE
═══════════════════════════════════════════════════════════════════════════════

scripthookvdotnet.info4/
│
├── index.html          → Home page with hero section & features
├── about.html          → About page with mission & vision
├── contact.html        → Contact page with Google Form button
├── download.html       → Download page with installation guide
├── style.css           → All styling (colors, layout, responsive)
├── script.js           → JavaScript for navigation & interactions
└── README.txt          → This file (setup & customization guide)

═══════════════════════════════════════════════════════════════════════════════
                        🚀 HOW TO RUN THE WEBSITE LOCALLY
═══════════════════════════════════════════════════════════════════════════════

METHOD 1: Direct Opening (Simple)
----------------------------------
1. Navigate to the project folder
2. Double-click on "index.html"
3. The website will open in your default web browser
4. Navigate between pages using the menu

METHOD 2: Using VS Code Live Server (Recommended)
--------------------------------------------------
1. Install Visual Studio Code (free code editor)
2. Install the "Live Server" extension by Ritwick Dey
3. Open the project folder in VS Code
4. Right-click on "index.html"
5. Select "Open with Live Server"
6. The website will open with auto-reload on changes

METHOD 3: Using Python HTTP Server
-----------------------------------
1. Open terminal/command prompt in project folder
2. Run: python -m http.server 8000
   (or: python3 -m http.server 8000 on Mac/Linux)
3. Open browser and go to: http://localhost:8000
4. The website will be served locally

METHOD 4: Using Node.js http-server
------------------------------------
1. Install Node.js from nodejs.org
2. Install http-server globally: npm install -g http-server
3. Navigate to project folder in terminal
4. Run: http-server
5. Open the URL shown in terminal (usually http://localhost:8080)

═══════════════════════════════════════════════════════════════════════════════
                        🎨 HOW TO CUSTOMIZE THE WEBSITE
═══════════════════════════════════════════════════════════════════════════════

CHANGING COLORS
---------------
Open "style.css" and modify the :root variables at the top:

:root {
    --primary-color: #BBFE6C;      → Change accent/highlight color
    --secondary-color: #FFFFFF;    → Change background/text color
    --accent-color: #1E1E1E;       → Change header/footer color
    --text-color: #1E1E1E;         → Change text color
}

CHANGING GOOGLE FORM LINK
--------------------------
Open "contact.html" and find this line (around line 45):
<a href="https://docs.google.com/forms/d/e/YOUR_FORM_ID/viewform"

Replace with your Google Form URL:
<a href="YOUR_NEW_GOOGLE_FORM_URL"

CHANGING GITHUB LINK
---------------------
Open ALL HTML files (index.html, about.html, contact.html, download.html)
Find: https://github.com/scripthook-vdotnet
Replace with: YOUR_NEW_GITHUB_URL

CHANGING DOWNLOAD LINK
-----------------------
Open "download.html" and find (around line 45):
<a href="https://scripthookvdotnet.info/download/"

Replace with your download URL:
<a href="YOUR_NEW_DOWNLOAD_URL"

CHANGING OFFICIAL SITE LINK
----------------------------
Open "index.html" and find (around line 35):
<a href="https://scripthookvdotnet.info/"

Replace with your official site URL:
<a href="YOUR_OFFICIAL_SITE_URL"

Also update this link in all footer sections across all pages.

CHANGING WEBSITE TITLE/BRANDING
--------------------------------
Open each HTML file and update:
1. <title> tags in the <head> section
2. Logo text in the navigation (<a href="index.html" class="logo">)
3. Footer brand name (<div class="footer-brand">)

CHANGING KEYWORDS
-----------------
Open "index.html" and find the content sections.
Replace "script hook dot net" with your desired keywords.
Update the linked URLs accordingly to match your site structure.

MODIFYING CONTENT
-----------------
All text content is in the HTML files:
- index.html    → Home page content
- about.html    → About/mission/vision content
- contact.html  → Contact page content
- download.html → Download page content

Simply open the file and edit the text inside <p>, <h1>, <h2>, <h3> tags.

CHANGING FONTS
--------------
Open "style.css" and modify the body font-family:
body {
    font-family: 'YourFont', 'Segoe UI', sans-serif;
}

To use Google Fonts:
1. Visit fonts.google.com
2. Select a font and copy the <link> code
3. Add it to the <head> section of all HTML files
4. Update the font-family in style.css

ADDING NEW PAGES
----------------
1. Create a new HTML file (e.g., "services.html")
2. Copy the structure from any existing page
3. Update the content
4. Add a link to the new page in the navigation menu
5. Add the same navigation and footer sections for consistency

═══════════════════════════════════════════════════════════════════════════════
                        📱 RESPONSIVE DESIGN BREAKPOINTS
═══════════════════════════════════════════════════════════════════════════════

The website is fully responsive with the following breakpoints:

Desktop:    > 768px  → Full navigation, grid layouts
Tablet:     768px    → Hamburger menu, adjusted grids
Mobile:     480px    → Single column, stacked elements

To customize breakpoints, edit the @media queries in "style.css".

═══════════════════════════════════════════════════════════════════════════════
                        🛠️ TECHNICAL DETAILS
═══════════════════════════════════════════════════════════════════════════════

Technologies Used:
------------------
- HTML5 (semantic markup)
- CSS3 (modern styling, flexbox, grid)
- Vanilla JavaScript (no frameworks)

Browser Compatibility:
----------------------
✓ Chrome (90+)
✓ Firefox (88+)
✓ Safari (14+)
✓ Edge (90+)
✓ Opera (76+)

Features Implemented:
---------------------
✓ Responsive navigation with hamburger menu
✓ Smooth scroll animations
✓ Intersection Observer for scroll effects
✓ Sticky header with scroll detection
✓ Hover effects and transitions
✓ External link handling (opens in new tab)
✓ Mobile-friendly touch interactions

═══════════════════════════════════════════════════════════════════════════════
                        🔧 TROUBLESHOOTING
═══════════════════════════════════════════════════════════════════════════════

Problem: Styles not loading
Solution: Ensure "style.css" is in the same folder as HTML files

Problem: JavaScript not working
Solution: Check browser console (F12) for errors

Problem: Links not working
Solution: Verify all href URLs are correct and files exist

Problem: Images not showing (if you add images)
Solution: Check file paths and ensure images are in correct folder

Problem: Mobile menu not opening
Solution: Clear browser cache and ensure "script.js" is loaded

═══════════════════════════════════════════════════════════════════════════════
                        📤 DEPLOYMENT OPTIONS
═══════════════════════════════════════════════════════════════════════════════

To Deploy Your Website:
------------------------

1. NETLIFY (Free, Easy)
   - Create account at netlify.com
   - Drag & drop your project folder
   - Get instant live URL

2. GITHUB PAGES (Free)
   - Create GitHub repository
   - Upload all files
   - Enable GitHub Pages in settings
   - Access via username.github.io/repo-name

3. VERCEL (Free)
   - Create account at vercel.com
   - Import project from folder
   - Auto-deploy with custom domain support

4. TRADITIONAL HOSTING
   - Upload files via FTP to your web host
   - Ensure index.html is in root directory
   - Configure domain settings

═══════════════════════════════════════════════════════════════════════════════
                        📝 CUSTOMIZATION CHECKLIST
═══════════════════════════════════════════════════════════════════════════════

Before deploying, update the following:

□ Change colors in style.css (:root variables)
□ Update Google Form link in contact.html
□ Update GitHub link in all HTML files
□ Update download link in download.html
□ Update official site link in all pages
□ Modify content text in all HTML files
□ Update website title and meta descriptions
□ Update footer branding and copyright year
□ Test all links to ensure they work
□ Test responsive design on mobile devices
□ Validate HTML at validator.w3.org
□ Test in multiple browsers

═══════════════════════════════════════════════════════════════════════════════
                        💡 TIPS FOR SUCCESS
═══════════════════════════════════════════════════════════════════════════════

1. Always keep backups of your files before making changes
2. Test changes locally before deploying
3. Use browser DevTools (F12) to debug issues
4. Optimize images before adding them (compress to <200KB)
5. Keep your content fresh and updated regularly
6. Monitor your Google Form responses regularly
7. Consider adding Google Analytics for visitor tracking
8. Add favicon.ico for browser tab icon
9. Create sitemap.xml for better SEO
10. Keep the design clean and professional

═══════════════════════════════════════════════════════════════════════════════
                        📧 SUPPORT
═══════════════════════════════════════════════════════════════════════════════

If you need help with customization:
1. Check this README carefully
2. Search online for HTML/CSS tutorials
3. Use browser DevTools to inspect elements
4. Test changes incrementally

═══════════════════════════════════════════════════════════════════════════════
                        ✨ FINAL NOTES
═══════════════════════════════════════════════════════════════════════════════

This website is designed to be:
✓ Professional and modern
✓ Fully responsive
✓ Easy to customize
✓ SEO-friendly
✓ Fast loading
✓ Accessible

The design is inspired by scripthookvdotnet.info but has been completely
reimagined with modern styling, improved UX, and enhanced responsiveness.

Feel free to modify any aspect of the design to match your brand identity.
The color palette (#BBFE6C, #FFFFFF, #1E1E1E) can be adjusted to your
preferences while maintaining visual harmony.

═══════════════════════════════════════════════════════════════════════════════

Thank you for using this template!
Designed & Developed with ❤️ for the GTA V Modding Community

═══════════════════════════════════════════════════════════════════════════════
