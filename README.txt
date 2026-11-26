PRIYAKHI'S LITTLE BIRTHDAY UNIVERSE — MADE WITH LOVE
===================================================

START
Open index.html in a modern browser, or host it as described below. No install,
external JavaScript library, account, API key, network assets, or backend needed.
Tap Open my gift to start the experience and enable music. Scroll forwards or
backwards; use Map to jump to chapters. Drag horizontally on scenery to rotate.
The cake can be cut by a horizontal swipe after lighting and blowing candles.

HOST WITH GITHUB PAGES
1. Create a repository (e.g. birthday-universe) on github.com.
2. Upload index.html to the repository root, then commit.
3. Settings > Pages > Build and deployment > Deploy from a branch.
4. Choose main and / (root), then Save. Open the Pages URL when GitHub provides it.
A public Pages website is accessible to anyone with the URL. It is not private.

HOST WITH CLOUDFLARE PAGES
1. In the Cloudflare dashboard, go to Workers & Pages and create a Pages project.
2. Choose direct upload / upload assets, and upload the folder or project ZIP.
3. Deploy, then share the assigned pages.dev URL. No laptop needs to stay on.
Interface labels can vary. This project needs no build command.

PERSONALIZE
Open index.html in a text editor. Search for CONFIG (near the beginning of the
script). Change name, relationship start, reasons, letters and final letter.
The relationship counter uses 25 November 2025 at midnight India time because
no exact start time was provided. Other story dates and short scene copy are in
chapters, memories, future, gifts, wishes, eggMessages and lyrics. Update them
as desired. No birth year or age is assumed. Illustrations are symbolic.

MUSIC
The included original instrumental is synthesized with Web Audio oscillators.
There are no recorded vocals. To use your own song, add an audio file named
birthday.mp3 beside index.html, then set CONFIG.mp3 to 'birthday.mp3'. Music
requires a tap due to browser autoplay rules. Volume is adjustable in chapter 11.

PRIVACY
Wishes, progress and music volume are stored with LocalStorage when supported.
They are not transmitted anywhere. Some browsers restrict storage in local files
or private browsing; hosting on HTTPS is recommended. Do not publish sensitive
personal information on a publicly accessible host. There are no tracking scripts.

TECHNICAL NOTES
The world uses procedural solid meshes, a custom WebGL shader renderer, and a
Canvas 2D perspective renderer when WebGL is unavailable. Both render the same
3D coordinates, object motion and camera path. Visuals are stylized miniatures,
not pre-rendered photographs. The interactive markers are projected into the
screen and use accessible HTML buttons. 3D art and animations are procedural,
not film-quality character rigs or photorealistic materials. No external assets.
No microphone permission is necessary. Reduced-motion settings are respected
for camera transitions and effects, though some small object motion remains.

CHECKS PERFORMED
- JavaScript syntax: node --check passed.
- Headless Chromium: rendered CPU fallback at desktop 1280x800 and mobile
  390x844; zero horizontal overflow observed on mobile.
- Gift opening, sound state, candle sequence, cake cut, flower completion,
  forward/reverse chapter navigation, coupons, wishes: tested.
- Memory Match and Connect Our Hearts completed via interface clicks.
- Catch My Love completed via simulated pointer movement.
- Teddy and gift hunts completed through their interaction handlers.
- No JavaScript page errors during the tested flows.

LIMITS
The named 3dviz Pro Max skill was not exposed in this session, so a custom
implementation was used. This environment disabled WebGL context creation and
blocked normal local URL navigation; browser tests used injected HTML and the
Canvas fallback. Actual WebGL rendering, physical iOS/Android devices, audible
output quality, PNG saving on Safari and persistent storage on a real hosted
origin were not independently verified. No guaranteed frame rate. The site is
not deployed; upload it using the instructions above.
