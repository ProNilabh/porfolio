# Nilabh Pandey — Portfolio

Personal academic site of **Nilabh Pandey**, computer vision and edge AI researcher and double-degree MS student at HSLU (Switzerland) and the University of Aveiro (Portugal): research interests, publications, awards, research experience, projects, teaching and service, a small lab of mini-games built on the research, and a few photos from outside the lab.

**Live:** [nilabhpandey.com](https://nilabhpandey.com)

One page. No frameworks, no build step, no dependencies: just `index.html`, a few pictures and the CV, all in the same folder.

## Files to upload

| File | Purpose |
|---|---|
| `index.html` | The whole site |
| `Nilabh_Pandey_Image.jpg` | Portrait in the hero (1000 × 1143). To change it, upload a new picture under the same name, at least 1000 px wide. |
| `photo_mountain.jpg`, `photo_lake.jpg`, `photo_train.jpg`, `photo_santa.jpg`, `photo_snow.jpg`, `photo_fpv.jpg` | The photos in **Outside the Lab** |
| `drone.png`, `train.png` | The flying drone and the train on the left edge |
| `Nilabh_Pandey_CV.pdf` | Target of the **Download CV** buttons. Use exactly this name. If the file is missing, the CV buttons hide themselves. |

A picture that is missing on the server is left out of the page instead of showing as a broken image.

---

## Features

### Interactive
- **Play the Research**: three mini-games based on real projects, with saved high scores, touch and keyboard controls, a 3-2-1 countdown, and auto-pause when you scroll away or switch tabs.
  - **Drone Run**: fly a drone through the gaps between glass towers. Inspired by UAV work at NESAC.
  - **Facade Inspector**: find cracked glass panels before time runs out while ignoring reflections. You're scored like a classifier, with precision, recall and F1. Inspired by the IEEE I2CACIS 2025 paper.
  - **Target Lock**: keep a servo-driven turret's crosshair on a jinking drone inside a YOLO-style bounding box. Inspired by the drone detection & tracking project.
- **Contact form**: messages go straight to Nilabh's inbox through [Web3Forms](https://web3forms.com) (free, no backend). Until an access key is added, the form opens the visitor's email app with the message filled in.
- **Interactive terminal**: the Skills section is a working shell (`help`, `projects`, `skills ml`, `play drone`, `lang de`…) with Tab completion and command history.
- **Command palette**: `Ctrl K` / `⌘K` jumps to any section, switches language or theme, copies the email, saves the contact card, shares the page, starts a game or saves the page as a PDF.
- **Download CV** from the hero, the contact section, the footer, the command palette and the terminal (`cv`).
- **Flying drone**: a real quadcopter that flies from heading to heading as you scroll and hovers over the photo at the top. Click it to start Drone Run.
- **Train**: a Swiss R41 runs down a track on the left edge as you scroll. On phones it is smaller and has no track.
- **Outside the Lab**: a photo wall with hikes, lakes, a train and a very large Santa.
- **Experience tabs**, **filterable projects** (research projects first, eight shown, the rest behind "Show all", older ones in a fold-out "Earlier projects" list) and **skills tabs**.
- **Copy BibTeX** on each paper, **copy email**, **save contact (.vcf)** and **share** (native share sheet on phones; copies the link on desktop).
- Easter eggs: a signature in the browser console, and the Konami code (↑ ↑ ↓ ↓ ← → ← → B A) unlocks a gold drone.

### Languages & themes
- **6 languages**: English, German, French, Portuguese, Spanish and Hindi. Every visible string is translated, including the games, the terminal and the contact form.
- Detects the browser language on the first visit and remembers the choice.
- **Dark / light theme**, remembered, over a slow background of contour lines. The Publications section always uses the opposite theme.
- Flags are inline SVG, because Windows can't display emoji flags.

### Quality
- Responsive from 320px phones to wide screens. Mobile gets a full-screen menu and 16px inputs so iOS doesn't zoom in.
- Accessible: keyboard navigation everywhere, ARIA tabs and dialogs, visible focus, a skip link, and support for `prefers-reduced-motion`.
- SEO: Open Graph and Twitter cards, a canonical URL, JSON-LD `Person` schema (universities, expertise, LinkedIn / GitHub / Google Scholar profiles) and a translated meta description.
- **Print / Save as PDF** produces a clean, resume-style page.
- Content stays readable with JavaScript disabled: every experience entry, project and photo is shown, and controls that need JavaScript are hidden.
- The count-up (and the scramble when you click the name) is painted over the real text, so crawlers and screen readers always get the correct name and numbers.
- No analytics and no cookies. Preferences and high scores stay in the visitor's own `localStorage`.

## Sections

Hero · About · Research Interests · Experience · Education · Publications · Honors & Awards · Projects · Teaching & Service · Skills · Lab · Outside the Lab · Contact

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl K` / `⌘K` | Open the command palette |
| `Esc` | Close the palette or menu · pause a game |
| `Space` / `↑` | Drone Run: climb (or click / tap) |
| Arrow keys + `Enter` | Facade Inspector: move and select a panel (or click / tap) |
| Arrow keys | Target Lock: move the crosshair (or mouse / drag) |
| `Tab` · `↑` `↓` · `Ctrl L` | Terminal: autocomplete · history · clear |

## Terminal commands

| Command | What it does |
|---|---|
| `help` | List all commands |
| `whoami` | Short introduction |
| `ls`, `cd <section>` | List sections / scroll to one (`cd projects`) |
| `experience`, `projects`, `papers`, `education`, `teaching` | Print that section in the current language |
| `skills <category>` | Show a skill group: `lang`, `ml`, `cloud`, `hw`, `dom`, `spoken` |
| `contact`, `email` | Show contact details / copy the email address |
| `hire` | Open a new email |
| `play <game>` | Start `drone`, `facade` or `track` |
| `theme [dark\|light]` | Switch the theme |
| `lang <code>` | Switch language: `en`, `de`, `fr`, `pt`, `es`, `hi` |
| `cv` | Download the CV |
| `print` | Save the page as a PDF |
| `neofetch`, `date`, `echo`, `history`, `clear` | The usual |

## Customizing

Everything lives in `index.html`:

- **Contact form**: get a free access key at [web3forms.com](https://web3forms.com) (enter your email; the key arrives by email), then replace `YOUR_WEB3FORMS_ACCESS_KEY` in the contact form's hidden `access_key` field. The key is public by design and only ever sends to your address. The free plan covers 250 messages a month.
- **CV**: replace `Nilabh_Pandey_CV.pdf` in the repository whenever the CV changes; nothing in the code needs editing.
- **Text & translations**: the `T` object at the top of the `<script>`. Every language uses the same keys, so edit all six.
- **Sections**: edit the matching `<section>` markup. Cards, tabs and reveals style themselves.
- **Games**: the `INTERACTIVE LAB` block in the script. The difficulty constants (speed, gap size, round length) sit at the top of `makeDrone`, `makeFacade` and `makeTrack`.
- **Terminal commands**: the `INTERACTIVE SHELL` block.
- **BibTeX entries**: the `COPY BIBTEX` block (full co-author lists included).
- **Contact card**: `saveVCard()` in the `SAVE CONTACT (.vcf) + SHARE` block.
- **Projects**: the order of the cards in the Projects section is the display order; `PROJ_CAP` in the script sets how many show before "Show all". Glass facade, Baltic-ECA-Net, stereo depth, drone detection and the language-learning assistant link to their repositories; HushNet links to its repository too; DiveSSI and the smart-home system link to demo videos; LiDAR SLAM, image stitching and the forecasting project have no link.
- **Photos**: replace a `photo_….jpg` with another picture of the same name, then edit its caption (`c_…`) and description (`a_…`) in the `T` object.
- **Drone and train**: set `SHOW_DRONE` or `SHOW_TRAIN` to `false` in the `DRONE + TRAIN` block to switch either one off. Visitors who ask their device for reduced motion don't see the drone.
- **Hero numbers**: `data-count` and the text inside each `.count` in the hero. They are exact (5 publications, 14 projects, 4 research roles), so update them when a list changes.
- **Latest**: the `n1`–`n4` strings in the `T` object (`_w` is the date, `_d` the text). Keep the newest first.
- **Colors & fonts**: the CSS variables in `:root`, `[data-theme="dark"]` and `[data-theme="light"]`; the rest of the look is in the block marked `LOOK (December 2026)`.

## Languages

| Code | Language | Notes |
|---|---|---|
| EN | English | Default |
| DE | German | Swiss Standard German spelling (`ss`, no `ß`) |
| FR | French | |
| PT | Portuguese | Portugal flag |
| ES | Spanish | |
| HI | Hindi | Devanagari script |

## Tech

Single-file HTML, CSS and vanilla JavaScript, with Canvas 2D for the games and the contour lines. The contact form posts to the Web3Forms API. Fonts: Archivo and IBM Plex Mono, loaded from Google Fonts.

## Credits and license

© 2026 Nilabh Pandey. All rights reserved, except for the picture below.

- `drone.png`: photo of a Holybro X500 v2 from the [PX4 User Guide](https://docs.px4.io/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: background and propellers removed, brightened, resized. The page footer carries this credit; keep it there while the picture is in use.
