SRI RATHNA FANCY STORE - DEPLOY ON VERCEL (FREE)
================================================

1) YOUR ADDRESS (already set)
   The site is pre-filled for the free address:  https://rathnafancystore.vercel.app
   When creating the project on Vercel, name it exactly:  rathnafancystore
   If Vercel says the name is taken, pick another name, then in VS Code press Ctrl+Shift+H and
   replace  https://rathnafancystore.vercel.app  with  https://<your-name>.vercel.app
   (also do this if you ever buy a custom domain).

2) DEPLOY (easiest - no coding)
   a) Go to vercel.com -> sign up free (Hobby plan).
   b) Click "Add New..." -> Project. Easiest options:
      - Drag-and-drop is not offered on Vercel, so either:
        * Push this folder to a GitHub repo and "Import" it on Vercel, OR
        * Install the CLI:  npm i -g vercel   then run  vercel  inside this folder
          (answer the prompts; use  vercel --prod  for the live version).
   c) Framework Preset: "Other". Build command: leave EMPTY. Output directory: leave EMPTY / "."
   d) Deploy. index.html is served at the root automatically.

3) FILES THAT MATTER FOR VERCEL
   vercel.json   security headers + long caching for images (already included)
   404.html      shown automatically for unknown pages
   sitemap.xml / robots.txt / site.webmanifest / favicon.ico  (served from root)

4) AFTER IT IS LIVE
   - Google Search Console -> add your URL -> submit  /sitemap.xml
   - Create/claim your Google Business Profile (Big Bazaar Street, Mayiladuthurai,
     +91 76392 02390) and add the website link - best for "fancy store near me" searches.
   - Check social preview: opengraph.xyz ; structured data: search.google.com/test/rich-results
   - Confirm opening hours (Mon-Sat 10-9, Sun 10-2).

NOTE: the free .vercel.app address works for SEO, but a custom domain (about Rs 700-900/yr
for a .in) looks more trustworthy on Google Maps and printed bills.
