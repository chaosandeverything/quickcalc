QUICKCALC HUB - SETUP GUIDE
===========================

This folder is a complete website. It does not need a server or database.

STEP 1 - Put it online for free (about 15 minutes)
  1. Create a free account at https://github.com
  2. Click "New repository". Name it anything (e.g. quickcalc). Make it Public.
  3. Click "uploading an existing file" and drag ALL the files from this folder in.
     (Upload the files themselves, not the folder.) Click "Commit changes".
  4. Go to Settings > Pages. Under "Branch" choose "main" and "/ (root)", then Save.
  5. After 1-2 minutes your site is live at https://YOUR-USERNAME.github.io/quickcalc/

STEP 2 - Buy a domain (about $10-15/year)
  - Buy a short name from Namecheap, Porkbun or Cloudflare.
  - In GitHub: Settings > Pages > Custom domain. Type your domain and follow the DNS steps shown.

STEP 3 - Replace the placeholders
  Open the files in any text editor and use Find & Replace across all files:
    YOUR-DOMAIN.com           -> your real domain (e.g. quickcalchub.com)
    YOUR-EMAIL@example.com    -> an email you check
  You can also change the name "QuickCalc Hub" the same way.

STEP 4 - Tell Google about the site
  1. Go to https://search.google.com/search-console and add your domain.
  2. Verify it (follow Google's steps).
  3. Under "Sitemaps", submit: sitemap.xml

STEP 5 - Apply for AdSense (after 1-2 months and some visitors)
  1. Apply at https://adsense.google.com
  2. AdSense gives you a <script> tag. Paste it in every .html file where it says:
       <!-- ADSENSE: paste your AdSense <script> tag here after approval -->
  3. Replace the contents of ads.txt with the line AdSense gives you.
  4. Ad units go where it says <!-- ADSENSE: ad unit goes here -->
     (or turn on Auto Ads in AdSense and skip this).

GROWING THE SITE
  - Add a new tool every 1-2 weeks. More pages = more Google searches you appear in.
  - Every new page needs: a clear title, a short explanation, and a FAQ section.
  - Add each new page to sitemap.xml.
  - Check Search Console weekly and build more of whatever gets visitors.
