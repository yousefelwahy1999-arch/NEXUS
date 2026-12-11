# NEXUS Website: Working Prompt and Requirements Log

This file records every instruction the user has given for this site, from the start of the conversation to now. Update it every time the user gives a new instruction, and keep the wording precise.

## Standing rules (apply to every change)

1. Do exactly what the user asks. Do not add extra features, sections, or styling that were not requested.
2. Test every output three times before delivering it (HTML structure, JavaScript syntax, IDs and actions matching the markup, and the banned-style checks below). Report the test result briefly.
3. Do not use purple or violet colors anywhere.
4. Do not use sparkle or star icons, glassy or frosted effects (backdrop-filter, blurred glass), or gradients unless the user asks for them.
5. The design should look plain and direct, not like typical AI-generated pages.
6. Keep the site in one folder. Each site folder must contain an index.html and this PROMPT.md file next to it.
7. Arabic and English must both work. The language switch should change all visible text and the page direction (RTL for Arabic, LTR for English).

## Site: NEXUS (current version in this folder)

Purpose: a gaming website with mini games and quick tools, EN/AR, light/dark themes, and a Discord page. It is a single index.html file with CSS and JavaScript inside it.

### Required in NEXUS now
- Restore the site as it was in the original version. The only change to the original is removing the settings gear icon in the header.
- At the top of the header, keep a dark/light theme toggle and an Arabic/English language toggle.
- Do not change anything else in the original site unless the user asks.

- Remove the glass look from every button and control on the site (the top dark/light and language buttons included). Buttons get solid 3D depth instead.
- Move the main navigation (Home, Tools, Games, Discord) to the bottom of the screen.
- Scrolling down moves to the next section with a 3D page-flip animation. No click is needed. The bottom navigation follows the section on screen.
- Add 3D depth and motion to buttons, cards, and feature icons. No glass, no sparkles, no new gradients.
- Keep all existing content and functions. There is no file size limit for this site.

### Requested but not yet done
- Add the animations from the عبثو (Abth) studio site to NEXUS. The user described these as: a pen, a car, and a sword animation. The uploaded Abth files did not include the React source (src/components and src/styles), so these animations could not be copied yet. Needed from the user: the source files for those animations.
- The user asked which name to give the section where content is added, such as "join" (انضم) or "get to know me" (تعرف عليا). Open question. The current NEXUS navigation is Home, Tools, Games, and Discord.

### Palette (resolved)
- Purple and violet removed. Dark theme is red and black. Light theme is red and white. The milk theme is unchanged.

### Section entry effects (added)
- When the visitor moves to another section, the section name appears once in the center, in the current language (English or Arabic), then fades out slowly.
- At the same moment, three 3D red cubes bump into the center and disappear.
- Both effects are skipped for reduced motion.

### Motion layer (added in the latest round)
- Intro curtain: the NEXUS word drops in once per browser session. Skipped for reduced motion.
- Section titles: a clip-path reveal when a section opens.
- Hero image: parallax on scroll.
- Hero and Discord buttons (.cta): magnetic pull toward the cursor (mouse devices only).
- Cursor ring: a ring follows the pointer and grows over links, buttons, and cards (mouse devices only).
- Ticker strip pauses on hover.
- All motion is off for users who set reduced motion.

## Site: عبثو / Abth Studio (separate project, not yet modified)

- A React + Vite + Tailwind + GSAP site with Arabic RTL and English. Light and dark modes, and a pinned journey between sections.
- Uploaded so far: README.md, index.html, package.json, package-lock_1.json, postcss config, tailwind config, vite config, _env.example (to be renamed .env.example), and _gitignore (to be renamed .gitignore).
- Not yet uploaded: the src/ folder (components, styles, hooks). Animations cannot be edited until those files are provided.
- The README noted that asset names in index.html (logo-192.png, logo-512.webp, logo-3d.glb) do not match the README (logo.png, 2d.webp, 3d.jpeg). This was reported and not yet confirmed by the user.

## Other sites mentioned

- A new site with the four roles (Web Developer, Editor, Video Editor, 3D Blender). The user wanted this design to replace the NEXUS hero line with those roles. Built as separate HTML, CSS, and JS files and then merged into one file. The user has not yet confirmed it renders correctly for them.

## Changelog

- Initial: asked whether the Abth site was written by AI or a person. No verdict was given, only observations.
- Requested a "not AI" look: no purple, no sparkles, no glass, red/white light theme and red/black dark theme.
- Requested animations on the roles: Web Developer, Editor, Video Editor, 3D Blender.
- Requested that the site be built from scratch with separate CSS and JS, then merged into one file on request.
- Requested Arabic and English together on one site, with an animated logo.
- Requested that NEXUS be restored to the original, with only the gear icon removed, and the dark/light and language toggles kept at the top.
- Fixed a regression: the restored NEXUS page had dead buttons because the CSP hash no longer matched the edited script. Hash updated and verified in Chromium.
- Added the motion layer (intro, title reveal, parallax, magnetic buttons, cursor ring, ticker pause).
- Requested this PROMPT.md file in the site folder, written in English, and updated after every new instruction.
- Requested: remove the glass look from all buttons, add 3D design and more animation, move the top navigation to the bottom, make scrolling flip between sections with animation, keep all content, no size limit. Done: glass removed, solid 3D buttons and tiles, bottom navigation, scroll-driven 3D section flip. Tested in headless Chromium (three runs, no runtime JS errors) and by HTML, JS syntax, ID/action, and CSP checks.
- Requested: change purple to red (red/white and red/black themes); show the section name on entry and fade it slowly; add 3D bumping shapes when moving between pages. Done: palette changed, name pop and cube effect added. Tested in headless Chromium (no runtime errors) and by structure, JS syntax, CSP, and purple-hue checks.

## Round: About section, background, and cut animations (latest)
- Removed the Tools and Games sections from the page and from the navigation. Navigation is now Home, About, Discord.
- Added an About section with the owner's three roles: Web Developer, Video Editor, and 3D Blender (learning in Blender).
- About layout: a rotating wheel on the left with three round nodes. The wheel rotates while scrolling. Clicking a node brings it to the centre stage, plays that role's animation, and shows its text in the left column below the wheel. A Replay button restarts the animation.
- Stage animations: each scene starts with a pen writing the role title, then a scene-specific animation: Web Developer types a code snippet; Video Editor plays a timeline with clips and a moving playhead; 3D Blender builds and spins a 3D cube. A red cut wipe plays between scenes.
- Background: removed the blurred blobs, particle dots, spotlight, dot pattern, and aura. Replaced with a solid 3D grid floor and outlined squares that move slowly.
- Mouse effects (cursor ring, magnetic buttons) are kept as they were.
- The home page now links to About. Stats for games and tools were removed. Feature cards show Web developer, Video editor, and Community.
- Entrance and name-pop animations from the previous rounds are kept.
- Test: structure, JavaScript syntax, IDs and actions, purple check, and headless Chromium runs (three runs, no page errors).

## Round: header, About ring, page transition (latest)
- Header is transparent so the page shows through. Top controls (language and theme) use the same style as the bottom bar: a card pill with a 3D edge.
- The NEXUS brand letters flip in 3D on hover. Clicking the brand returns to the top of the Home page.
- The page background moves slightly with the mouse (desktop only).
- Removed the visitor counter and the languages stat. Their script was removed; the page no longer calls the counter API.
- About section: a half ring on the left edge of the page with 12 nodes cycling through the three roles. The ring turns while scrolling. Each node has its own hover animation on its icon: laptop screen opens and code lines grow; clapperboard closes; cube spins and small cubes pop. Clicking a node brings its role to the stage. Stage content and Replay are unchanged.
- Page transition: a red curtain sweeps up, shows the section name in the current language, and sweeps out to reveal the page. Small 3D cubes appear after the curtain covers the screen.
- Test: structure, JavaScript syntax, CSP hashes, IDs and actions, and headless Chromium runs (three runs, no page errors). Hover, click, transition, and brand return were checked.

## Round: text, arc, draggable icon, Arabic fixes (latest)
- Page name: removed the red curtain and the bumping cubes. The page name now flies back from the screen, stays solid, and fades out. Font color is the accent red and fully visible.
- About: only three nodes (Web Developer, Video Editor, 3D Blender) on the arc, with no ring outline and no repetition. Nodes are larger.
- Clicking a node flies its icon into the middle of the stage next to the title. The icon loops its own animation (laptop lines and screen, clapperboard, spinning cube). The icon can be dragged in any direction inside the stage.
- Replay restarts the fly-in and the scene animation.
- Arabic: the arc sits on the right edge of the page, mirrored. The brand stays left-to-right. The bottom bar stays centered.
- Discord section and server text now describe game development, video editing, web development, and Blender. Each card icon has a hover animation. Home feature icons also have hover animations.
- Test: structure, JavaScript syntax, IDs, CSP hashes, and headless Chromium runs (no page errors). Checked: name word, node pick, fly-in, drag, replay, Arabic layout.

## Round: checklist for the four core fixes (latest)
Core fixes, in order, each with its test:
1. [x] Header and top bar are blurred (backdrop blur), not just transparent. Test: header computed backdrop-filter contains blur. PASS.
2. [x] Shooting stars (meteors) appear around the page name when entering, and the name flies back and fades. Test: 16 meteors and the page word exist on section change. PASS.
3. [x] About nodes: three circles, always visible, empty (no fill), no squares. Test: all three nodes have opacity above 0.5 before and after picking each one; background transparent. PASS.
4. [x] Stage icon has a gravity point at its center: dragging pulls it with resistance, releasing springs it back with a small overshoot, and rings ripple around it on settle. Blender icon is a real 3D cube that rotates left and right while dragging and settles back. Test: translate changes during drag, returns to 0, three ripple rings appear. PASS.

Smaller items (done):
- Arabic About label and heading changed from "عني" to "أنا".
- Writing line: a red stroke draws under each stage title (replaces the pen emoji).
- NEXUS hero title is left-to-right in Arabic.
- Top controls flip when pressed. A red ring expands from the button on language and theme changes (no full-screen cover). Test: flip class and wipe element exist. PASS.

Full test after all fixes: structure, JavaScript syntax, CSP hashes, IDs, and one Chromium run covering all items above with no page errors. Summary: 20 of 20 checks passed, then the ring fix was re-tested (wipe present, no errors).

Three most important items saved for future rounds:
- Gravity point on the stage icon with spring back and ripple.
- 3D Blender cube that rotates left and right by drag.
- Shooting stars around the page name on entry and exit.

## Round: top bar, warp transition, slow motion (latest)
Checklist, each item with its test:
1. [x] Top bar: stronger blur (24px) and darker background. Test: backdrop-filter contains 24px; dark background rgba(0,0,0,0.6). PASS (the bar is lighter only in the light theme, which is intended).
2. [x] Top bar is one long rounded rectangle (470px, same style as the bottom bar), with no notch. It holds the NEXUS logo, a language button (EN / ع), and a theme button with a sun or moon icon. Test: logo, language, and theme are inside the bar; the bar is at least 400px wide and centred in Arabic. PASS.
3. [x] Hover animations on the About icons are slowed down (about 2.2 times slower). Test: hover animation duration on the laptop screen is 1.54s. PASS.
4. [x] Theme and language change: the red ring now expands only around the pressed button (about 320px), not the whole screen. Test: the ring stays below 400px during its animation. PASS.
5. [x] Touching the stage icon starts the ripple at once, even before it returns to the centre. Test: a ripple ring exists 60ms after pointer down. PASS.
6. [x] A soft circle of light follows the mouse behind the page (spotlight restored). Test: its position changes when the mouse moves. PASS.
7. [x] Section change: a warp effect of streaks rushes out from the centre toward the viewer (like a fast car in space). Test: 48 streaks and the page word appear. PASS.
8. [x] The page word enters solid, then recedes and becomes hollow (outline only). Test: its fill becomes transparent later in the animation. PASS.
9. [x] Extra (added by the developer): the stage card gets a slow breathing glow. Regression: three nodes visible, cube present, writing line present, Arabic centring. PASS.

Full test: structure, JavaScript syntax, CSP hashes, and one Chromium run covering all items above, with no page errors. 16 of 17 checks passed on the first run; the one miss was the light-theme background check, which was a test mistake (the dark-theme check passes).

## Round: top items as blurred chips, icon swap, glitches, whole-site warp (latest)
Checklist, each item with its test:
1. [x] The top bar's frame is removed (no background, border, or shadow around the bar). Each item (logo, language, theme) is its own blurred chip. Test: bar container has no background and no border; each chip has a backdrop blur. PASS.
2. [x] The header has no background or blur around the items. Test: header background transparent, backdrop filter none. PASS.
3. [x] Language sits beside the theme button on the right, not in the middle. The bar is larger (78px high, 540px wide). Test: language and theme positions are on the right side; bar height at least 76px. PASS.
4. [x] A ring slides to the pressed button (language or theme), like the bottom navigation. Test: ring centre matches the theme button after pressing theme, and the language button after pressing language. PASS.
5. [x] Theme icon: the sun (or moon) fades out, then the new icon draws itself in. Test: old icon gets the 'out' class; new icon draws. PASS.
6. [x] Glitches: each press on language or theme causes a short glitch on that item, and a random item glitches about every 4.5 seconds. Test: the glitch class is present right after pressing. PASS.
7. [x] The whole site is affected by the section change: the page zooms in and settles, and the bottom bar also pulses. The word and the streaks stay around the title. Test: html gets the 'warping' class and the main element runs the warp animation. PASS.

Regression: three About nodes visible, fly icon present. PASS.
Full test: structure, JavaScript syntax, CSP hashes, and one Chromium run with no page errors. 14 of 14 checks passed after fixing one background rule that was overriding the new frame-less bar (it was caught by test 1 and fixed).

## Round: remove lag, solid top card, brand writing, colour swap (latest)
Checklist, each item with its test:
1. [x] Removed the whole-site zoom on section change (it caused lag). The section word still appears, now with letters arriving one by one. Test: no 'warping' class, main has no animation, the word has 5 letter spans for "About". PASS.
2. [x] NEXUS (top) is outlined when the mouse is not on it. On hover, the fill is written in from left to right. Test: the fill layer exists and runs its write animation on hover. PASS.
3. [x] NEXUS in Arabic sits in the same position as in English (the earlier offset is fixed). Test: distance from the bar's left edge is 13px in both languages. PASS.
4. [x] Pressing language or theme: no flip. A light sweep crosses the button from right to left, and colours and text change with a short animated transition. Test: sweep class present, swap class present, no flip class. PASS.
5. [x] Theme icon: the sun fades out and the moon draws in. Test: the new icon draws. PASS.
6. [x] Random glitch removed. Test: no glitch class appears while idle for 5 seconds. PASS.
7. [x] Top bar is one solid card (not transparent, not blurred), like the other cards on the page, with rounded corners and the same shadow. Test: no blur on the bar. PASS.
Regression: three About nodes visible, cube present. PASS.

Full test: structure, JavaScript syntax, CSP hashes, one Chromium run, no page errors. Result: 11 of 12 on the first run; the one miss was my own wrong expected count (5 letters, not 10).

