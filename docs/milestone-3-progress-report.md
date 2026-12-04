# Milestone 3 Progress Note — My Song Journal

**Project:** Music That Scratches the Itch (*My Song Journal*)  
**Developer:** Sneza M. Drouin  
**Date:** December 3, 2026  
**Published Site:** https://mysticstorms.github.io/mtm6302-final-drou0091/  
**Local Check:** Verified via VS Code Live Server

## 1. Completed Interface Work & Status
* **Layout & Controls (`index.html`, `styles.css`):** Built the header banner with **Add a song** (`#add-song`) and **Clear Journal** (`#clear-all`) buttons, `#notice` feedback region, `.empty-state` / `.loading` containers, and the `#add-song-form` with labelled inputs for Song title, Artist name, and all 6 musical element options.
* **Sample Song Cards:** Built static preview cards in `.journal-entries` showing preset topic images (`assets/*.jpeg`), title, artist, topic badge, Delete button, and log textarea/button.
* **Responsive CSS:** Styled the dark theme with rounded cards and media queries (`1200px` down to `500px`) that stack the header, form, and cards into one column on narrow screens.
* **JavaScript Plan (`main.js`):** Organized into 7 labelled sections matching Milestone 2—constants (`STORAGE_KEY`, `ELEMENT_OPTIONS`), state variables, DOM selections, and commented stubs for F1–F5.
* **Implemented Interactions:** **None yet.** All interactive features (F1–F5, form toggle, validation, and `localStorage`) are planned stubs only and are not yet functional.

## 2. Changes from the Milestone 2 Plan
* **Flattened file paths:** Moved `styles.css` and `main.js` to the root and images to `assets/` (instead of `css/`, `js/`, `assets/images/`) to keep GitHub Pages paths simple.
* **Dark cards vs. off-white cards:** Used dark `#111827` cards with light borders instead of off-white cards for a unified dark palette. Flagged for client review.
* **Card log trigger:** Built card log controls as a `<textarea>` + `<button class="add-log">` rather than a nested `<form>`, so event delegation will listen for `click` instead of `submit`.

## 3. Remaining JavaScript Tasks (Build Order)
1. **Startup & Rendering (`initApp`, `renderJournal`, `showFeedback`):** Replace static cards with dynamic rendering from `songs[]`, toggle `.empty-state`, and update `#notice` with ARIA live attributes.
2. **Form Toggle & F1 (`toggleAddForm`, `handleAddSong`):** Hide form by default, validate trimmed inputs, show exact error/success messages, and push new song objects with unique IDs.
3. **Local Storage (`saveSongs`, `loadSongs`):** Persist `songs` under `mtm6302-music-journal-songs` with `try/catch` error handling on startup.
4. **Event Delegation (`attachEventListeners`):** Wire header/form listeners and delegated card clicks (`.remove-song`, `.add-log`, `.remove-log`).
5. **F2 (`handleRemoveSong`):** Confirm deletion, filter song by ID, re-render, and save.
6. **F3 & F4 (`handleAddLog`, `handleRemoveLog`):** Validate non-empty notes, append/remove log objects per song, re-render, and save.
7. **F5 (`handleClearJournal`):** Confirm clear, reset `songs = []`, call `localStorage.removeItem(STORAGE_KEY)`, and show `"Journal Cleared."` + empty state.
8. **Final Testing:** Run tests T1–T11 locally and on GitHub Pages before considering optional extras.

## 4. Inspection Checks & Known Issues
**Checks performed (local & published):** Tested wide (`1280px`) and narrow (`375px`) layouts, keyboard `Tab` order, form `<label>` associations, image loading, and DevTools Console.

**Known issues to fix:**
* **`main.js` syntax error:** Unclosed `/*` comment inside `handleClearJournal()` breaks script parsing—must be closed so the console loads cleanly.
* **HTML cleanup:** Add missing closing `</html>` and `.form-fields` `</div>`; fix stray quote in `#notice` (`Your log entry has been added."`); add `"Your song has been removed."`.
* **CSS fixes:** Remove `.montserrat-<uniquifier>` placeholder and invalid `flex-direction: grid;`; fix `.cards-image` typo to `.card-image` in `@media (max-width: 900px)`; scale `.card-title` larger on mobile per the brief.
* **Accessibility:** Add `<label>` / `aria-label` to `.log-input` textareas, add `:focus-visible` outlines, use descriptive image `alt` text, and fix heading order (`h1` → `h2`).
* **Asset check:** Confirm `assets/uniqueness.jpeg` exists before implementing F1.

## 5. Client Feedback, Questions & Decisions
* **Prior outreach:** Contacted client (Ashton McDonald) on Basecamp on Nov 20, 2026; client replied Nov 23, 2026.
* **Milestone 3 outreach:** I will be sharing the live preview (`https://mysticstorms.github.io/mtm6302-final-drou0091/`) after submmission. I will ask: (1) keep dark cards or switch back to off-white cards, and (2) confirm preset topic images and `"Delete"` vs. `"Remove Song"` button text.
* **Decision / Status:** [`Awaiting feedback.Expected to come within the next 48h`]