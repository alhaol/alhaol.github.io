# alhaol.github.io

Personal portfolio and tools website for **Ibrahim AbuAlhaol** — AI Technical Lead | PhD, PEng, SMIEEE — hosted at [alhaol.github.io](https://alhaol.github.io).

## Overview

A static GitHub Pages site built with plain HTML, [Tailwind CSS](https://tailwindcss.com/), and vanilla JavaScript. The main portfolio is data-driven: content is loaded from `conf/profile.json` and styled via `conf/style.json`, making it easy to update without touching HTML.

## Run locally

```bash
python -m http.server 8000   # then open http://localhost:8000/
```

No build step, no package manager.

## Structure

```
.
├── index.html          # Main portfolio / CV page (two foldable docks: hub bottom-right → Playlists, Apps Hub, Articles, Blooms, Memory, Books, Prompts, Pages, Snippets, Resources, TaskMaster, Skills; stats bottom-left → citations, patents, conferences, journals)
├── conf/
│   ├── profile.json    # Portfolio data (bio, experience, publications, patents…)
│   └── style.json      # Theme / colour-scheme configuration
├── assets/             # Shared static assets (profile image; also used as site-wide favicon)
├── links/
│   ├── index.html      # Apps Hub — searchable, category-filtered card grid (data-driven)
│   └── links.json      # App registry (edit this to add / update / remove apps)
├── presentations/      # Browser-native HTML decks
│   ├── index.html      # Presentations Hub landing page (data-driven)
│   ├── presentations.json   # Deck registry (edit to surface a new deck)
│   ├── assets/         # Shared deck engine: css/, js/, images/, pdfs/, artifacts/
│   └── Presentations/
│       ├── _template/      # Reusable HTML deck template — duplicate per new deck
│       ├── _not_approved/  # Gitignored: draft decks live here until approved
│       └── <slug>/         # Approved decks live one level up; listed in presentations.json
├── articles/           # Technical Articles series
│   ├── index.html      # Articles landing page (81 articles grid)
│   ├── Post_Images/    # Hero images for articles (Image_NN.png/.jpg, 1200x630; Fig_NN_* for in-article raster figures)
│   ├── LinkedIn_Posts/ # Companion LinkedIn post drafts (one per article)
│   └── Articles/       # Individual article pages
│       └── _not_approved/  # Gitignored: draft articles staged here until approved
│       └── # 81 article pages, the-paradigm-shift.html … shared-verifiable-layer.html (plus verbs-not-nouns.ar.html, the first Arabic RTL edition)
├── playlist/           # Playlists Hub
│   ├── index.html      # Playlists landing page (card grid, gold accent)
│   ├── playlists.json  # Playlist registry (edit to surface a new playlist)
│   └── <slug>/         # One playlist per folder: index.html + data.json
└── apps/               # (partial listing — see the Pages & Apps table below for all apps)
    ├── _not_approved/  # Gitignored: draft apps staged here until approved
    ├── 21/             # 21 Repetitions tracker
    ├── books/          # Neural Archive — AI & data science e-book library
    ├── build-system/   # Build System playlist (14 self-improvement videos)
    ├── careermap/      # Interactive career journey / timeline
    ├── collection/     # Curated video collection (48 videos)
    ├── dash/           # Geometry Dash audio library (20 tracks)
    ├── fullbody/       # Full-body workout video playlist (5 videos)
    ├── hifz/           # Quran Hifz Repeater — memorisation tool
    ├── ibm-ai/         # AI concepts video playlist (11 videos)
    ├── ibm-cs/         # Cybersecurity Architecture video series
    ├── invest-python/  # Python for investing video playlist (15 videos)
    ├── rukus/          # Quran Ruku Ultimate — Arabic reader with audio
    ├── systems/        # Life Systems Visualizer (AFPISH & P3N3SLW)
    ├── tasfeer-alsadi/ # Tafseer Al-Sadi — full 114-surah Arabic video series
    ├── tier-lists/     # Exercise tier-list video playlist (7 videos)
    ├── todo/           # TaskMaster: full-screen time-block task board
    ├── warmup/         # Warmup & core workout playlist (25 videos)
    ├── game-train/     # Siege Hands — left-hand & mouse muscle-memory trainer game
    └── wizard-duel/    # Wizard Duel — 2-player turn-based battle game with monsters
├── memory/             # Memory Classes — cognitive masterclasses built for long-term retention
│   ├── index.html      # Memory Hub (data-driven from memory.json)
│   ├── memory.json     # Memory-class registry
│   ├── Memories/       # Individual class pages (NN_slug_YYYY-MM-DD.html)
│   ├── LinkedIn_Posts/ # Companion post drafts (one per class)
│   └── _not_approved/  # Gitignored: drafts staged here until approved
├── books/              # Books — full books distilled into interactive workbook pages
│   ├── index.html      # Books Hub (data-driven from books.json)
│   ├── books.json      # Book registry
│   ├── books/          # Individual book pages (NNN_slug.html)
│   └── _not_approved/  # Gitignored: drafts + their .book.json staged here until approved
├── workshops/          # Hands-on, code-first workshop decks (reuse the presentations deck engine)
│   ├── index.html      # Workshops hub (data-driven from workshops.json)
│   ├── workshops.json  # Workshop registry
│   ├── assets/         # workshop.css — workshop-only components (exercises, callouts, motion)
│   └── <slug>/         # One folder per workshop: index.html + images/
├── pages/              # Masterclass Library — 6 Zero to Hero learning pages (NNN_slug.html), built by the create-page skill
│   ├── index.html      # Static card-grid landing page (not data-driven; add a card per new class)
│   └── NNN_slug.html   # Individual masterclass pages (001_the_synthetic_mind.html …)
├── snippets/           # Snippet Library — short, self-contained, vetted reference scripts
│   ├── index.html      # Card-grid gallery with filter (not data-driven; add a card per new snippet)
│   └── NN_slug/        # One folder per snippet: NN_slug.html doc page + source (.py/.sh/.js)
└── resources/          # Research Resources — filterable index of tier-one research sources
    └── index.html      # Single self-contained page; the registry is the RESOURCES array inside it
```

## Pages & Apps

| App | URL | Description |
|-----|-----|-------------|
| Portfolio | `/` | Full CV: bio, motto, experience, education, patents, publications, recent activity. The portrait is the contact link (mailto). Every section folds, one open at a time. Two docks, both starting folded: **hub** bottom-right (`+` unfolds Playlists, Apps Hub, Articles, Blooms, Memory, Books, Prompts, Pages, Snippets, Resources, TaskMaster, Skills; Presentations commented out) and **stats** bottom-left (`#` unfolds citations, patents, conferences, journals). Folding either flattens its glyph — `+` to `−`, `#` to `=` — and Esc or a click outside does the same. |
| Apps Hub | `/links/` | Landing page for all apps below — searchable, category-filtered card grid (data-driven via `links/links.json`) |
| Technical Articles | `/articles/` | 81-article series on agentic AI, cognitive systems, AI security, leadership, and advanced engineering practices (dark-blue theme). Data-carrying diagrams are authored inline SVG (see `the-experience-bottleneck.html`); heroes are authored as vector art and exported to `Post_Images/Image_NN.png` |
| Bloom Classes | `/blooms/` | Single-topic learning pages structured by Bloom's Taxonomy in Peak Preview order: an opening judgment call you cannot yet defend, the foundation built underneath it, then a capstone that resolves it. Each page carries a level pyramid, sticky sidebar, freehand sketchpad and a retrieval quiz that resurfaces what you missed. |
| Memory Classes | `/memory/` | 3-class series that moves one concept into long-term memory via the 5-step cognitive sequence (chunk, offload to a diagram, spring a trap, scaffold, then re-encode it into the format you will actually retrieve it in: a decision card, a rule you say aloud, a diagram you redraw from memory, a causal graph you rebuild edge by edge, a procedure with the decisions blanked out, a letter system you fill in yourself, a metrical rule, or real code). Each page carries a freehand sketchpad, a light/dark toggle and a retrieval quiz that resurfaces what you missed. |
| Learning Prompts | `/prompts/` | 11 copy-paste prompts that turn any chat AI into an active tutor — it asks before it tells and won't hand over the answer until you've tried. Searchable icon card grid; opening a prompt gives you a form for its `[PLACEHOLDER]` blanks with live substitution, a one-click copy, and a hand-off into a fresh chat. Driven by `prompts/prompts.json` over the markdown in `prompts/mds/`. |
| Books | `/books/` | 2 books distilled into interactive workbooks: every model the book actually teaches gets a redrawn diagram, a what/how/when card and a worked example, all placed on a 2x2 memory map so a model can be found again mid-decision. Each page lets you sort your own items into a model's zones, sketch over the figure and answer three questions in place, with everything persisted locally and exportable as JSON. Login-gated. |
| Presentations | `/presentations/` | Browser-native HTML decks (cyber theme + light/dark toggle). Arrow keys to navigate, `F` fullscreen, `T` theme, `O` overview, `N` speaker notes, `↓ pdf` button or `E` to export. Decks cloned from `Presentations/_template/`. Current decks: _template demo, The Efficiency Trilemma, Predicting the Network |
| Workshops | `/workshops/` | 1-workshop hands-on series (shared deck engine, login-gated, code-first). Build-along decks where each module ends in a "your turn" exercise; real code embedded via the create-workshop-presentation-html skill's scripts. |
| Playlists | `/playlist/` | Video courses, one folder per playlist, each with its own tracker. The hub is a searchable, tag-filtered card grid driven by `playlist/playlists.json`; a playlist page reads its own `data.json` and keeps watch progress, ratings, tags, notes and per-video annotations in the browser. Currently 5 playlists (150 videos): Gemini Enterprise (49, English), Math for Data Science (10, English), Your Life as a System (11, English) and| Pages | `/pages/` | Masterclass Library — 6 Zero to Hero learning pages. Each distils a topic into 4 to 9 stations that form a mnemonic, with a rule, why it works, the trap, a 5-minute drill, a Zero/Practitioner/Hero ladder and a recall check per station, then letter recall, a scenario drill and self-rating on a spaced schedule. Every page has its own metaphor, hero picture, palette and font: The Synthetic Mind (detective's evidence board), The Wealth Barbell (four garden plots), The Grafted Tree (Islamic roots, Western branches), The AFPISH Operating System (a life scheduler), The Focus Loop (a pit lane), 7 AI skills that outlast the tools (an alpine route). |te restart into a 20-second one). |
| Snippets | `/snippets/` | Snippet Library — 10 short, self-contained, vetted reference scripts (Python, Bash, JavaScript) with a filterable card gallery. Each opens a doc sheet with usage, input/output, and source. Covers hash-file, json-pretty-print, find-large-files, csv-to-json, count-lines, port-check, backup-file, disk-usage-top, uuid-gen, slugify. |
| Skills | `/skills/` | Skills board: 3 copy-ready Claude Code skill markdowns (self-evolving-setup, session-retro, plan-then-go). Full-screen treemap like TaskMaster, where each card shows the skill's name and purpose and its area is proportional to the skill's word count. One click copies the raw markdown; opening a card shows the whole file with Download .md and the `.claude/commands/` save path. Login-gated. `skills/index.html` is generated from `skills/mds/*.md` by the user-global `add-md-skill` skill (`/add-md-skill`), so add or edit a markdown and rebuild rather than editing the page. |
| Research Resources | `/resources/` | Curated index of 267 tier-one research sources across AI/ML, robotics, cybersecurity and 5G/6G wireless (plus a shared core, a cross-cutting reproducibility section, and 21 technology influencers worth reading daily). Every entry says what you get from it and why it is worth the time. **30 ranked top picks** (5 per domain) lead each section with a personalised rationale tied to the profile in `conf/profile.json`: agentic AI, knowledge graphs, GNNs, network digital twins, O-RAN, and the 55-patent IP portfolio (11 granted, 44 pending). Filter by domain, by type or by picks only; search names/descriptions/tags; `/` focuses search; copy the visible set out as markdown. Light/dark toggle persisted in localStorage, overridable with `?theme=light` or `?theme=dark`. Colour-and-shape icons per type and domain, skip link, `aria-pressed` filters and a live result count. Single self-contained page; the registry is the `RESOURCES` array in the file. |
| InvestStack | `http://138.197.135.196:5173/` | External — agentic investment platform with AI-powered basket analysis and investor education |
| Learn | `https://learn.138-197-135-196.sslip.io/` | External — learning platform with a library of online courses |
| 30-Day Calisthenics | `https://calist.138-197-135-196.sslip.io/` | External — 30-day no-gym challenge tracker with sign-in; each user's progress is saved to their account, and admins add users |
| 21 Repetitions | `/apps/21/` | Habit-building tracker based on the 21-repetitions principle |
| Neural Archive | `/apps/books/` | AI & data science e-book library with PDF viewer (12 books) |
| Build System | `/apps/build-system/` | Curated self-improvement & productivity video playlist (14 videos) |
| Career Map | `/apps/careermap/` | Interactive visualisation of Ibrahim's professional journey |
| AI Collection | `/apps/collection/` | Curated videos: Agentic OS, Anthropic Rattle, Orca agent orchestration, personal finance in Canada, agentic AI (48 videos) |
| Dash Audio | `/apps/dash/` | Geometry Dash music audio library (20 tracks) |
| Full Body | `/apps/fullbody/` | Science-based full-body workout video playlist (5 videos) |
| Quran Hifz | `/apps/hifz/` | Quran memorisation repeater with loop and segment controls |
| IBM AI | `/apps/ibm-ai/` | Foundational AI concepts and terminology video playlist (11 videos) |
| Cybersecurity Videos | `/apps/ibm-cs/` | Cybersecurity Architecture Series video collection |
| Invest Python | `/apps/invest-python/` | Python for finance and stock analysis video playlist (15 videos) |
| Quran Ruku | `/apps/rukus/` | Quran reader organised by ruku with Arabic text and audio |
| Life Systems | `/apps/systems/` | Multi-system visualiser for AFPISH & P3N3SLW frameworks |
| Tafseer Al-Sadi | `/apps/tasfeer-alsadi/` | Complete Quran Tafseer Al-Sadi — all 114 surahs (Arabic, 114 videos) |
| Tier Lists | `/apps/tier-lists/` | Science-ranked exercise tier-list video playlist (7 videos) |
| Canada Tax Maximizer | `/apps/tax/` | Ontario federal/provincial tax estimator with RRSP/TFSA strategy, deductions and refund optimization |
| TaskMaster | `/apps/todo/` | Full-screen task board: cards sized by time, colour fills while the timer runs, focus mode |
| Warmup | `/apps/warmup/` | Daily warmup and core workout video playlist (25 videos) |
| Wizard Duel | `/apps/wizard-duel/` | 2-player turn-based wizard battle game with monsters |
| theMITmonk Vault | `/apps/mitmonk/` | Searchable explorer for Sandeep Swadia's videos — filter by topic/year/value, AI concept summaries, in-page playback, and a paste-a-URL watchlist |
| Yaqeen Vault | `/apps/yaqeen/` | Searchable explorer for Yaqeen Institute lectures (Dr. Omar Suleiman) — seerah, spiritual growth, end-times signs & khutbahs with AI summaries, in-page playback, and a watchlist |
| Wealth Vault | `/apps/wealth/` | Searchable explorer for Codie Sanchez's videos — buying businesses, money mindset, wealth habits, sales & BigDeal interviews with AI summaries, in-page playback, and a watchlist |
| Habit Cards | `/apps/habit-cards/` | Spaced-repetition flashcard trainer for theMITmonk's nine micro-habits (attention, energy, happiness) with level tracking and a study streak; companion to the article The Smallest Lever |
| Habit Tracker | `/apps/habit-tracker/` | Full-screen day board of the same nine micro-habits: Attention, Energy and Happiness stand as three framed columns of three, one tap marks a habit done for today and a ring lights the box, the box fills bottom-up with how many of the last seven days are done, a flame counts the run, hovering a box enlarges it, and every habit carries its own hand-drawn symbol |
| The 3C Protocol | `/apps/learn-fast/` | Spaced-repetition flashcard trainer for Sandeep Swadia's 3C Protocol (Compress, Compile, Consolidate) with a taxonomy map and knowledge graph; based on theMITmonk's video How To Learn So Fast It's Almost Unfair |
| Systems Thinking | `/apps/systems-thinking/` | Spaced-repetition flashcard trainer for Sandeep Swadia's framework for systems thinking (Clear, Complicated, Complex, Chaotic, and the DART framework) with a taxonomy map and knowledge graph; based on theMITmonk's video How To Think SO CLEARLY People Assume You're A Genius |
| High-Performance Skills | `/apps/high-performance-skills/` | Spaced-repetition flashcard trainer for Sandeep Swadia's seven high-performance skills across three relationships (with yourself, with others, with reality) with a taxonomy map and knowledge graph; based on his video 7 Skills That Will Be Worth Twice As Much By 2030 |
| Quran 247 | `/apps/quran-247/` | Quran reader with a 604-page mushaf view and a verse-by-verse view — synchronized recitation, translation audio and tafseer audio, 20 reciters, 17 translations, 6 tafseer editions, auto-scroll follow-along, bookmarks and resume |
| Thinking Habits | `/apps/thinking-habits/` | Spaced-repetition flashcard trainer for Dr Justin Sung's nine habits for clearer thinking — the anatomy of confusion, five habits to stop and four to start — with a taxonomy map and knowledge graph; based on his video 9 Habits For Clearer Thinking (I Wish I Knew Sooner) |
| Memory Ladder | `/apps/memory-ladder/` | Spaced-repetition flashcard trainer for Dr Justin Sung's Memory Ladder — the six conditions for enduring memory and the three rungs (repetition, diverse retrieval, evaluation and synthesis) you choose between by asking how much a memory is worth, with a taxonomy map and knowledge graph |
| Ruku Hifz | `/apps/ruku-hifz/` | Quran memorization workspace that shows one ruku a page with the verse before it and the verse after it for continuity — seamless paging across surah boundaries, jump by surah or ruku number, blur-to-recall self-testing, boxing individual verses for a second pass, per-ayah recitation with repeat counts, a spaced review schedule with due queue, streak and activity heatmap, dark/light modes, and per-ruku progress across all 551 rukus |
| Life Track | `/apps/life-track/` | Full-screen board of four groups of seven — Life (Allah, Family, Profession, Independence, Social, Health, Finance), seven Suras, seven bodyweight exercises, seven adhkar — Life and the Suras take one tap while the exercises and adhkar fill over seven, every box carries its own symbol and doubles on hover, and the board resets at midnight |
| Zikr Tracker | `/apps/zikr-tracker/` | Full-screen board of the daily adhkar in five panels — Morning, Evening, After Salah, Before Sleep, and Safar for the road — one tap marks a dhikr done for today and a ring lights the box, the box fills bottom-up with how many of the last seven days are done, a seven-bar strip shows which days and a flame counts the run, hovering a box replaces its symbol with the du'a in Arabic, and the Safar panel is dashed and deliberately unscored so travel azkar never break a streak or hold back a perfect day |
| Ruku Reader | `/apps/ruku-reader/` | Browse the Quran by ruku — a grid of all 114 surahs, a popup listing every ruku in the surah you pick with its ayah range and status, and a full-page reader that sets the ruku in flowing Uthmani script with a bismillah where one belongs, seamless prev/next paging across surah boundaries over all 551 rukus, hide-to-recall modes for memorization that either blur every ayah or remove it outright, each opening in two clicks — the first few words as a cue, then the whole verse, then hidden again for another rep (h cycles, r reveals all), a small-type hook at the foot of the page carrying the opening words of the next ruku so the seam between rukus gets rehearsed too (n expands it to the full ayah), four switchable Arabic typefaces including Amiri Quran for Uthmani rendering (f cycles), a recitation player docked at the foot of the reader that plays the whole ruku end to end and repeats the whole thing 1, 2, 3, 5, 10 times or on an endless loop — nine reciters, 0.75×–1.5× speed, the recited ayah highlighted and scrolled to, and a Continue toggle that rolls on into the next ruku so you can recite straight through a run of them (space plays and pauses), adjustable Arabic text size, dark and light reading modes, and New / Reading / Done tracking that fills a progress rail on every surah card |
| Hair | `/apps/hair/` | A 12-week scalp and hair recovery tracker: Nizoral wash-day schedule with a Phase 1/2 toggle, an eight-item daily checklist for the serum, shampoo and gelatin-free supplements, a Mon-Sun adherence grid, an Amazon.ca order and reorder list with a status per product and saved links, and an itch and bumps scalp log with a trend chart |
| Solar | `/apps/solar/` | A family guide to home solar in Canada: power stations explained as hose, tank and pump with a runtime sandbox, panel types with a sun and winter-cold voltage simulator, MC4 and XT60i connectors with a series vs parallel wiring lab, a Costco, Amazon.ca, Canadian Tire and AliExpress buyer's guide with a bundle savings calculator, Ontario time-of-use peak-shaving savings, and a four-mission kids' quiz that remembers progress, a Measure It tab of Amazon.ca meters for power, voltage and current, 24 household appliances with start-up surges in the runtime sandbox, Ottawa winter and Ontario safety notes, and a light/dark toggle |
| Quran Map | `/apps/quran-map/` | A full-screen treemap of all 114 surahs, each tile sized by its ayah count and coloured by the juz it starts in (grouped-by-juz or continuous mushaf layout, right to left), with juz-chip highlighting and search that tolerates spelling variants (Yaseen / Ya-Sin, Arabic too); click a surah to read its full Uthmani text, bundled offline in data.json, on one zoomable page (buttons, Ctrl+wheel, pinch, +/−) where each of the 558 standard rukus has its own background colour, juz starts are marked inline, a ruku bar jumps around the surah, prev/next pages through surahs, clicking an ayah number copies a direct link (#s=18:10), and a Continue button reopens the last surah at the spot you left, and essential words are underlined with notes (gloss.json): click one for quran.com's word-by-word English, the Arabic meaning from التفسير الميسر, word form, context from تفسير السعدي and related ayahs (777 words across all 114 surahs; `w` toggles) |
| Siege Hands | `/apps/game-train/` | A left-hand and mouse muscle-memory trainer for tactical shooters: key drills, movement combos, a shooting range and a gunfight mode, with rebindable keys and saved progress. |
| AI Roadmap | `/apps/ai-map/` | A field guide to free AI learning resources matched by age band (9–12, 12–15, 16–22, adults) and level (no-code, hands-on, code-first): pick both to get a focused set of cards with a Next Step button, or open the full 4×3 matrix; dark mode and a print-ready guide |
| Robots Map | `/apps/robots-map/` | A field guide to free robotics and physical AI resources matched by age band (9–12, 12–15, 16–22, adults) and level (no-code simulators, hands-on builds, code-first control and robot learning): ordered cards with a details drawer each covering hardware, prerequisites and catches, a full overview table, dark mode and a print-ready guide |
| Calisthenics | `/apps/calist/` | A minimal bodyweight routine: full-body, upper-body, core and cardio sets with step-by-step form cues and target muscles per exercise, a rest timer, a daily check-in with a day streak, and a 30-day cardio schedule |
| Hifz Stations | `/apps/quran-mem/` | An Arabic visual wheel of ten Quran memorization habits from the Mauritanian Shinqiti mahadra tradition, grouped into before, during and after memorizing and weekly, each with a short reminder and one step to try tonight, plus four practice tools: a fading-board recitation drill, an Uthmani word breaker, a 7-day review planner and the «فمي بشوق» weekly hizb guide |


## Updating Content

All portfolio content lives in `conf/profile.json`. Edit that file to update:

- Personal info, summary, and stats (citations, patents, journals)
- Work experience and education
- Publications, patents, and patent applications
- Recent activities / highlights

Theme colours and display preferences are controlled by `conf/style.json`.

Each playlist app reads its own `data.json` in the same folder — update that file to add or remove videos.

## Tech Stack

- **HTML5** — semantic, no build step required
- **Tailwind CSS** (CDN) — utility-first styling
- **Vanilla JavaScript** — data loading, filtering, and interactivity
- **Google Fonts** — Inter (UI) and Amiri (Arabic text)
- **GitHub Pages** — hosting

## About Ibrahim AbuAlhaol

AI Technical Lead and System Architect at Dell Technologies (Ottawa, Canada). PhD in Electrical and Computer Engineering. Inventor with 42+ patents. Research focus areas: Agentic AI, intelligent edge systems, 5G/6G networks, and advanced cybersecurity. 1,000+ academic citations.

- Email: iabualhaol@gmail.com
- LinkedIn: [linkedin.com/in/abualhaol](https://linkedin.com/in/abualhaol/)
- Google Scholar: [scholar.google.com](https://scholar.google.com/citations?user=UougQ9UAAAAJ)
