BIENVENUE EN FRANCE: OFFLINE VERSION
=====================================

This folder is a version of the field guide that students can install on
their phone like an app. After it is opened once with internet, it keeps
working with no connection, including saved goals, missions and phrases.

It must be put on a website (https). It will NOT work offline from
Canvas Files, from the Claude link, or as a file opened on a phone.

Check with your school first whether it has a preferred place to host web
pages, especially if your students are under 18.


WHAT'S IN THE FOLDER (upload all of these, together)
-----------------------------------------------------
  index.html               the guide
  sw.js                    makes it work offline
  manifest.webmanifest     lets phones install it like an app
  icon-192.png, icon-512.png, apple-touch-icon.png   the app icon


OPTION 1: NETLIFY DROP (quickest, about 5 minutes)
--------------------------------------------------
1. Unzip this folder on your computer.
2. Go to app.netlify.com/drop in a web browser.
3. Drag the whole unzipped folder onto the page.
4. Create a free account when asked, so the site stays online.
5. Netlify gives you a web address ending in .netlify.app. That's your link.


OPTION 2: GITHUB PAGES (free, good for the long term)
-----------------------------------------------------
1. Create a free GitHub account and a new public repository,
   e.g. "bienvenue-en-france".
2. In the repository, choose Add file > Upload files, and upload every
   file in this folder (not the folder itself). Commit the changes.
3. Go to Settings > Pages. Under "Build and deployment", choose
   "Deploy from a branch", pick the main branch and the / (root) folder,
   then Save.
4. After a minute or two your site is at:
   https://YOUR-USERNAME.github.io/bienvenue-en-france/


ADD IT TO CANVAS
----------------
Modules > + > External URL > paste your new link > tick "Load in a new tab".
Using this link everywhere (instead of the Claude link) keeps students on
one version, so their saved progress stays in one place.


TELL STUDENTS: INSTALL IT BEFORE THE TRIP
-----------------------------------------
Do this at home, on Wi-Fi, and then use the installed app from then on
(progress saved in the app is separate from progress in the browser).

  iPhone (Safari):  open the link > Share button > Add to Home Screen.
  Android (Chrome): open the link > menu (three dots) > Install app
                    (or Add to Home screen).

Then open the app once while still online. After that it works offline.

Good to know:
- The Listen button uses the phone's built-in French voice. On some
  Android phones that voice needs internet; iPhones generally work offline.
- "Copy my results" and "Copy my pocket card" still work offline.


UPDATING THE GUIDE LATER
------------------------
1. Replace index.html on your site with the new version.
2. Open sw.js in a text editor and change  bienvenue-v1  to  bienvenue-v2
   (then v3 next time, and so on). Upload it too.
3. Students get the update the next time they open the app with internet.
