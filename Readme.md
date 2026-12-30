# 2027 A/L Tech Study Hub (BST | SFT | ICT)

2027 අගෝස්තු G.C.E. A/L Bio Systems Technology (BST, SFT, ICT) විභාගය වෙනුවෙන් පිළිවෙළට වෙන්කරපු class recordings, සම්පූර්ණ විෂය නිර්දේශය, past papers, සහ සතියක study schedule එක එකම තැනකින් track කරගන්න හදපු single-file web application (`2027_a_l_tech_study_hub_bst_sft_ict.html`) එක.

---

## Features

### 1. UI, Theme & Navigation
- **Dark & Light theme toggle** with subject-specific accent colors (SFT: Sky Blue, BST: Emerald Green, ICT: Violet).
- Sticky glassmorphism navigation bar with an animated sliding pill indicator (`Dashboard`, `SFT`, `BST`, `ICT`, `Papers`, `Schedule`), mobile edge-fade scroll indicators, plus quick **Focus Timer**, **Theme**, and **Settings** buttons.
- Google Fonts `Maname` Sinhala typography paired with `Inter`, with graceful offline fallback stack (`Nirmala UI`, `Iskoola Pota`, `Noto Sans Sinhala`).
- Responsive layout for desktop, tablet, and mobile.
- Single self-contained HTML file (no backend, no build step — double-click to run locally).
- Full keyboard shortcuts: `Esc` closes any modal/drawer, `/` focuses the active subject's search box.

### 2. Dashboard
- Overall completion progress ring with **3 metric modes**: `Videos` (entries), `Syllabus` (units), and `Weighted Periods` — plus **unique video file count** (`71 unique` across `82` unit entries).
- Configurable **Exam Countdown** targeting August 2027 A/L (editable exact start date in Settings).
- **Study Streak** tracker (current & best consecutive days).
- **Weekly Target** progress bar (Mon–Sun completions vs user-configurable goal).
- **Focus Sessions** counter tied to the built-in Pomodoro/Focus timer.
- Subject summary cards for **SFT**, **BST**, and **ICT** showing videos (entries & unique), syllabus units, and `🔴`/`🟡`/`🟢` counts.
- **Quick Wins** (3 single-video units: `SFT Unit 08`, `BST Unit 10`, `ICT Unit 12`) synced across all tabs.
- **Revision / Spaced Repetition Queue** surfacing `🔴` and `🟡` items with 1-click confidence upgrade (`🔴 → 🟡 → 🟢`) and jump-to-unit button.

### 3. Subject Tabs (`SFT`, `BST`, `ICT`)
- Sub-view toggle between **Recordings (Class Videos)** and **Full Syllabus (Units)**.
- Grounded syllabus data:
  - **SFT:** All 25 NIE syllabus units (600 periods) + 41 unit-sorted recording entries (30 unique files)
  - **BST:** All 19 Grade 12 & 13 syllabus units (incl. Unit 05 Water Quality & Units 15–19) + 20 unit-sorted recording entries
  - **ICT:** All 13 NIE syllabus units (457 periods) + 21 unit-sorted recording entries
- Recordings automatically grouped by **Unit**, with paired `sharedVideoId` tracking for SFT mixed-topic recordings (sharing URLs automatically between paired entries and preventing double-counting).
- SFT Unit 20 final day clearly relabeled as `Part A · Nov Rec` and `Part B · Jan Rec` with an optional duplicate-exclusion checkbox inside the item Details modal.
- Per-item controls:
  - Completion checkbox (with strike-through & green highlight)
  - 3-level confidence selector (`🔴 මොකුත්ම දන්නෑ`, `🟡 පොඩ්ඩක් දන්නවා`, `🟢 පුළුවන්`)
  - Inline note with **debounced auto-save** (`…` → `✓` indicator)
  - **Details modal (`🔗`)** for clickable **Video URL**, mixed-video **split start/end times**, clickable **`mm:ss` timestamp bookmarks** (jumps directly on YouTube URLs or copies timestamp), duplicate flag, and quick **Start Focus** action
  - **Edit (`✎`) / Delete (`✕`)** controls for user-added custom items
- Per-unit collapsible **Short Notes / Formula Sheet / PDF link** drawer (`📝 Notes`).
- Real-time search bar with clear (`×`) button, `/` shortcut, and filter chips (`All`, `Remaining`, `Done`, `Live`, `Recorded`, `🔴`, `🟡`, `🟢`).

### 4. Past Paper Tracker (`Papers`)
- Track **Year (2015–2026)** × **Subject (`SFT`, `BST`, `ICT`)** × **Paper Part (`MCQ`, `Structured`, `Essay`)** completion and marks (`0–100%`).
- Auto-calculated yearly averages and live inline **SVG score trend chart**.

### 5. Pomodoro / Focus Timer (`⏱`)
- Built-in presets (`25m`, `45m`, `60m`, `5m`, `10m`) plus custom minutes.
- Optionally linked to any specific recording lesson.
- Live countdown in the navbar and browser tab title, with a Web Audio API completion chime.

### 6. Editable Weekly Schedule (`Schedule`)
- Balanced 7-day plan mapped around Live Zoom classes (Mon BST, Wed–Thu SFT, Fri & Sun ICT) with Tue & Sat catch-up days.
- Toggle **Edit Schedule** to customize duration, class labels, backlog tasks, Free Day flag, and add/remove extra school or tuition slots — plus **Restore Default**.

### 7. Data Persistence, Settings & Optional Cloud Sync
- Auto-save in browser `localStorage` (remembers active tab, sub-view, ring mode, and theme).
- Timestamped **Export JSON** & **Import JSON** (with `Replace` or `Merge` mode in Settings).
- **Scoped Reset** modal (`Checkboxes only`, `SFT`, `BST`, `ICT`, `Past Papers`, or `All Data`) with quick Backup export button.
- Optional **Firebase Realtime Database REST Sync** in Settings (`Push` / `Pull`) using your own DB URL and optional auth token — zero hardcoded keys, works 100% offline when blank.

---

## Completed Checklist (from original roadmap)

- [x] Video Links & Direct Timestamps (with YouTube jump support)
- [x] Past Paper Tracker Tab (2015–2026 × Subject × Part + SVG trend chart)
- [x] Pomodoro / Focus Timer (with lesson link & completion chime)
- [x] Daily Streak & Weekly Target Progress
- [x] Revision / Spaced Repetition Queue (`🔴` / `🟡`)
- [x] Optional Cloud Sync (Firebase RTDB REST Push/Pull)
- [x] Editable Weekly Schedule (with extra tuition/school slots)
- [x] Edit / Delete Custom Items
- [x] Short Notes / Formula Sheet & PDF link per unit
- [x] Light / Dark Theme Toggle & Offline Sinhala Font Fallbacks
- [x] Complete BST Syllabus List (Unit 05 + Units 15–19 added)
- [x] SFT Unit 20 Part A / Part B relabeling & duplicate toggle
- [x] Mixed-video `sharedVideoId` deduplication & unique file counts
- [x] Dashboard Ring Metric Toggle (`Videos` / `Syllabus` / `Weighted Periods`)
- [x] Search clear (`×`) button & `/` keyboard shortcut
- [x] `Esc` modal closing, mobile nav scroll edge-fade & ARIA attributes
- [x] Remember active tab/sub-view in `localStorage`
- [x] Scoped Reset modal
- [x] Debounced note auto-save with inline status feedback
- [x] Configurable A/L exam start date in Settings

---

## How to Run Locally
1. Keep `2027_a_l_tech_study_hub_bst_sft_ict.html` anywhere on your computer or phone.
2. Double-click the file to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. All tracking, timers, past papers, schedules, and notes work completely offline in `localStorage`.
