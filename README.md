Media Station X portal files for GitHub user: anschhi

FILES
- start.json
- menu.json

GITHUB PAGES SETUP
1. Create a GitHub repository named exactly: msx
2. Upload start.json and menu.json to the repository root.
3. In repository Settings > Pages, set Build and deployment to:
   Deploy from a branch
   Branch: main
   Folder: /(root)
4. Wait for GitHub Pages to publish. The start file should be:
   https://anschhi.github.io/msx/start.json

MEDIA STATION X SETUP
1. In MSX open Settings > Start Parameter > Setup.
2. Enable the security lock (HTTPS).
3. Enter hostname:
   anschhi.github.io
4. Follow the setup prompts.

MENU CONTENT
- Lookmovie -> direct link to https://lookmovie2.to
- EffedUpMovies -> direct link to https://www.effedupmovies.com

IMPORTANT
The Lookmovie button is a direct website link. It does NOT reproduce the
existing t.lm2.cx portal's internal "Media Center > Watch Now" configuration.
Keep your existing MSX setup until this new portal has been published and tested.
If you want the Lookmovie button to return to the exact existing portal, we need
its actual target URL / JSON structure rather than assuming it is the public site.

Compatibility note:
The portal structure follows the official MSX Start Object, Menu Root Object,
Menu Item Object, and Content Root/Object specifications. Opening the external
websites is supported as a link action, but playback of their video players on
your Samsung TV is not guaranteed and must be tested.
