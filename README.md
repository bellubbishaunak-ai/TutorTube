<div align="center">

<img src="assets/banner.svg" alt="TutorTube — YouTube-Style AI & ML Studio" width="100%" />

<br/>

[![Videos](https://img.shields.io/badge/Catalog-100%20oEmbed%20Verified-FF0033?style=flat-square&labelColor=0A0A0A)](#catalog-telemetry--topic-coverage)
[![Creators](https://img.shields.io/badge/Creators-41%20Channels-F3ACF0?style=flat-square&labelColor=0A0A0A)](#41-verified-creators-directory)
[![Topics](https://img.shields.io/badge/Topics-16%20Tracks-2370E8?style=flat-square&labelColor=0A0A0A)](#all-16-topic-tracks)
[![Runtime](https://img.shields.io/badge/Runtime-100.9%20Hours-22C98A?style=flat-square&labelColor=0A0A0A)](#duration--live-event-breakdown)
[![Views](https://img.shields.io/badge/Views-164.3M%2B-F1E58A?style=flat-square&labelColor=0A0A0A)](#top-12-most-viewed-lectures)
[![Notepad](https://img.shields.io/badge/Study%20Notepad-Side--by--Side%20%2B%20.md-22C98A?style=flat-square&labelColor=0A0A0A)](#3-side-by-side-study-notepad--no-noise-notes)
[![Auth](https://img.shields.io/badge/Auth-Supabase%20OAuth%20%2B%20Email-2370E8?style=flat-square&labelColor=0A0A0A)](#1-supabase-authentication-gate)
[![Author](https://img.shields.io/badge/Created%20By-Shaunak%20Bellubbi-FFFFFF?style=flat-square&labelColor=0A0A0A)](#website--author-info)

</div>

---

**TutorTube** is a focused, YouTube-inspired AI, Machine Learning & Engineering studio by **Shaunak Bellubbi**. Built around a sleek `#0F0F0F` / `#FF0033` theme, it pairs **100 verified lectures** (`100.9 hours`, `164.3M+` views, `41` creators) with **Supabase Auth**, **Express APIs**, **NO-NOISE NOTES**, and a **Side-by-Side Study Notepad** with `.md` export.

> **Repository**: [bellubbishaunak-ai/TutorTube](https://github.com/bellubbishaunak-ai/TutorTube) · **Hosting**: Render & Vercel Ready  
> **Created by**: **Shaunak Bellubbi** · `bellubbishaunak@gmail.com`

---

## Core Platform Pillars

<img src="assets/features-matrix.svg" alt="TutorTube Core Platform Pillars" width="100%" />

| Pillar | Capability | Key Files | Scope |
| :--- | :--- | :--- | :--- |
| `01 · Catalog` | Curated AI & ML catalog across 16 tracks | `data/videos.json`, `scripts/fetch-videos.js` | `100` videos · `41` channels · `100.9h` |
| `02 · Notepad` | Floating Study Popup + `NO-NOISE NOTES` | `public/index.html`, `public/app.js` | Opens on click (`n`), snippets, `.md` export |
| `03 · Supabase` | Google OAuth & Email session gate | `public/login.html`, `public/auth.js`, `public/supabase-client.js` | Auto-refresh JWT · publishable key only |
| `04 · Express` | Topic, search, sort & pagination backend | `server.js`, `index.js`, `package.json` | `/api/videos`, `/api/topics`, `/api/health` |

---

## System Architecture & Features

<img src="assets/architecture.svg" alt="TutorTube Architecture Diagram" width="100%" />

### 1. Supabase Authentication Gate
Session check via `window.tutorSupabase.auth.getSession()`, supporting **Google OAuth**, **Email Sign-in / Sign-up**, and **Password Reset**, plus a header user badge and sign-out button.

### 2. YouTube-Style Dark & Light Studio
- **Original Theme + Polish**: `#0F0F0F` dark & `#FFFFFF` light modes, `#FF0033` accents, frosted `60px` header, circular avatars (`✓`), `✎ NOTE` badges, and progress bars (`55%` / `100%`).
- **Views**: `Home`, `Subscriptions`, `Live`, `Trending`, `Latest`, `History`, `Watch Later`, `Liked`, `Completed`, and `My Notes`.

### 3. Side-by-Side Study Notepad & NO-NOISE NOTES
Clicking any video opens `youtube-nocookie.com` and pops open the floating **Study Notepad** with quick snippets (`+ Key Point`, `★ Formula`, `⚠ Gotcha`, `✓ Action`), two-way sync with `NO-NOISE NOTES`, clipboard Copy, and **Export `.md`**.

### 4. Keyboard Shortcuts & `localStorage` Keys

| Shortcut | Action | | Key | Purpose |
| :---: | :--- | :---: | :--- | :--- |
| `/` | Focus search | | `tutortube_notes` | Per-video & scratchpad notes |
| `n` / `N` | Toggle Study Notepad | | `tutortube_history` | Watch history (up to 150) |
| `t` / `T` | Toggle Theater Mode | | `tutortube_watchlater` | Watch Later queue |
| `Esc` | Minimize notepad / close player | | `tutortube_liked` / `completed` / `theme` | Likes, completion & theme |

---

## Catalog Telemetry & Topic Coverage

<img src="assets/topic-map.svg" alt="TutorTube Topic & Duration Telemetry" width="100%" />

### All 16 Topic Tracks

| # | Topic ID | Track | Videos |
| :---: | :--- | :--- | :---: |
| `00` | `all` | 🔥 **All** | `100` |
| `01` | `llm` | 🧠 **Large Language Models** | `44` |
| `02` | `agents` | 🤖 **AI Agents** | `20` |
| `03` | `deep-learning` | 🔬 **Deep Learning** | `48` |
| `04` | `machine-learning` | 📊 **Machine Learning** | `16` |
| `05` | `computer-vision` | 👁️ **Computer Vision** | `12` |
| `06` | `nlp` | 💬 **NLP** | `7` |
| `07` | `reinforcement-learning` | 🎮 **Reinforcement Learning** | `8` |
| `08` | `data-science` | 📈 **Data Science** | `8` |
| `09` | `generative-ai` | 🎨 **Generative AI** | `11` |
| `10` | `robotics` | 🦾 **Robotics** | `10` |
| `11` | `mlops` | ⚙️ **MLOps** | `14` |
| `12` | `research` | 📄 **Research Papers** | `31` |
| `13` | `tutorials` | 🎓 **Tutorials** | `45` |
| `14` | `interviews` | 🎙️ **Interviews & Podcasts** | `12` |
| `15` | `startups` | 🚀 **AI Startups** | `12` |


### Duration & Live Event Breakdown

| Bucket | Videos | Share |
| :--- | :---: | :---: |
| **Short (`< 15m`)** | `17` | `17%` |
| **Medium (`15–60m`)** | `57` | `57%` |
| **Long (`1h+`)** | `26` | `26%` |
| **Live Keynotes** | `2` | `2%` |

---

## Top 12 Most-Viewed Lectures

| Rank | Title | Creator | Duration | Views | Watch |
| :---: | :--- | :--- | :---: | :---: | :---: |
| `01` | **But what is a neural network? \\| Deep learning chapter 1** | 3Blue1Brown | `19:00` | `18.0M` | [YouTube](https://www.youtube.com/watch?v=aircAruvnKk) |
| `02` | **Gradient descent, how neural networks learn \\| Deep Learning Chapter 2** | 3Blue1Brown | `21:00` | `9.5M` | [YouTube](https://www.youtube.com/watch?v=IHZwWFHWa-w) |
| `03` | **NVIDIA GTC Live 2026 Keynote Pregame** `LIVE` | NVIDIA | `3:00:00` | `9.2M` | [YouTube](https://www.youtube.com/watch?v=RTmSrIFZanc) |
| `04` | **Let's build GPT: from scratch, in code, spelled out.** | Andrej Karpathy | `2:00:00` | `8.5M` | [YouTube](https://www.youtube.com/watch?v=kCc8FmEb1nY) |
| `05` | **Let's reproduce GPT-2 (124M)** | Andrej Karpathy | `1:15:00` | `7.8M` | [YouTube](https://www.youtube.com/watch?v=l8pRSuU81PU) |
| `06` | **Deep Dive into LLMs like ChatGPT** | Andrej Karpathy | `1:50:00` | `7.8M` | [YouTube](https://www.youtube.com/watch?v=7xTGNNLPyMI) |
| `07` | **NVIDIA GTC Keynote 2026** `LIVE` | NVIDIA | `1:55:00` | `7.6M` | [YouTube](https://www.youtube.com/watch?v=jw_o0xr8MWU) |
| `08` | **Demis Hassabis: DeepMind - AI, Superintelligence & the Future of Humanity \\| Lex Fridman Podcast #299** | Lex Fridman | `2:30:00` | `5.2M` | [YouTube](https://www.youtube.com/watch?v=Gfr50f6ZBvo) |
| `09` | **Backpropagation calculus \\| Deep Learning Chapter 4** | 3Blue1Brown | `10:21` | `4.4M` | [YouTube](https://www.youtube.com/watch?v=tIeHLnjs5U8) |
| `10` | **Lecture 1 \\| Machine Learning (Stanford)** | Stanford | `1:30:00` | `4.2M` | [YouTube](https://www.youtube.com/watch?v=UzxYlbK2c7E) |
| `11` | **Recurrent Neural Network Writes Sentences About Images \\| Two Minute Papers #23** | Two Minute Papers | `1:30:00` | `3.8M` | [YouTube](https://www.youtube.com/watch?v=e-WB4lfg30M) |
| `12` | **Neural Network In 5 Minutes \\| What Is A Neural Network? \\| How Neural Networks Work \\| Simplilearn** | Simplilearn | `11:00` | `3.8M` | [YouTube](https://www.youtube.com/watch?v=bfmFfD2RIcg) |


---

## 41 Verified Creators Directory

| Videos | Channels |
| :---: | :--- |
| **10** | `3Blue1Brown` |
| **9** | `Andrej Karpathy` |
| **6** | `freeCodeCamp.org`, `Google DeepMind`, `StatQuest with Josh Starmer`, `Y Combinator` |
| **5** | `Hugging Face`, `Lex Fridman` |
| **3** | `IBM Technology`, `LangChain`, `Roboflow`, `Two Minute Papers`, `Yannic Kilcher` |
| **2** | `Accel`, `Alexander Amini`, `NVIDIA`, `YC Root Access` |
| **1** | `AI Engineer`, `Aishwarya Srinivasan`, `Boston Dynamics`, `Center for Humane Technology`, `CNET Highlights`, `Eye on AI`, `Fireship`, `Google`, `Graphics in 5 Minutes`, `Harish Neel \\| AI`, `KodeKloud`, `Machine Learning Street Talk`, `Microsoft Developer`, `Nikodem Bartnik`, `Preserve Knowledge`, `Programming with Mosh`, `PyCon 2016`, `Shamrock Academic Studio`, `Simons Institute for the Theory of Computing`, `Simplilearn`, `Stanford`, `Stanford University School of Engineering`, `Streamlit`, `Vox` |


---

## Express API & Website Info

| Endpoint | Description |
| :--- | :--- |
| `GET /api/health` | Render uptime probe ({ status: ok, application: TutorTube }) |
| `GET /api/videos` | Filter & sort via topic, sort (relevance/views/date/duration), search, page, limit |
| `GET /api/topics` | Returns all 16 topic definitions |

| Field | Details |
| :--- | :--- |
| **Created By** | **Shaunak Bellubbi** (`bellubbishaunak@gmail.com`) |
| **GitHub** | https://github.com/bellubbishaunak-ai/TutorTube |
| **Quick Start** | `npm install && npm start` (opens `http://localhost:3000`) |
| **Render** | Build: `npm install` · Start: `npm start` · Health: `/api/health` |

<div align="center"><strong>Created by Shaunak Bellubbi</strong> · TutorTube · MIT License</div>
