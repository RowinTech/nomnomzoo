BUNNY BITES — offline app version
==================================

This folder is the whole game. Everything is inside: the fonts, the icons
and the offline cache. After it is installed it works with no internet.

To install it on an Android phone, it must be put online ONE time
(free, about 5 minutes). After that it runs fully offline.

---------------------------------------------------------------
OPTION A — Install as an app (easiest)
---------------------------------------------------------------
1. Unzip this file. You get a folder named "bunny-bites".
2. On a computer, go to https://app.netlify.com/drop
   (make a free Netlify account if it asks).
3. Drag the "bunny-bites" folder onto the page.
   Netlify gives you a link like https://something.netlify.app
4. Open that link on your phone in Chrome.
5. Tap the menu (⋮) → "Install app" (or "Add to Home screen").
6. Done! Bunny Bites now has its own icon on your home screen,
   opens full screen like a normal app, and works offline.

Other free hosts work the same way: GitHub Pages, Cloudflare Pages.

---------------------------------------------------------------
OPTION B — Make a real Android APK file
---------------------------------------------------------------
1. Do steps 1–3 of Option A to get your link.
2. Go to https://www.pwabuilder.com and paste your link.
3. Choose "Package for stores" → Android → Download.
4. Inside the download is an .apk file you can install on your phone
   (allow "Install unknown apps" when Android asks).

---------------------------------------------------------------
Notes
---------------------------------------------------------------
- Your progress (levels, stars, coins) is saved on the phone.
  It is separate from the version you played inside Claude.
- Opening index.html straight from a computer also works for a
  quick try, but the offline install only works through a link (A or B).
