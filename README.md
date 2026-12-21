# PushPop Apps

The primary catalog is the APPS list in PushPopInteractiveWebsite/tools/build_site.py. Rebuild and publish the studio website to update both catalogs. This site renders a static copy immediately and refreshes the app listings from https://pushpopgames.com/apps/ when available. Shared artwork, screenshots and app pages live on that site.

For layout changes, test the primary apps page, then copy apps/index.html, apps/apps.css and apps/apps.js to the root of this repository and publish to main. Keep CNAME and .nojekyll in place.
