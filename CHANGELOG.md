# Changelog

All notable changes to ProjectFlow are documented here. This project doesn't use semantic versioning; entries are grouped by date.

## 2026-12-04 (Desktop: fix a real app-crashing qtconsole bug and a Terminal-tab tiny-text rendering bug, both found after a NixOS channel upgrade)

### Fixed
- **The app crashed almost instantly when switching to/from the embedded Jupyter qtconsole Terminal tab.** Root cause: every UI rebuild (project switch, viewer-tab switch, edit-mode toggle — anything that reruns `init_ui()`) used to spin up a brand-new in-process IPython kernel and `RichJupyterWidget` from scratch, leaving the previous rebuild's kernel running with no way to cancel its already-scheduled async reply delivery — which could then fire into the just-destroyed old widget, raising `RuntimeError: wrapped C/C++ object of type QTextEdit has been deleted` inside a Qt callback (fatal, not a catchable Python exception). Fixed by making the qtconsole widget/kernel persistent for the app's whole lifetime — the same "create once, detach-and-reuse every rebuild" pattern already used for every other long-lived `QWebEngineView` in this app — which also fixes a real, independent resource leak (a full kernel used to be abandoned on every rebuild).
- **The embedded Terminal tab (ttyd/xterm.js) rendered text far too small and oddly letter-spaced**, specific to machines where the display scale isn't exactly 100%. Root cause: a real Blink/Chromium regression (already fixed upstream, just not yet in the Chromium build this app's Qt bundles) silently rejects a canvas font string with a leading space — which is exactly what xterm.js's own font-string template produces for a plain, non-italic shell prompt — falling back to a tiny default font regardless of what size was actually requested. Fixed by injecting a small script into the Terminal tab's page that trims the font string before Chromium's parser ever sees it (the same workaround VS Code shipped for this identical regression). A new **Terminal Font Scale** setting (Settings → Applications, 50–300%) was added along the way as a general compensating knob; it only applies to newly-spawned terminal tabs, now noted directly under the setting. (Desktop: per-project "File Tabs" — promote Work Folder/Documents folder to their own Launcher Tab Bar tabs; merged Docs/Resources tab relabeled; mnemonic-escaping fix. Mobile: To-Do offline queueing; "+" FAB generalized into a project-wide add action)

### Added
- **Per-project "File Tabs"** (`file_tabs`, Project Settings viewer → "File Tabs" checkboxes): promotes the generic Focus-layout "Files" tab into up to two dedicated fixed-root tabs instead — **Work Files** (this project's Work Folder) and **Docs Folder** (this project's own Documents folder) — alongside the existing promoted-category tab. Enabling either replaces the generic Files tab entirely for this project; switching into one always jumps straight to that root, then allows free navigation from there via the same Quick File Browser Panel widget the generic tab already uses. Reuses the Files icon (no new asset). Gated by the same global Settings → Features "Files" checkbox as the generic tab. The Default Launcher Tab dropdown and the pin-as-default button both pick up the new tabs automatically with proper labels.
- **Mobile: "+" FAB generalized into a project-wide add action** (`QuickAdd.svelte`, new): now shows on all three bottom-nav tabs (not just To-Dos) and opens a mode-picker (Link / Note / To-Do) → project grid → one content field, reusing `addLinkToProject`/`addTextToProjectNote`/`addTodoTask` directly. Replaces the old behavior of just scrolling to and focusing the To-Dos tab's inline Add Task input — that plumbing (`focusAddTaskSignal`/`requestFocusAddTask`) is removed entirely now that the FAB's job changed and it was the only caller. The Cancel/Add row is a fixed footer rather than living inside the scrollable content, so it's never below a filled-in textarea/project grid requiring a scroll to reach; each mode's hint text sits directly above the project grid it refers to, phrased as "\<action\>, or choose:".

### Fixed
- **The merged Docs/Resources tab was always labeled plain "Docs,"** which read ambiguously once the new "Docs Folder" file tab existed right next to it. Now labeled **"Docs & Resources"** whenever the two are actually merged into one tab (via the per-project "Always combine" override or the older global hide-one-checkbox case) — accurate either way, and no longer confusable with "Docs Folder."
- **The "&" in "Docs & Resources" was silently disappearing from the tab button** (rendering as "Docs Resources" with an underlined "R") — root-caused via an actual rendered-pixmap comparison to Qt's mnemonic handling: `QPushButton.setText()` treats a bare "&" as an accelerator marker and swallows it, while the same label string renders "&" literally everywhere else it's reused (the Default Launcher Tab dropdown, the pin-button tooltip). Fixed by escaping to "&&" at the one call site that actually needs it, left unescaped everywhere else.
- **Mobile: adding/toggling/renaming a to-do while offline showed a raw network error** (e.g. `UnknownHostException: Unable to resolve host...`) and the edit was simply lost — the one write path in the app that never checked for an offline-ish failure. Now classified the same way every other write path already is: a real error still surfaces as before; an offline-ish failure queues into the existing link/note retry-queue mechanism (`pendingQueue`/`flushQueue()`, extended with a third `'todo'` type) and shows "Queued — will sync when back online," replaying correctly once connectivity returns.

## 2026-12-01 (Desktop: per-project Docs/Resources combine override + promoted-category launcher tab; yellow-folder-icon and launcher text-size fixes)

### Added
- **Per-project Docs/Resources combine override** (`docs_resources_mode`, Project Settings viewer → "Docs/Resources Tabs"): the Focus-layout Launcher Tab Bar's existing global Settings → Features checkboxes still set the machine-wide default for whether Docs and Resources are separate tabs or merged into one, but a project can now override that outright (Follow global default / Always combine / Always separate) — the project's own choice always wins, same precedence as `browser_new_tab`/`terminal`.
- **Promoted-category launcher tab** (`promoted_category`, Project Settings viewer → "Promoted Category Tab", Focus layout only): gives one real category its own dedicated tab in the Launcher Tab Bar, rendered through the exact same category-editing path Resources already uses (full add/rename/delete/drag-reorder), and removed from the Resources bucket while promoted so it's never listed twice. Capped at one per project (a scalar setting). Mutually exclusive with a category's `docs_categories` ("pooled into Docs") flag — promoting a category clears the other, and vice versa. Kept in sync automatically on rename; cleared automatically on delete; a stale reference (e.g. hand-edited JSON) is treated as unset rather than rendering a broken tab. Text-only tab label (no icon asset) showing the category's own name.

### Fixed
- **Tagged Files launcher items rendered at the app's larger default Qt font instead of matching every other launcher button** — now sets `font-size` explicitly, same as Project Documents/Claude Sessions items were already fixed to do.
- **Yellow/manila folder emoji in two more UI spots** this app otherwise avoids everywhere else: the "Use Documents Folder" button in Project Settings (now the app's own blue SVG folder icon) and the category right-click menu's "Move to Resources" action (same fix); a Settings → Themes color-picker row label also dropped its decorative 📁 for consistency.
- **Pre-existing asymmetry found while building the promoted-category tab**: saving a new "Default Launcher Tab" from the Project Settings form updated the *viewer* default immediately but only applied the *launcher tab* default on the next real project switch/reload. Now applies immediately, matching the viewer field's own behavior.
- **A latent drag-and-drop bug that would have surfaced with the new promoted tab**: `_reorder_tab_button()` used a static, fixed 4-id list as its own ordering reference regardless of which launcher tabs actually exist for the current project, which would have silently dropped a promoted tab out of the saved global tab order every time a *different* tab was dragged. Now uses the live, per-project-aware id list instead.

## 2026-11-30 (Desktop: new automatic "Claude Sessions" launcher category; Project Documents polish)

### Added
- **"Claude Sessions" dynamic launcher category**: if a project's Docs folder and/or Work Folder contains a `CLAUDE.md` (case-insensitive) and/or a `claude--resume-*` script, a one-click launcher ("Claude (Docs Folder)" / "Claude (Work Folder)") now appears automatically — same "computed fresh from disk every render, never persisted" model as the existing AI/Project Documents/Tagged Files categories (Standard layout always; Focus layout's Resources tab only). Clicking it opens/reuses a Terminal viewer tab rooted at that folder and runs `claude`, or `bash <script>` verbatim if a `claude--resume-*` file is present (deliberately run as-is rather than parsed for a session ID, so `--resume`/`--continue`/extra flags/env in the script just work, and a script added later is picked up on the next click). New `claude_session` app type: routed through the same ttyd paste-and-submit mechanism as `alias`/`run`, with the same "$_" open-in-external-terminal icon and external-terminal/qtconsole fallback, gated by the shared-project trust confirmation like every other command-executing type. New bundled icon `assets/icons/claude.svg` (a plain geometric glyph, not Anthropic's actual logo) and `icon_preferences.json` entry. Own header color override (`claude_session_header_color`, Settings → Themes) and own 👁 hide-list, folded into the existing "N hidden — Manage" dialog.
- **Per-extension icons for a handful of common file types** (`icon_preferences.json`): `.csv`, `.pdf`, `.json`, `.html`/`.htm`, `.png`/`.jpg`/`.jpeg`/`.gif`, `.log`, `.zip` — previously only `.md` had its own icon, so every other file type (in a real launcher item or the Project Documents category) fell back to the generic ⚙️ "default app" icon.
- **"↗ Open externally" button on Project Documents items**: bypasses Focus layout's internal-viewer routing (`force_external=True`) so a `.md`/`.pdf`/image always opens in its real OS default app on demand, without changing what the main click does — same affordance as the "$_" button on `alias`/`run`/`claude_session` items, just generic rather than terminal-specific.

### Fixed
- **Project Documents items showed a one-size-fits-all 📄 icon regardless of file type** (e.g. a `.csv` and a `.md` in the same folder looked identical) — now resolved through the same `_icon_key_for_app()`/`APP_INFO` per-extension lookup real launcher items already use, so adding an icon for a new extension in Settings → Icon Preferences needs no code change.
- **Project Documents and Claude Sessions item buttons rendered at the app's larger default Qt font size instead of matching regular launcher items** — both now set `font-size: {self._ui_font_size()}px` explicitly, same as every other launcher button.
- **Project Documents, Tagged Files, and Claude Sessions all rendered their item list on a visibly different, tinted `QGroupBox` background** (`bg_purple_light`) instead of the plain `bg_group` every real category's own group box uses — most noticeable in "modern" theme, where the mismatched box's small fixed corner radius clashed against the larger rounded item buttons inside it. All three now use `bg_group`, matching real categories exactly.

## 2026-11-25 (Desktop: new "All Projects" cross-project recently-added resources viewer; "All To-Dos" renamed to "To-Dos"; Docs/Documentation naming corrected)

### Added
- **"All Projects" viewer tab** (`column2_mode == "allresources"`, positioned right after To-Dos): a cross-project "what's new" glance — the newest documentation/resource launcher items across every known project, up to 5 per project, newest first. Click an item to open it directly; click a project's name to switch to that project (landing on whatever viewer that project's own state already points to, not a forced tab — there's no single "the" destination for Docs/Resources the way To-Do has one). Modeled directly on the To-Dos aggregator's own architecture (plain rebuild-on-demand native-widget tree, no file watcher), hideable via Settings → Features → Viewer Tabs, excluded from the per-project Default Viewer dropdown for the same reason To-Dos already is (content doesn't depend on which project is current).
  - **New per-item `added_at` field**: an optional 4th array element on a launcher item (an ISO datetime string), stamped at genuine creation time — every in-app "add a launcher" path, Kickstart, the two Folder-browser "add to an arbitrary other project" dialogs, and both Dolphin service-menu scripts. Editing an existing item preserves it rather than bumping or dropping it. Items that predate this feature, or were never re-saved since, simply have nothing to rank by and don't appear — no backdating, no guessed dates.
  - Deliberately excludes any command-executing launcher type (alias/run/terminal/npm/ssh/rsync/etc.) and the dynamic AI/Project Documents/Tagged Files categories (the latter for a real performance reason — it shells out to `baloosearch6` per project, and the former two can never carry `added_at` in the first place since they're computed fresh from disk every render, never persisted).
  - Fixed two pre-existing strict-tuple-unpacking sites (`build_main_content()`'s item renderer, `open_all_in_group()`) that would have raised `ValueError` the moment any item anywhere carried this new 4th element.
  - New icon assets: `assets/tab-icons/allresources.{svg,png}`.
- **Ctrl+Q quits the window** — a plain global shortcut alongside the existing F11/Ctrl+F11/Ctrl+E/Ctrl+S ones, bound to `self.close()` (not `QApplication.quit()`) so it still goes through the existing `closeEvent()` guard: confirming discarding unsaved Code Editor changes, flushing any pending Muya autosave, and stopping every open terminal tab's ttyd subprocess.

### Changed
- **"All To-Dos" renamed to "To-Dos"** in the viewer tab row, the Settings → Features checklist, and the Help viewer — now reads clearly alongside the per-project "To-Do" tab (To-Do / To-Dos) rather than echoing "All" twice once "All Projects" exists alongside it. Purely a label change: the internal mode id (`alltodo`) and every settings key are unchanged, so existing tab-order/hidden-tab preferences carry over with no migration.
- **Docs/Documentation naming corrected in `CLAUDE.md`** to match what the code actually does: the real category the app creates and files things into is literally named **"Docs"**; "Documentation" is only ever recognized as a legacy name on a project that already has one from before, never created going forward. Documentation-only fix — no code or stored-data behavior changed, so nothing about existing projects is affected either way.

## 2026-11-19 (Mobile: "To-Dos" tab, project nav drawer, Material 3 visual redesign; Desktop: Work Folder rename + combined Documents option)

### Added
- **Mobile "To-Dos" tab**: a new bottom-nav tab bringing desktop's per-project `todo.md` checklist feature to mobile, aggregated across every known project (not just the active one) rather than mirroring desktop's "This project"/"All projects" scope toggle — a deliberate mobile simplification. The current project's group always appears first (even with zero tasks, as the implicit target for the Add Task row); every other project with at least one currently-visible task follows, collapsed behind a "Show Others" toggle. Tap a task's circle to toggle done/not-done, tap its text to rename inline, or add a new task to the current project or any other project via a picker — all writing directly to that project's `documents/<slug>/todo.md` over WebDAV (`loadTodo`/`saveTodo` in `lib/webdav.js`, pure parsing/mutation in the new `lib/todoParser.js`, using the exact same `- [ ]`/`- [x]` line regex as desktop's own parser so a file edited from either app stays byte-for-byte compatible). "Include completed" toggle reveals already-done tasks (struck through) instead of having them vanish the instant they're checked. A floating "+" action button (visible only on this tab) scrolls to and focuses the Add Task input.
  - Fetches every project's `todo.md` through a small 6-worker concurrent pool (not fully sequential — too slow across 50+ projects — nor unbounded-parallel — too many simultaneous requests against the WebDAV bridge), with each project's group appearing as soon as its own fetch resolves rather than waiting for the whole pass. A generation-token guard discards results from an abandoned in-flight load if the user switches projects again before it finishes.
  - Falls back to a cached offline copy per project (`cacheTodo`/`getCachedTodo` in `lib/cache.js`, same envelope pattern as notes/project caching) on a network failure that looks offline-ish; a genuine error still surfaces normally. Included in "📦 Cache all projects now" (Settings → Advanced) alongside each project's config/notes.
- **Project nav drawer** (`NavDrawer.svelte`): replaces the old always-visible horizontal project-chip bar and the separate "≡" full-screen `ProjectPicker` modal with a single left-edge slide-out drawer (Pinned & Recent, then All Projects alphabetically, with inline pin/unpin), opened via a hamburger button in the new bottom nav bar. `ProjectPicker.svelte` removed as dead code.
- **Bottom nav redesign**: a Material-3-style nav bar (Resources / Notes / To-Dos, plus hamburger and settings trigger buttons) replaces the old project-chip header + tab-bar-with-icon-buttons split, consolidating project switching, tab switching, and the settings/paste entry points into one consistent bottom bar.
- **Material 3 visual pass across every mobile component**: a new `--m3-*`/`--elevation-*`/`--radius-*` CSS variable tier in `App.svelte` (both themes), consumed by `Launchers`, `Notes`, `PasteText`, `Settings`, `SettingsForm`, `ShareTarget`, `QrScanner`, `NavDrawer`, and `Todos` — pill-shaped buttons/chips, soft elevation shadows on cards, rounded "Material-ish" containers. A new shared `Icon.svelte` component inline-injects vendored SVGs (`src/assets/icons/*.svg`) by name so stroke/fill can inherit `currentColor` from CSS (unlike an `<img src="...svg">`, which can't theme this way) — replacing essentially every emoji glyph (✕, 📎, 👁, 🙈, ⬇, ＋, 📡, 📤, 📦, ↗, etc.) across the app with a themed, consistent icon set.

### Changed
- `webdav.js`'s three documents-folder functions (`uploadDocumentToProject`, `listProjectDocuments`, and the two new `loadTodo`/`saveTodo`) now share one `documentsRef()` helper for resolving a project's `documents/<slug>/` URL + relative path, rather than three copies of the same root/docsRoot/relPath construction.

### Fixed (Desktop)
- **Project Settings "Folder Start Path" renamed to "Work Folder"**, matching the Folder browser's own long-established "Work Folder" shortcut label for this exact same pinned `folder_path` — the field previously named the mechanism (where browsing starts) rather than the vocabulary already used everywhere else for it. A new description underneath explains the distinction from the Documents folder and where uploaded files actually end up (the automatic "Project Documents" category). Updated throughout the Help tabs and this file's own cross-references; underlying `folder_path`/`config_folder_path` key unchanged.

### Added (Desktop)
- **"📁 Use Documents Folder" button** (Project Settings → Work Folder): for a project that's really just a pile of documents with no separate working files, points Work Folder at the exact same place as the project's own `documents/<project-name>/` folder instead of leaving it unset or pointed elsewhere. The Folder browser's shortcuts row detects when the two are pinned to the identical path and collapses the normally-separate "Work Folder" and "Documents" buttons into a single "Work/Documents Folder" button rather than showing the same path twice.

## 2026-11-17 (Desktop: new "All To-Dos" aggregated viewer tab)

### Added
- **"All To-Dos" viewer tab** — a new, always-available viewer tab (hideable via Settings → Features → Viewer Tabs, like every other viewer) showing outstanding tasks across every known project, not just the current one. Promotes the project mega-menu's existing read-only "Tasks" column to a full, interactive main-screen view: a checkbox to mark a task done, click-to-rename any task's text inline, and an "Add Task" row that can add a task to the current project or any other known project — including one that's never used Docs/To-Do before (its documents folder/todo.md is created on the spot).
  - Task rows are styled as rounded pills matching the real per-project To-Do tab's own look (grey circle checkbox, green checkmark when done, strikethrough dimmed text) rather than a plain default checkbox list.
  - Each project's group has a header with the project's name (click to switch to it and land on its own To-Do tab) and an "open in new window" button — a bundled icon, not a Unicode glyph, after two different glyphs were tried and confirmed rendering as mangled tofu in this app's bundled font.
  - **"This project" / "All projects"** toggle narrows the view to just the currently open project.
  - **"Include completed" / "To-do only"** toggle reveals already-completed tasks (struck through, green checkmark) instead of having them vanish the instant they're checked off — guards against an accidental click. Both toggles are machine-wide settings and label themselves by the action a click performs, not the current state.
  - New icon assets: `assets/tab-icons/alltodo.{svg,png}`, `assets/icons/open-new-window-{light,dark}.png`, `assets/icons/checkmark-white.png`.

### Changed
- `_get_project_pending_tasks()` gained an optional `with_line_index` parameter and is now a thin wrapper over a new `_get_project_todo_items()` (which can also include completed tasks) — the mega-menu's own Tasks column is unaffected.

## 2026-11-15 (Mobile: automatic "Project Documents" section; All Projects picker polish)

### Added
- **"Project Documents" launcher section**: mirrors desktop's own automatic category (added 2026-11-13) — any top-level file sitting directly in a project's `documents/<slug>/` folder that isn't already a real launcher item now shows up on mobile too, via a plain WebDAV directory listing (`listProjectDocuments()` in `lib/webdav.js`) against the configured Documents folder. Previously these files were desktop-only, since desktop computes this list from the local filesystem and never writes it into the project's JSON. Requires `documents_subfolder` to already be resolved on the project (desktop sets this the first time its own Documents feature is used) and a Documents folder configured in Settings → Advanced — silently shows nothing otherwise, matching desktop's own "absent until actually used" behavior.

### Fixed
- **All Projects picker**: row spacing was tight enough that descenders (g/q/j) looked clipped against the row below. Tightened the grid gap slightly and rebalanced each row's vertical padding so text sits properly centered.

## 2026-11-14 (Desktop: customizable category header colors; hamburger menu icon visibility fix; Project Documents polish)

### Added
- **Custom colors for the "📁 Project Documents" and "🏷️ Tagged Files" category
  headers** (Settings → Themes tab → "Category Header Colors"): a swatch + "↺" reset
  per row. Absent (the default) means the header keeps following the active theme's
  own color; resetting clears the override entirely rather than freezing in today's
  computed color, so it keeps tracking theme/light-dark switches automatically until
  you pick an explicit override again.

### Fixed
- **Hamburger (☰) project mega-menu icon going dark/invisible on hover and while the
  popup is open**: the button can stay visually "pressed" for the whole time a menu
  opened synchronously from its own `clicked` handler is showing (a known Qt quirk —
  `clicked` fires on mouse-release, but the "released" repaint never gets a chance to
  run first), and several styles darken a pressed icon for that whole duration. Fixed
  with three layered measures: explicitly clearing the pressed visual before the popup
  opens, supplying a guaranteed-visible mid-grey icon variant for the modes a style
  might request while "down," and — since plain hover showed the same symptom with no
  click involved — an explicit hover-icon swap that no longer depends on the active
  style's own icon-mode behavior at all.
- **Project Documents / Tagged Files headers now match every other category header's
  rounded corners** — previously hardcoded to a flat 5px radius regardless of theme,
  visibly mismatched against the "modern" theme's larger rounded corners elsewhere.

### Changed
- **Project Documents category icon**: replaced a 📁 emoji with the same icon the
  Launcher Tab Bar's "Files" tab button uses, matching this app's standing convention
  of never using 📁/📂 emoji glyphs for folder-related UI.

## 2026-11-13 (Desktop: automatic "Project Documents" section; Refresh/Live View extended to the Code Editor, To-Do, and the general webview — and repositioned to the top everywhere)

### Added
- **"📁 Project Documents" launcher section**: any file dropped directly into a project's
  own `documents/<slug>/` folder (e.g. via Nextcloud sync) that isn't already a real
  launcher item anywhere in the project now appears automatically as a launcher, the
  moment the project is opened — no manual "Add Launcher" step needed. Live/dynamic and
  never written to the project's config, following the same model as the existing
  automatic "AI" category: computed fresh on every render, absent entirely for a project
  that's never used the Documents folder. Scans only the top level (no subfolders);
  skips dotfiles, symlinks, and `todo.md` (the To-Do viewer's own file, not a dropped-in
  document). Each item opens via the normal default-type routing (`.md` → Notes editor,
  `.pdf` → PDF viewer, images → image viewer, etc.). Has its own 👁 hide toggle in edit
  mode (personal, machine-local — never written to the project file), sharing the AI
  category's existing "N hidden — Manage" dialog.
- **Live View added to the Code Editor**: files like a pastebin-style `.txt` dropped
  into a synced folder default into the Code Editor rather than the Notes/Muya editor,
  so they never had access to Muya's own Live View until now. Watches the open file on
  disk and reloads it on external change — unlike Muya's "external content always wins,"
  a pending reload is skipped (not applied) while the tab has unsaved edits, rather than
  silently discarding them, matching this editor's existing no-autosave philosophy.
- **Refresh button added to the Code Editor**, undo-preserving (unlike a full reload):
  a new shared bridge function, `window.__refreshCodeEditorContent()`, implemented
  natively per backend — a single CodeMirror 6 transaction, or Monaco's `executeEdits()`
  — so existing undo history survives a refresh instead of being wiped the way a full
  `__initCodeEditor()` reinit would.
- **Refresh + Live View extended to the To-Do viewer and the general webview** (the
  viewer used for an arbitrary `.md` file in Standard layout) — previously Notes-only.
  Both now get the same "↻ Refresh" / "👁 Live View" pair Notes already had.

### Changed
- **Notes' "↻ Refresh" / "👁 Live View" buttons moved from below the editor (just above
  the archive bar) to above it**, directly under the toolbar — the same "top of the
  panel" placement the Code Editor's own pair already used, for consistency across both
  editors.

## 2026-11-02 (Desktop: "Insert Clipboard" button + voice dictation insert-position fix)

### Added
- **"📋 Insert Clipboard" button** in the Notes panel, right next to "🎤 Dictate" (same
  settings gate): inserts whatever's currently on the system clipboard at the cursor,
  with no listening/waiting. Not itself Speech-Note-specific — works on clipboard text
  from any source — but exists as a manual companion for text already sitting in Speech
  Note's own note window (dictated/typed there directly), since Speech Note has no
  D-Bus/CLI way to hand that text over directly; copy it out manually, then click this
  to paste it in.

### Fixed
- **Dictated/pasted text landing at the top of the note instead of the cursor position**
  (even with a genuine, correctly-captured cursor): root-caused to Muya's own DOM having
  *nested* contentEditable regions — focusing the outer editor div before inserting text
  reset the caret to the start of that outer region's own scope, discarding the real
  cursor position. Rewrote the insertion mechanism (`__insertTextAtCursor()` in
  `assets/muya/editor.html`) to splice text directly into the markdown source at the
  cursor position and apply it via `replaceContent()` instead of simulating a DOM paste
  — sidesteps the nested-editable issue entirely, and also fixes a related bug where a
  spurious internal error from the vendored Muya bundle's own logging code could cause a
  successful insert to be misreported as failed. Applies to both the new Insert
  Clipboard button and the existing Dictate button, since they share this code path.

## 2026-10-30.3 (Desktop: optional keyboard shortcut for voice dictation)

### Added
- **Optional keyboard shortcut for Dictate** (Settings → Integrations → "Dictation
  Shortcut"): fires the same action as clicking "🎤 Dictate" from anywhere in the app
  while ProjectFlow's window has focus. Captured via a key-press field rather than
  typed by name, so a spare key remapped at the hardware/OS level (e.g. a programmable
  keyboard remapping Caps Lock to send F21/F22/etc.) can just be pressed directly.
  Blank (the default) disables it. This is an in-app shortcut, not a system-wide
  hotkey — it only fires while ProjectFlow itself has focus, so the same physical key
  can safely be reused for an unrelated trigger elsewhere with no conflict.

## 2026-10-30.2 (Desktop: voice dictation fixes from second-machine testing)

### Fixed
- **Duplicate dictated text, inserted at the start of the note instead of the cursor**:
  the Dictate button's re-entrancy guard was only set after its (up to several seconds,
  on a cold start) blocking launch calls returned, leaving a window where a second click
  could fire an overlapping cycle — now set synchronously, first thing. Separately, if
  the cursor was never actually placed in the note body before clicking Dictate, the
  insert used to silently land wherever the browser's leftover default selection
  happened to be (document start) — now falls back explicitly to the end of the
  document instead.
- **Stale/unrelated clipboard content inserted as if it were the dictation** (e.g. an
  old copied URL): Speech Note finishing and going idle doesn't guarantee it actually
  wrote anything new to the clipboard — now only treated as real dictated text if it's
  both non-empty and different from what was on the clipboard before dictation started.
- Corrected the Settings hint and warning-dialog wording for Speech Note's prerequisite
  setting to its exact location: Speech Note → Accessibility → "Allow external
  applications to invoke actions".

## 2026-10-30 (Desktop: voice dictation into Notes via Speech Note)

### Added
- **"🎤 Dictate" button in the Notes panel** (both Standard and Focus layout) dictates
  speech directly into the open note at the cursor position, via the separately-installed
  [Speech Note](https://github.com/mkiol/dsnote) flatpak. Click, speak, stop talking —
  Speech Note auto-detects silence and stops on its own (confirmed ~12-13s), and the
  transcribed text is spliced in exactly where the cursor was. Off by default
  (`speechnote_enabled`, Settings → Integrations), and gated on the flatpak actually
  being installed so enabling the setting alone never produces a button that silently
  fails.
- Requires enabling **"Allow external applications to invoke actions"** in Speech Note's
  own Settings once — Speech Note refuses external CLI/D-Bus triggers by default. Not to
  be confused with Speech Note's separate "insert into active window"/`ydotool` feature,
  which this integration doesn't use at all (a clipboard-capture design was chosen
  instead, after live D-Bus introspection showed Speech Note exposes no property/signal
  carrying the transcribed text itself — only a start/stop action API and status
  integers).

### Fixed
- **A real `QT_QPA_PLATFORM` environment leak**: the Dictate button initially failed with
  `qt.qpa.xcb: could not connect to display`/`Could not load the Qt platform plugin "xcb"`.
  Root cause: `projectflow-nix`/`shell.nix` export `QT_QPA_PLATFORM=xcb` for ProjectFlow's
  own Qt build, and that variable was leaking into the `flatpak run net.mkiol.SpeechNote`
  subprocess calls, breaking Speech Note's own independent Qt runtime (which otherwise
  auto-selects a working platform on its own). Fixed by stripping that one variable
  specifically before launching Speech Note or querying its D-Bus state.
- **Settings → Integrations**: two new multi-line hint labels for the above were
  rendering clipped/unreadable (a `QFormLayout` row-height quirk already seen once before
  in this codebase, see the 2026-10-27 relocatable-folders entry) — fixed by trimming
  both to a single line each, same approach as last time.

## 2026-10-29 (Desktop: more compact "modern" theme buttons; fixed a Settings dialog overlap bug)

### Changed
- **"modern" theme's launcher/viewer tab buttons are noticeably more compact**, by
  direct request: the shared minimum-height floor for the Launcher Tab Bar
  (Docs/Resources/Files/Apps), the Viewer Tab Row (Notes/Editor/Web/PDF/etc), and the
  +Add/Create/Upload Doc/Upload File row dropped from 34px to 22px, with vertical
  padding reduced to match (8px -> 2px). A dedicated smaller corner radius (8px,
  was 12px) keeps these shorter buttons rounding correctly rather than tripping the
  "radius exceeds half the widget's height renders square instead of clamping" Qt
  quirk already documented for this button family. Re-verified via real
  `QT_QPA_PLATFORM=xcb` screenshots that no text clips at any UI Text Size setting,
  including "Largest." light/dark themes are unaffected.
- **Borderless "modern" theme category headers and resting launcher tabs** — the
  light-grey border previously visible around category header buttons (e.g. "Docs")
  on hover, and around the resting (non-active) Launcher Tab Bar buttons, read as a
  dated "secondary" outline clashing with the saturated accent-color fill. Both now
  render with a transparent border in "modern" theme (not `none`, which would also
  silently disable the rounded corners — a known Qt stylesheet quirk). The *active*
  launcher tab's border is deliberately left alone — a prior round already tried and
  reverted a transparent border there specifically, for contrast reasons. light/dark
  themes are unaffected.

### Fixed
- **Settings → Themes tab content (Muya Heading Colors, Modern Theme Colors, etc.)
  could render with rows visibly overlapping/compressed into each other** on a
  screen too short (or a window manager too eager to keep dialogs within the
  screen's available geometry) for the dialog to grow past its fixed 780x700 size —
  `QFormLayout` rows compress rather than clip cleanly when given less space than
  their true minimum. Reproduced offscreen by constraining a test dialog to a fixed
  size, which produced the exact "everything bunched together" look reported
  against Muya Heading Colors specifically (the section furthest down the tab).
  Fixed by wrapping the tab's content in a `QScrollArea`, matching the existing
  Project Settings viewer's own pattern — excess content now scrolls instead of
  compressing.

## 2026-10-27 (Desktop: UI Text Size setting; fixed a real tab-button clipping bug)

### Added
- **New "UI Text Size" setting** (Settings → Themes): Smallest/Smaller/Normal/Larger/
  Largest, applied consistently to launcher item buttons, category header buttons, the
  Launcher Tab Bar (Docs/Resources/Files/Apps), and the Viewer Tab Row (Notes/Editor/
  Web/PDF/etc) — the four places where text previously looked inconsistently sized.
  Launcher items in particular had no explicit font-size at all before this, silently
  inheriting the OS's default button font, which is why they read as noticeably bigger
  than everything else. Settings dialogs, the Help viewer, and tooltip/hint text are
  unaffected — a separate, already-deliberate size convention.
- Multi-instance per-file tab strips (the small tabs shown when several Editor/PDF/
  Notes/etc files are open at once) always render one step smaller than the main UI
  Text Size, so more open-file tabs fit before truncating.

### Fixed
- **A real, confirmed bug found while building the above**: at "Larger"/"Largest", the
  Launcher Tab Bar and Viewer Tab Row buttons' text rendered visibly clipped at the top
  (a capital "T" losing its crossbar and reading as "l", etc.) — their shared minimum-
  height floor had been tuned for the font size that used to be hardcoded and didn't
  scale with the new setting. Fixed by growing that floor above "Normal" only, verified
  via real `QT_QPA_PLATFORM=xcb` screenshots at every size — "Normal" and below render
  byte-identical to before, zero behavior change for anyone not using the larger sizes.

## 2026-10-27 (Desktop: relocatable project data folders — network/cloud sync)

### Added
- **Projects, notes, documents, and images can now each be redirected to a network or
  cloud-synced folder** (e.g. Nextcloud), either individually or all at once via a
  single shared "Project Data Folder" root — Settings tab. Previously only notes could
  be relocated via a Settings field at all; documents/images were fully hardcoded
  (manual symlinking was the only workaround) and the existing `projects_directory`
  setting had no UI field, no `~` expansion, and ~26 call sites that bypassed its own
  getter, so it didn't reliably work even by hand-editing the settings file.
- An "Advanced: configure each location separately" checkbox reveals 4 individual
  override fields when one shared folder isn't enough (e.g. pointing Notes at a
  Nextcloud Notes app's own folder while Projects/Documents/Images share one root).
- **"📋 Copy Existing Data to New Location(s)"** button: explicit, non-destructive —
  copies (never moves/deletes) existing content into a newly-configured location, for
  switching to a synced folder without losing what's already there. Automatically
  skips folders that already resolve to the same real directory (e.g. an existing
  symlink into the same Nextcloud path), rather than attempting a pointless self-copy.
- Folders are auto-created on Apply/OK, with a warning if any location is unreachable.
- Full explanation moved to Help → Settings rather than long inline text in the
  Settings tab itself, to keep that tab compact.

### Changed
- "Projects per row"/"Button spacing" moved from the Settings tab to the Themes tab;
  "Path Mappings" moved from the Settings tab to the Integrations tab — both to free up
  room on the Settings tab for the folder-location fields above.
- Fixed a real UI bug found while moving Path Mappings: its Add/Remove Selected
  buttons could visually overlap the table's last row(s) — the row-height calculation
  now sources from the table's actual measured row heights instead of a configured-
  but-not-necessarily-accurate Qt style default.

## 2026-10-24 (Desktop, "modern" theme: font picker widened to any installed system font)

### Changed
- **Settings → Themes tab → "Modern Theme Font" now offers every font installed on the
  machine, not just the original curated 5-font bundle (Lato/Roboto/Work Sans/DM
  Sans/Poppins).** Requested directly — the user was installing a new font via
  NixOS/home-manager and wanted it to show up without ProjectFlow needing any awareness
  of their nix config. `_discover_system_fonts()` lists everything `QFontDatabase` sees
  (which lines up with `fc-list` on Linux); the combo is now editable with a real
  type-to-filter `QCompleter` rather than a short fixed dropdown.
- The 5 originally-bundled fonts are kept and still registered at startup — they're the
  only fonts this app ships actual files for, so they're still what the Help viewer
  embeds via `@font-face` when selected. Any other (system) font selection gets a bare
  `font-family` reference instead, relying on Chromium's own fontconfig lookup — the
  same way any Linux browser renders an installed font with no embedding.
- `_resolve_modern_font()` resolves a saved setting through both forms (bundled-entry
  display name, for back-compat with settings saved before this change, or a literal
  system font name) — existing `modern_font` settings keep working unchanged.
- A freshly-installed font needs a ProjectFlow restart to appear in the list (fontconfig
  has to pick it up first) — noted directly under the picker.

## 2026-10-23 (Desktop, "modern" theme: real rounded-corner bug fixed, button sizing/icon polish)

### Fixed
- **Found and fixed the real cause of the "modern" theme's launcher/viewer tab buttons
  (Docs/Resources/Files/Apps, Notes/Editor/Web/PDF/etc, +Add/Create/Upload, and the
  pin/reset/settings icon buttons) rendering with square corners instead of rounded.**
  After several rounds of CSS-content investigation that each turned out to be red
  herrings (missing `border`, `border: none;`, a transparent border, border width,
  padding shorthand, `text-align`), a real rendered screenshot (captured via
  `QT_QPA_PLATFORM=xcb` + `QWidget.grab()` against a throwaway local instance) revealed
  the actual bug: Qt's `QStyleSheetStyle` doesn't clamp `border-radius` to the maximum
  valid value the way browsers do — once the radius exceeds half the widget's height (or
  width), it silently renders **zero** rounding instead of a sharp rectangle. These
  buttons are sized to `header_btn_height` (26px on KDE), so the modern theme's shared
  `radius_card` (14px) sat right past that boundary. Fixed with a dedicated, smaller
  `_pf_btn_radius` for these buttons, independent of `radius_card` (which stays correct
  for the taller category headers/title-bar buttons it was always designed for).
- Gave the same buttons an explicit, shared minimum-height floor (`_pf_btn_min_height`,
  34px) instead of relying on padding alone to grow their size — padding only grows a
  widget's *preferred* size, which layout/sibling interactions could still compress
  below, which was producing clipped text descenders and a visible height mismatch
  between the launcher and viewer tab rows.
- Fixed icon-only buttons (pin, reset-order, settings, folder) rendering with their icon
  right-aligned instead of centered — a side effect of `text-align: left` (added during
  the investigation above, for text buttons) leaking onto buttons that have no text at
  all via a shared style block.
- Fixed the tab-row "reset order" button (↺) staying square even after the main fix —
  it's a narrow, fixed-width button, and the same radius-vs-size bug was hitting it on
  the *width* axis instead of height; widened it slightly so the radius comfortably fits.
- Fixed dimmed (empty/unused) viewer tab icons being invisible — they're bundled as
  plain white PNGs for use on a colored background, but the dimmed state uses a light
  grey fill, making a white icon disappear entirely. Added a small `_recolor_icon()`
  helper that recolors the existing icon at runtime (preserving its shape) to match the
  dimmed text color, rather than needing a second set of icon files.

## 2026-10-21 (Desktop, Muya Heading Colors: swatches + custom color picker)

### Added
- **Settings → Themes tab → Muya Heading Colors now shows a small color swatch next to
  each hue name**, and gained a **"Custom…" button** per heading level (H2–H6) opening a
  `QColorDialog` to pick a fully arbitrary color instead of being limited to the 13 preset
  Open Color hues. Swatches are rendered theme-aware (shade 9 for light, shade 4 for dark,
  matching `_notes_paper_css()`'s own shade choice) via a new `_color_swatch_icon()` helper
  (modeled on the existing `_folder_icon()` pattern) and a new `MUYA_HEADING_HEX` lookup
  table — a static transcription of the relevant subset of `assets/open-color.css`, needed
  because Qt's native dropdown can't resolve a CSS `var(--RED9)` reference itself the way
  the Muya webview does.
  - Picking a custom color adds (or, on a repeat pick for the same level, updates in place)
    a single `"Custom (#hex)"` entry in that level's dropdown rather than accumulating
    duplicates. `self.settings['muya_heading_colors']`'s per-level value is now either a
    preset hue name (unchanged, fully backward compatible with existing saved settings) or
    a raw `"#rrggbb"` string.
  - A custom hex is applied identically in both light and dark theme (theme-shade-invariant
    by design) — unlike a preset hue, which always gets an automatically-derived,
    guaranteed-readable shade per theme. Picking a fully custom color is a deliberate
    opt-out of that per-theme-safe-shade guarantee, not something solved with a second
    light/dark custom value per level.
  - Verified with an isolated offscreen test exercising the full round trip: swatch icons
    on preset items, a custom pick, a second pick updating in place, `_apply_settings()`/
    `_notes_paper_css()` both reflecting the custom hex, a simulated Settings-dialog reopen
    correctly re-showing/re-selecting a previously-picked custom color, and switching back
    to a preset correctly restoring the `var()` CSS path.

## 2026-10-21 (Desktop, Notes undo-history fix; Backup now includes Documents/Images; virtual-desktop Features toggle)

### Added
- **Settings → Features → "Open in New Virtual Desktop" checkbox** (`enable_virtual_desktop_feature`,
  default on): lets you turn off the ⧉ button next to each project (opens it in a freshly
  created KDE virtual desktop via `qdbus`) without needing to be on a non-KDE system to not
  see it. Greyed out with a tooltip when the environment can't support it anyway (not KDE, or
  `qdbus` missing) — same treatment the Kimai-gated "Time" viewer-tab checkbox already gets.
  Already effectively unavailable on Windows with no code change needed (`_can_open_in_new_desktop()`
  only ever returns true for `detect_desktop_environment() == 'kde'`, which Windows never
  reports) — real Windows virtual-desktop creation has no supported scriptable API (only a
  COM interface limited to moving windows between *existing* desktops, plus brittle
  reverse-engineered DLL hacks), so building that out was considered and deliberately skipped.
- **Backup now also zips the global Documents and Images folders** (`get_documents_folder()`/
  `get_images_folder()`, as `documents/`/`images/` in the zip), alongside the existing
  configs/notes/settings — previously only configs and notes were covered, which meant any
  project files saved via Docs/Documents or pasted-into-notes images had no safety net at all.
  Can make the zip noticeably larger if those folders are, which is an accepted tradeoff (no
  threading/size-based opt-out added) rather than something worth engineering around for what's
  still a once-a-day, already-asynchronous-feeling background task.

### Fixed
- **Notes editor: Ctrl+Z could silently stop working mid-session** — reported as an
  intermittent "sometimes I can't undo an accidental delete while typing notes." Root cause,
  confirmed by reading the vendored Muya bundle directly: `muya.setContent()` unconditionally
  clears the entire undo/redo history as a side effect, and two of this app's own call sites
  invoked it on a *live* session with no guard at all, invisibly:
  - `_activate_notes_tab()` had no "already showing this tab" check, so re-clicking the Notes
    tab you were already on — or clicking a launcher/"🏠 Project Note" button that resolved to
    the already-open note — still ran the full flush-then-reload path every time, which calls
    `setContent()` internally. Nothing about this was visible (same content, caret restored to
    roughly the same spot), so the undo stack was zeroed with no way to notice until the next
    accidental delete had nothing left for Ctrl+Z to reach. Fixed with a new
    `self._notes_tab_content_loaded_index` tracker (distinct from `notes_active_index`, which
    gets recomputed from disk on every incidental refresh) — the function now returns
    immediately, before touching the session at all, once the requested tab is already the one
    genuinely on screen.
  - `window.__setMuyaMarkdown()` (the JS bridge the To-Do tab's "Add as To-Do" quick-capture
    uses to push updated markdown into a live session) had the identical problem — fixed by
    swapping to Muya's own non-destructive `replaceContent()`, which records the change as one
    normal, undoable history entry instead of wiping everything.
  - Verified with two isolated test harnesses (never touching real settings/notes): one
    instrumenting `_do_activate_notes_tab()` directly to confirm the skip-guard fires only
    when nothing has actually changed (including the tab-close index-shift edge case); another
    loading `assets/muya/editor.html` straight into a bare `QWebEngineView` to confirm the
    fixed JS bridge preserves a prior edit's undo entry and makes the external update itself
    undoable too — with a contrast check confirming the *old* `setContent()`-based code really
    did zero the stack in the same harness.

## 2026-10-20 (Desktop, Windows: GitHub Releases build + update check)

### Added
- **`VERSION` file** at repo root (date-based, e.g. `2026.10.20`, matching this project's own
  dating convention rather than semver) — the one source of truth for "what version is this,"
  read by both the app itself (`get_app_version()`) and the new build workflow below. Bundled
  into the Windows PyInstaller build via `projectflow.spec`'s `datas` list.
- **`.github/workflows/windows-build.yml`**: builds the PyInstaller onedir package on a
  `windows-latest` runner (required — PyInstaller can't cross-compile from Linux) whenever a
  `v*` tag is pushed, zips `dist\ProjectFlow`, and attaches it to a GitHub Release via `gh
  release create --generate-notes`. Deliberately tag-triggered, not on every push to `master`
  — cutting a release is a separate, deliberate act from committing.
- **Automatic update check** (`_check_for_update_if_due()`): once per calendar day at startup
  (throttled the same way `_warn_backup_dir_unreachable()` already is, via a persisted
  `update_check_last_run` date), pings GitHub's public, unauthenticated Releases API and
  compares the latest tag against the local `VERSION` file (`_parse_version_tuple()` — extracts
  every run of digits via regex rather than splitting on `.`, so a leading `v` or un-padded
  numbers don't matter). Surfaces a plain status-bar hint with a link on a newer release, never
  a modal; fails completely silently on any network error (offline is the common case, not
  something worth surfacing as an error). Deferred via a short `QTimer.singleShot` from
  `__init__` rather than run inline like the (local-filesystem-only) daily backup check, so a
  slow/unreachable network doesn't delay the window's first paint — no threading involved,
  matching this codebase's standing no-`QThread`/`QRunnable` convention, so a few seconds of
  main-thread blocking once the window is already up is the accepted tradeoff over building a
  worker-thread path for an optional, once-a-day check.
  - **Settings → Settings tab → "Check for Updates"** checkbox (`check_for_updates`, default
    **on**) — opts out of the check entirely.
- **`INSTALL_WINDOWS.md`** reworked into three explicit install paths: **Option A** (download
  the prebuilt release zip — no Python needed, the new recommended default), **Option B** (run
  from source, the previous sole documented path), **Option C** (build the `.exe` yourself via
  `projectflow.spec` — now framed as "for contributors," since CI covers the common case). Also
  moved from the gitignored `docs/` folder to the repo root (`INSTALL_WINDOWS.md`) so it's
  actually trackable/shareable, and linked from `README.md`'s Windows section.

### Fixed
- **`v2026.10.20`'s packaged `.exe` crashed on launch** with `FileNotFoundError: ...\pymupdf\
  layout\resources\onnx\layout_rf2.4.1+imf1.yaml` — found via the actual first real download
  of the CI-built release (PyInstaller can't cross-compile, so nothing short of a real Windows
  run ever surfaces this class of bug). Same root-cause category as the `debugpy._vendored` fix
  already documented inline in `projectflow.spec`: PyMuPDF (`import fitz` in this app, but the
  real package directory is `pymupdf` — `fitz` is a thin compatibility alias) ships a
  layout-analysis ONNX model config as a genuine on-disk data file, which PyInstaller's static
  analysis doesn't auto-bundle, since it only follows code imports, not a package's own runtime
  file reads. Fixed identically — `collect_all('pymupdf')` in `projectflow.spec`, bundling its
  data/binaries/hidden-imports as real files rather than compressing them into PyInstaller's
  PYZ archive.
- **`get_version()`'s footer display** also had its own, unrelated pre-existing issue flagged in
  passing while discussing the above: it ran a live `git describe --tags --always --dirty` +
  `git log` on every launch, which (a) needs a `.git` folder a packaged release doesn't have,
  (b) showed an alarming-looking `-dirty` suffix for completely unrelated local changes, and (c)
  showed a to-the-minute commit timestamp nobody needed. Now just reads the same `VERSION` file
  the update-check feature already uses — works identically from source or packaged, same
  source of truth everywhere.

## 2026-10-20 (Desktop, Settings → Features tab; restart_application() Windows fix)

### Added
- **Settings → Features tab**: lets you hide individual Launcher Tab Bar tabs (Docs/
  Resources/Files/Apps) and Viewer Tab Bar tabs (Notes/To-Do/Editor/Terminal/Web/PDF/
  Image/Time) that you don't use — aimed at Windows users who may only touch a subset
  of these (e.g. never the Terminal or Code Editor), decluttering both rows. Global/
  machine-wide (`disabled_launcher_tabs`/`disabled_viewer_tabs` in
  `.projectflow_settings.json`), not per-project.
  - **Docs/Resources**: either can be hidden, but never both — a live checkbox lock in
    the Features tab enforces this. Hiding one merges its content into the surviving
    tab as a single stacked view, reusing the exact rendering Standard layout's own
    "☰ Group" toggle already uses for showing both buckets together.
  - **Viewer tabs**: a live floor-of-one lock prevents hiding all 8 at once. Hiding one
    stops *automatic* routing into it — Focus layout's launcher-click-opens-inline
    inversion, and alias/run/tail_log/terminal auto-routing into the internal Console —
    falling back to opening externally instead. *Explicit* actions (a preview-icon-
    button click, the Files tab's embedded browser, an Apps-tab tile) are deliberately
    untouched, since those are deliberate clicks, not automatic surprises. Hiding
    "Editor" only removes its tab button — code-file click-routing is universal
    (not Focus-gated) and was left completely alone, out of scope for this feature.
  - New `_is_launcher_tab_enabled()`/`_is_viewer_tab_enabled()` helpers are the single
    source of truth for all of this — `_is_viewer_tab_enabled("time")` composes the new
    user-disable gate with the pre-existing "only show Time if Kimai is configured"
    check via a plain `and`.
  - Fixed two real pre-existing gaps this surfaced, independent of whether any tab is
    actually hidden: `column2_mode` and `active_launcher_tab` could previously end up
    holding a stale/invalid value after a non-project-switch `refresh_projects()` call
    (e.g. right after disabling the tab you're currently on, via Settings → Apply) with
    nothing to catch it — `load_notes()`/`load_config()` now each end with an
    unconditional clamp back to a valid tab, and `build_main_content()`'s container-
    show/hide chain gained a defensive `else` (falls back to the Folder viewer) where
    previously there was none at all.

### Fixed
- **`restart_application()` (used by the "✨ Check for Updates" button after a
  successful `git pull`) would likely not have worked on Windows**: it relaunched via
  `subprocess.Popen([script_path, ...])` with no interpreter in front of the bare
  `projectflow.py` path — works on Linux only because of the shebang + executable bit,
  but `subprocess.Popen` can't directly execute a `.py` file on Windows without
  `shell=True`. Now relaunches via `sys.executable` (the running interpreter) plus the
  script path, or — for a future PyInstaller-frozen build — `sys.executable` alone,
  since that already *is* the packaged `.exe` with nothing else to point at. Also
  guards against appending a stray `None` arg if no project is currently loaded.
  Verified directly (mocking `subprocess.Popen` to capture args rather than actually
  spawning anything) for the source, frozen, and no-config-loaded cases. The fix was
  extracted into a shared `_relaunch_args(config_path=None)` helper so this one parsing
  site can't quietly diverge from the others, and applied to the two sibling call sites
  with the identical bare-script-path pattern: `open_config_in_new_window()` (the
  "open in new window" action, used by the project mega-menu etc. — same Windows risk
  as `restart_application()`) and `open_config_in_new_desktop()` (KDE-only "open in a
  new virtual desktop" action — not reachable on Windows at all since it's gated behind
  `qdbus`/KDE detection, fixed anyway for consistency rather than leaving one caller of
  the new helper's sibling pattern unfixed next to it).

## 2026-10-19 (Desktop, Help content caught up to the Docs/Documents rename)

### Fixed
- **Stale Help viewer wording left over from the Docs/Documents renames above**: the Launchers tab's
  "two tab sections" description and its "Open All" opt-in note still said "Documentation"; the Viewers
  tab's Folder Browser section described a "'double-home' button ⌂⌂" that was actually removed back in
  September (replaced by the Work Folder/Documents shortcut row); and a Tips entry pointed at "the Docs
  button in the Folder Browser toolbar", which no longer exists either. All three updated to match the
  current UI — the Viewers tab now describes the real mechanism (the shortcut row, the 📌 pin button, and
  Project Settings' "Folder Start Path" field).

## 2026-10-19 (Desktop, Docs/Documents naming finalized)

### Changed
- **Follow-up to the entry directly below**: the "Assets" name landed there turned out to read
  like a security-tool/spy-scene term in practice, so the Folder Browser's documents-folder
  shortcut/category was renamed once more, to **"Documents"** — matching the actual on-disk
  `documents/<slug>/` folder name exactly, and clearly distinct from "Work Folder" (the
  project's own working/source directory). Migrated the same 10 local projects a second time,
  `"Assets"` → `"Documents"`; `_ensure_project_files_category()` and
  `upload_resource_to_project_files()` now recognize a three-way legacy chain — `"Documents"`
  (canonical) → `"Assets"` → `"Project Files"` — so a project untouched since any earlier point
  in this rename's history still resolves correctly. The standalone
  `utilities/upload-to-projectflow-docs.sh` service-menu script was updated to match.
- **Renamed the Docs-bucket's backing category from "Documentation" to "Docs"** (now canonical,
  with "Documentation" recognized as a read-only legacy alias — the same dual-name pattern as
  before, just flipped) — once "Documents" existed as its own distinct category, keeping the
  curated-docs/notes bucket named "Documentation" sat too close to it; "Docs" reads as "notes/
  reference material" and no longer collides. Updated every user-visible string this touches:
  the "Move to category" menu entry, Kickstart's review-dialog section, Scan for Docs' dialog
  title/button/tooltips, and the "Add to Docs (link)..." context-menu action and its dialog.
  Fixed a latent gap found while doing this: `add_resource_to_documentation()` (the in-app
  "Add to ProjectFlow" Dolphin-service-menu picker) only ever recognized the literal
  "Documentation" name with no legacy fallback at all — left unfixed, it would have silently
  created a duplicate category for a project using the other name. Ran a one-time migration
  renaming `"Documentation"` → `"Docs"` across 27 local projects plus one real `.projectflow`
  folder-project, including a genuine merge for one project that already had both an empty,
  orphaned `"Docs"` category and a populated `"Documentation"` one.
- **Net result, three clearly distinct project-folder concepts**: **Work Folder** (the
  project's own working/source directory), **Docs** (curated documentation/notes — Scan for
  Docs, Kickstart, "Move to category"), and **Documents** (uploaded images/PDFs/misc files,
  matching the actual `documents/<slug>/` folder name).

## 2026-10-19 (Desktop, Docs/Assets launcher-header polish)

### Added
- **"📄 Create" button** in the launcher column header, between "+ Add" and "⬆ Upload Doc" —
  prompts for a filename, creates a blank `.md` file directly in the project's own
  `documents/<slug>/` folder, files it as a real launcher item under Documentation
  (auto-created via the existing `_ensure_documentation_category()`), and opens it through the
  layout-aware `_open_markdown_file()` dispatcher. Mirrors the Notes/Editor toolbars' own
  "＋ New" buttons exactly, just filing into Documentation instead of Notes/Project Files.
  Gated like "⬆ Upload Doc" — hidden on the Focus-layout Resources tab, since it's
  Documentation-only.

### Changed
- **Renamed the Folder Browser's "Project Home"/"Project Files" shortcuts to "Work Folder"/
  "Assets"** — the two names read as too similar ("Project X"/"Project Y"), and "Project Files"
  in particular was easy to misread as "the project's source files" when it's actually the
  Nextcloud-synced documents/upload folder. "Work Folder" (the project's pinned `folder_path`)
  and "Assets" (the documents-folder shortcut/category) are now distinct enough not to collide.
  The persisted category name follows the same dual-name legacy-fallback pattern
  `_ensure_documentation_category()` already uses for "Documentation"/"Docs": an existing
  project's `"Project Files"` category is recognized and reused as-is; only a project with
  neither name yet gets a new `"Assets"` category. Ran a one-time migration renaming the
  `"Project Files"` key to `"Assets"` across all local projects that had it, for naming
  consistency (not required for correctness — the fallback alone keeps everything working).
  The standalone `utilities/upload-to-projectflow-docs.sh` Dolphin service-menu script (which
  can't import `projectflow.py` and so keeps its own copy of this category-filing logic) was
  updated to match the same "Assets"/legacy-"Project Files" fallback — left unfixed, it would
  have silently created a second, duplicate category alongside the app's own for the same
  folder.

## 2026-09-30 (Desktop, Windows port merged to master)

### Changed
- **`windows-port` merged into `master`** — real Windows 11 hardware (not a VM) has now confirmed
  the core app, all `QWebEngineView`-backed viewers (Notes/Web/Editor/Help), the launcher system,
  and the taskbar-icon-identity fix all working correctly. The 2026-09-28 entry below is left
  as-is as an accurate record of what was verified on that date (a VM); this entry is the
  supersede-with-real-hardware confirmation. Now pushed publicly (GitHub + Gitea) for the first
  time — previously restricted to the internal Gitea remote pending this validation.

### Added
- **Windows PyInstaller packaging spike**: `projectflow.spec` (an `--onedir` build spec covering
  every `--add-data` entry `self.script_dir` needs — `assets/`, `help/`, `examples/`,
  `icon_preferences.json`, and `launch_handlers.py`, the last of which is loaded dynamically via
  `importlib.util.spec_from_file_location()` rather than a normal `import` and so needs explicit
  bundling), `requirements-windows.txt` (kept fully separate from `requirements.txt`/`shell.nix`/
  `projectflow-nix`, which stay untouched), and `assets/icon.ico` (a proper multi-resolution icon
  generated from the existing `assets/icon.png` for the frozen exe's own icon resource).
- **README**: added a "Windows (experimental)" installation section alongside the existing
  uv/Linux/NixOS ones, since the port is now public on `master` rather than a separate branch.

### Fixed
- **`projectflow.spec` build failures, found via the actual first real build on Windows hardware**
  (PyInstaller can't cross-compile, so none of these were catchable from Linux beforehand):
  `__file__` doesn't exist inside a `.spec` file's `exec()`-based execution context (use the
  `SPECPATH` variable PyInstaller injects for exactly this instead); `--contents-directory` is a
  "makespec"-only CLI flag, rejected once a `.spec` file is given (moved to `EXE(...,
  contents_directory='.')` instead); and `debugpy._vendored` (a transitive dependency of the
  embedded qtconsole Terminal viewer's in-process kernel) does its own runtime directory-scan at
  import time, which fails once PyInstaller compresses those files into its archive instead of
  leaving them as real files on disk — fixed via PyInstaller's `collect_all('debugpy')` helper,
  verified directly to find the exact `_vendored/` files that were missing at runtime. **The build
  now succeeds and the packaged `.exe` runs correctly** on real Windows 11 hardware — Web/Notes/
  Editor/Help all render real content, file browser and launcher items work, no crashes.
- **Window "shrink to ~50%, stall, then snap back to full size" when switching Focus-layout
  launcher tabs or entering edit mode** — reported on the packaged Windows build (12-core/32GB
  hardware, not a slow-machine issue), later also reproduced as a same-size *position* shift
  (window sliding to a wrong spot, or on a dual-monitor setup jumping to the entirely other
  monitor, then correcting). **Root cause**: `init_ui()` had an unconditional
  `self.setGeometry(100, 100, 1000, 600)` near its top — harmless-looking since it was clearly
  meant only for the very first launch (immediately overridden there by `main()`'s
  `window.showMaximized()` before the window is ever shown), except `init_ui()` also runs on
  *every* `refresh_projects()` call — every project switch, launcher-tab switch, and edit-mode
  toggle — silently resetting the window to that small fixed rectangle every single time, with
  `refresh_projects()`'s own pre-existing geometry capture/restore dance existing entirely to
  undo the damage immediately afterward. That undo cycle was the whole visible symptom, in every
  variant reported. Fixed by deleting the line outright — safe on first launch (already
  overridden there regardless) and eliminates the reset on every later refresh. Four earlier,
  more targeted mitigations aimed at the *symptom* rather than this cause were tried and reverted
  along the way (floor the window at its current size during rebuild; restore `windowState()`
  instead of geometry for a maximized window; suppress repainting during rebuild; hide the window
  outright during rebuild) — each either didn't fully fix it or made it actively worse
  (`windowState()` left the window genuinely stuck off-screen with nothing correcting it; hiding
  the window caused tiling window managers, e.g. Niri, to reflow another window into the gap).
  Kept independently from this: caching `_resolve_existing_path()`'s `os.path.exists()` results
  (previously "re-checked per item on every render" with no caching at all), cleared only on an
  actual project switch — a genuine, unrelated performance win verified via an isolated
  real-method timing test (150 mixed existing/missing paths: cold pass 0.75ms, warm passes
  0.02ms, 39.7x speedup) even though it turned out not to be the cause of the reported jank.

## 2026-09-29 (Desktop, Nix launcher fix — Niri/Wayland-without-XWayland support)

### Fixed
- **`projectflow-nix` (and `shell.nix`'s equivalent dev-shell hook) failed to start at all under the Niri compositor** with `qt.qpa.xcb: could not connect to display` — both unconditionally forced `QT_QPA_PLATFORM=xcb`, which only works when XWayland is actually running. That's true for KDE Plasma (started automatically) and most other desktops, but not guaranteed for a minimal Wayland compositor like Niri, which doesn't start XWayland by default. Fixed by preferring `xcb` only when `$DISPLAY` is actually reachable, falling back to native `wayland` otherwise — verified empirically that the `wayland` QPA platform plugin already loads cleanly with this project's existing dependency list (no new package needed; it ships inside `qtbase` itself). Zero behavior change for Plasma or any other desktop that already provides XWayland. Deliberately *not* implemented as "prefer wayland whenever `$WAYLAND_DISPLAY` is set" (which would also switch Plasma's own Wayland session over to native Wayland) — a prior investigation into this app's QtWebEngine GPU-compositor crash bug (see `ai/issues.md`) found that bug reproduces under native Wayland too, if anything faster than under `xcb`, so blanket-preferring Wayland would trade one working default for a differently-fragile one. The same fix was also applied to the `projectflow` fast-launch wrapper package in the local NixOS config (`nixconfig`'s `common-packages.nix`), which mirrors this logic for the same reason.

## 2026-09-28 (Desktop, Windows port — work in progress, `windows-port` branch only)

**Not merged to `master` / not released — kept on this branch and pushed only to the internal
Gitea remote until validated on real Windows hardware.** First-pass groundwork for running
ProjectFlow on Windows, alongside the existing Linux/KDE-first codebase (see `ai/mac_windows.md`
for the original portability assessment this builds on).

### Added
- **New `os_integration.py` module** — the one place in the codebase allowed to branch on
  `sys.platform`. Every Linux-specific external-process/filesystem convention this app relied on
  inline (`xdg-open`, desktop-environment/terminal/editor/file-manager auto-detection, terminal
  CLI-argument conventions, app-data storage paths, `.desktop`-entry base directory) now lives
  here, with the Linux behavior kept byte-identical to what it replaced (verified call site by
  call site) and Windows implementations added alongside. `projectflow.py`'s own methods became
  thin delegating wrappers, so no other caller in the 24k-line file needed to change.
- **Windows taskbar identity fix** (`os_integration.set_windows_taskbar_identity()`): a PyQt app
  launched via `python script.py` (not a frozen `.exe`) otherwise shows Windows' generic
  `python.exe` icon in the taskbar instead of the app's own icon — fixed by setting the
  process's Application User Model ID before `QApplication` is constructed.
- **Windows-appropriate launcher palette**: the "Application" dropdown now hides KDE-only
  entries (`dolphin`, `dolphin_tabs`, `kate`, `konsole`, `okular`, `rsync_backup`) when running
  on Windows (Linux is unaffected — still suggests all of them; the field stays free-text either
  way, so nothing is actually blocked). Added `notepad`/`mspaint`/`explorer`/`cmd`/`wt` as
  Windows-appropriate suggestions in `icon_preferences.json` — all reliably invocable by bare
  name on any Windows install, unlike Office apps, which aren't on `PATH` by default and are
  better served by the existing `default` (file-association / `os.startfile()`) handler instead
  of a hardcoded app name.

### Validated so far (real Windows 11 VM, from-source run, no packaging yet)
Core app, window, viewers (Notes/Web/Editor/Help — all `QWebEngineView`-backed), and the
`os.startfile()`-based launcher path all confirmed working. Known-unfinished: KDE-only features
(Baloo, ttyd terminal backend, Dolphin service menu, `.desktop`/`.lnk` menu-entry creation) have
no Windows implementation yet — expected, not a regression. A cosmetic window-resize "jump"
during full-UI-rebuild operations (project switch, settings apply, theme toggle) was observed,
most likely explained by the VM's software-rendered graphics rather than a real cross-platform
bug — not yet confirmed on real (non-VM) Windows hardware.

### Explicitly deferred
PyInstaller packaging spike (Phase 0's real go/no-go gate on bundling QtWebEngine), a proper
Start Menu `.lnk` writer (needs `pywin32` + real hardware to verify — a genuinely different file
format from the `.desktop` writer, not just a different path), and the Windows branches of the
new terminal-command builders (written per-design but explicitly flagged unverified pending real
hardware access).

## 2026-09-27 (Desktop, menu-entry fix)

### Fixed
- **"Create Menu Entry" (Project Settings → Integrations) failed with `[Errno 2] No such file or directory` on a fresh profile** — `regenerate_desktop_file()` wrote straight to `~/.local/share/applications/projectflow-<project>.desktop` without first ensuring that directory exists, unlike `ensure_desktop_file_installed()` right above it, which already does. On a brand-new install (nothing has ever written to `~/.local/share/applications/` yet — e.g. a fresh NixOS/KDE profile), the directory doesn't exist and the write fails outright. Since `ensure_desktop_file_installed()` deliberately skips on KDE (it's meant only for GNOME/COSMIC dock-icon matching), this button is KDE's *only* path to a real `.desktop` file — so the bug meant no menu entry could ever be created on a fresh KDE machine, and searching for the app in KRunner only ever matched the bare executable on `PATH` (no icon, not listed in the actual application menu). Fixed by adding the same `os.makedirs(..., exist_ok=True)` call before writing.

## 2026-09-24 (Desktop, Docs/Resources upload polish)

### Added
- **"⬆ Add File..." button** in the folder-shortcuts row (both the launcher panel's Files tab and the main Folder viewer — shared infrastructure, so it appears in both for free): prompts for an existing file anywhere on disk, copies it into whichever folder is *currently browsed* (unlike "⬆ Upload File", which always targets the fixed `documents/<slug>/` folder), and also files it as a launcher item under Project Files/Resources. Fills a real gap — pulling an external file into a browsed folder (e.g. a project's own working folder) previously meant dragging it in from a real file manager or right-clicking the file at its *source* location instead of here.

### Changed
- **"⬆ Upload Doc"/"⬆ Upload File" are now contextual in Focus layout**: they used to always show together regardless of which launcher tab was active, so seeing "Upload File" while looking at the Docs tab — with no indication it files into the *other* bucket — was a real reported point of confusion. Now the Docs tab shows only Upload Doc, the Resources tab shows only Upload File. Standard layout (no single "current tab" to key off) keeps both, with clearer tooltips ("gets added to Docs"/"gets added to Resources") instead of the near-identical old wording.
- **"⬆ Upload to Project (copy)..." (right-click a file → upload into a chosen project) now files under Project Files instead of Documentation**, matching direct feedback that a generic "copy this file into the project" action reads more like Upload File/New File than something documentation-specific — moving an individual item to Documentation afterward (drag, or "Move to category") is no harder than the other way around. The sibling "Add to Documentation (link)..." action is unchanged. Renamed `upload_resource_to_documentation()`/`show_upload_to_documentation_dialog()` to `upload_resource_to_project_files()`/`show_upload_resource_dialog()` to match.

### Fixed
- The header's "+ Add"/"⬆ Upload Doc"/"⬆ Upload File" buttons (and the per-category "+") rendered visibly larger than their neighboring launcher-tab-row buttons despite sharing the same blue color family — both were bold, but only the tab row buttons had an explicit `font-size: 11px`; the add/upload buttons had none and inherited a larger default. Fixed by matching the tab row's font-size/padding exactly, rather than the first attempt (dropping bold entirely), which looked inconsistent in the other direction.

## 2026-09-23 (Desktop, Folder Icon Pack)

### Added
- **Settings → Icons → "Folder Icon Pack"**: opt-in choice between the app's own hand-drawn blue folder icon (default, unchanged) and an installed system icon theme's own folder icon (Breeze, Oxygen, Papirus, whatever's actually installed) — dynamically enumerated by scanning `QIcon.themeSearchPaths()` for `index.theme` files, filtering out non-pack junk (default/hicolor/locolor, cursor themes) and verifying each candidate actually resolves a real folder icon before listing it, so a broken/incomplete theme never shows up as a selectable option. Applies everywhere the folder icon appears (toolbar, menus, both Folder Browser panels), since every call site already shares one function. The app's long-standing "never use the system theme's folder icon" rule (it renders yellow/manila on many themes) stays the *default* — this is purely opt-in.

### Fixed
- **Folder icon-grid zoom stopped scaling past ~1.3x zoom**: folder and generic file-type icons sat centered in an increasingly empty cell instead of filling it, since `QIcon` never scales a pixmap up past its native resolution, only down, and the folder icon was drawn at a fixed 64px regardless of zoom. Fixed by rendering it at the same oversized base already used for image thumbnails (`THUMBNAIL_BASE_PX`), with proportions scaled up to match; the identical fix applied to system file-type icons pulled from `QFileIconProvider`.
- **Real bug found immediately after shipping the icon-pack feature above**: picking a pack (e.g. Papirus) never visibly changed anything — the folder icon always silently fell back to the system's actual default theme regardless of selection. Root cause: `QIcon.fromTheme()` doesn't return frozen icon data — it's a lazy icon engine that re-resolves against whatever the *global* icon theme is at paint time, not when it was fetched. The original "set theme → fetch icon → immediately restore theme" pattern therefore always ended up resolving against the already-restored (wrong) theme by the time anything was actually painted on screen. Confirmed via a standalone reproduction: two icons built from two different themes came out pixel-identical once the global theme was restored. Fixed by capturing real pixmap data into a fresh, self-contained `QIcon` *before* restoring the theme name, so the result no longer depends on global theme state at all.

## 2026-09-23 (Desktop, Editor tab dedup fix)

### Fixed
- **Editor tabs opened duplicates for a file that was already open**, most noticeably after switching away from a project and back: the restored Editor tabs stayed open, but clicking a launcher/folder-browser item for one of those same files silently opened a *second* tab on it instead of activating the existing one. `_open_code_tab()` had inherited PDF/Web/Image's "always open a new tab" policy, which is legitimate there (a second PDF tab at a different page is a real use case) but wrong for a code file, which has exactly one editable document. Fixed to reuse an already-open tab for the same path instead — the same convention Notes tabs already followed (`_open_notes_tab()`), which is why this bug was Editor-only.

## 2026-09-23 (Mobile)

### Added
- **Settings screen (revisit setup)**: the mobile app's first-run connection form was previously a one-way trip — no in-app way to change server/credentials/paths afterward. Extracted into a shared `SettingsForm.svelte` used by both first-run `Setup.svelte` and a new closable `Settings.svelte` modal, reachable via a `⚙` button in the bottom nav bar.
- **Configurable Nextcloud Locations** (Settings → Advanced): replaces the old single local-path/Nextcloud-path alias with a repeatable list, so more than one synced folder (e.g. the desktop app's own `documents/`/`images/` folders) can be registered — broadening how many launcher items resolve to "Open in Nextcloud" instead of "desktop only". Existing single-alias configs migrate automatically.
- **File-scoped Nextcloud links**: opening an NC↗ item now looks up the file's real Nextcloud file ID (`oc:fileid` via a targeted WebDAV `PROPFIND`) and deep-links straight to it (`{server}/apps/files/files/{fileid}?dir=...`) instead of just its containing folder, falling back to the old folder-only link if the lookup fails.
- **"Open in Nextcloud App"** (Settings → Advanced → File opening method): an alternative to always opening files in the browser, explicitly targeting the real Nextcloud Android app package (`com.nextcloud.client`) via an Android intent — with a working browser fallback on any failure, so it's safe to leave on. Getting this working end-to-end on a real device surfaced three real, non-obvious Android bugs: an assumed `nc://` file-opening scheme that doesn't actually exist in the current app (confirmed via `dumpsys`); `Intent.resolveActivity()` silently requiring `category.DEFAULT`, which Android App Links don't declare; and Android 11+ package-visibility rules requiring an explicit `<queries>` manifest entry before the app can even see that Nextcloud is installed.
- **Offline read cache** (new `lib/cache.js`, `@capacitor/filesystem` dependency): project configs and notes are now cached to app-private storage (no permissions needed) on every successful load, with automatic fallback to the cached copy — shown with a "📦 cached copy, offline" banner — when the network genuinely isn't reachable. A "⬇ Cache all projects now" button (Settings → Advanced → Offline Cache) pre-loads everything in one go. Deliberately scoped to project/note content only, not arbitrary documents, for this first pass.
- **Share a file into a project**: the Android share sheet now also accepts arbitrary files (images, PDFs, documents), not just text/links. Uploads into the project's `documents/<slug>/` folder (resolved from a new "Documents folder" Settings field plus the project's own `documents_subfolder`, written by the desktop app's Documents Folder feature) and, per your choice, either files it as a real launcher item ("Project Files" category) or references it with a line in the project note. Required extending the native WebDAV plugin to support real binary bodies (base64-encoded across the bridge, decoded to raw bytes before the PUT) alongside its existing text/JSON path. Never queued for offline retry, unlike link/text shares — a genuine offline failure here just surfaces as an error to retry manually.

### Fixed
- A shared-text note prepend only had a separator line *before* the added text, not after — it now closes the block off with a matching separator on both sides before the old note content.
- The desktop-only launcher filter's shell-metachar regex was missing a `|`, so a bare `;` in a path wasn't being rejected like `&&`/`||` already were.
- The `aliases.json` project (desktop-only shell alias definitions — nothing in it is meaningful on mobile) no longer clutters the pinned/recent quick-access bar, matching a special-case the desktop app already applies to that file elsewhere; it's still fully reachable via the ≡ All Projects picker.
- Long project names in the All Projects picker were wrapping to an illegible second line — now truncate to a single line with an ellipsis (a `min-width: 0` flexbox fix was needed for the truncation to actually take effect).
- Minor layout polish: the 📋 Paste button moved from the crowded header into the bottom nav (between Notes and the theme toggle), and the ≡ All Projects button got a larger tap target.

## 2026-09-23 (Desktop, Folder Browser images/zoom)

### Added
- **Image thumbnails in the Folder Browser icon grid**, behind a new "Show Images" toggle (off by default — scoped for viewing a project's own documents/images folder, not for browsing a large personal photo archive). Thumbnails are cached by `(path, mtime)` and composited onto a fixed square canvas so a non-square source image never distorts the grid's uniform cell sizing (a real bug: an initial version let a landscape/portrait thumbnail's natural aspect ratio through unpadded, which visibly shrank that one icon and confused `setUniformItemSizes(True)`'s cell-size calculation enough to cut off filenames on *other*, unrelated items in the same grid). The toggle itself uses a proper SVG-sourced, theme-matched icon (`assets/icons/image.svg` → `_image_icon()`, same convention as the app's other `_open_icon()`/`_pin_icon()` icons) rather than an emoji — a color emoji glyph rendered at a visibly different height than its plain-text toolbar neighbors. Krita's `.kra` format is deliberately excluded (it's a zip container, not natively decodable by `QPixmap` — a real preview would need extracting its embedded preview PNG separately).
- **Icon zoom for the Folder Browser's icon grid**, modeled on Dolphin's own zoom slider + Ctrl+scroll: a slider (in the bottom filter-bar row, next to the filter box — matching Dolphin's actual placement, not the top toolbar, which had no room left for it), Ctrl+scroll wheel, and Ctrl+/Ctrl-/Ctrl+0 keyboard shortcuts, all converging on one shared, persisted zoom level (10 discrete steps, 0.5x–4.5x) applied proportionally to both the main Folder viewer's and the Focus-layout launcher panel's icon grids.

### Fixed
- Consolidated five separate inline copies of the image-extension tuple (scattered across the app icon detection, the folder-browser context menu, and the Apps tab) onto the single pre-existing `_IMAGE_LAUNCHER_EXTENSIONS` constant, which already existed but wasn't actually being reused anywhere despite a comment claiming it was.

## 2026-09-23 (Desktop)

### Changed
- **Folder Browser "Project Home"/"Docs" redundancy cleaned up.** The shortcuts row above the folder toolbar already had a spelled-out "Project Home" button; the toolbar row directly below it separately had an icon-only "⌂⌂" button pointing at the exact same folder, plus an icon-only "Docs" button for the project's documents folder — effectively two ways to reach "Project Home" sitting one row apart. Removed both icon buttons from `create_folder_toolbar()`/`_build_launcher_folder_panel()`, and added a new spelled-out **"Project Files"** shortcut to the row above (right next to "Project Home"), taking over the Docs button's exact job — same lazy get-or-create-on-click behavior, never creating anything just from the toolbar rendering. The get-or-create logic itself was refactored to share its slug/collision resolution (`_resolve_project_documents_slug()`) with a new non-mutating preview used only for the new shortcut's tooltip/highlight, so the two can't quietly diverge. One minor behavior note: the Focus-layout launcher panel's own toolbar has no 📌 pin-default button of its own, so "⌂⌂"'s old secondary job — pinning the currently-browsed folder as the project's default while unpinned — is no longer reachable from that specific panel (still available via the main Folder viewer's own 📌 button, or the Project Settings viewer's "Folder Start Path" field). The now-orphaned `_document_icon()` helper was removed as dead code.

## 2026-09-22

### Added
- **`--folder`/`-d <path>` CLI flag** opens straight to the Folder viewer at that directory on launch — transient only, never written to the project's config. Powers a new **"Open Directory in ProjectFlow"** Dolphin service menu action (`utilities/open-directory-in-projectflow.sh`): right-click a folder (or a file, using its containing folder), pick an existing project, and a fresh ProjectFlow instance opens there. Always spawns a new instance rather than trying to detect/reuse an already-open window (no IPC between ProjectFlow processes). Launches via `projectflow-nix` when available, falling back to `projectflow.py` directly on a non-Nix install.
- **"Upload to ProjectFlow Docs" Dolphin service menu action** (`utilities/upload-to-projectflow-docs.sh`) — the file-manager-side counterpart to the in-app "⬆ Upload Doc"/"⬆ Upload File" buttons below: copies the selected file(s) into a chosen project's own `documents/<slug>/` folder and files each under "Project Files". Skips (doesn't overwrite) a file whose name already exists there.
- **"⬆ Upload Doc" / "⬆ Upload File" buttons** in the launcher column header (always shown, next to "+ Add"): pick an existing file anywhere on disk, copy it into the project's own documents folder, and file it as a launcher item — Upload Doc under Documentation, Upload File under Project Files/Resources. The file-picker-based counterpart to the Notes/Editor toolbars' "＋ New" buttons, which create a blank file instead.
- **"⬆ Upload to Project (copy)..." on the Folder Browser's right-click file menu**, alongside the existing "Add to Documentation (link)..." (renamed for clarity) — copies the file into the chosen project's `documents/<slug>/` folder instead of just referencing it at its current location, so it's reachable from any machine that syncs that project's documents tree.
- **Project mega-menu (☰) further consolidated**: Pinned and Recent are now one combined, stacked column (five columns total, down from six), and a new **"🔎 Within Projects"** live search sits above Tasks in the last column — searches each project's notes, documents folder (filenames always, content for text files), and launcher item names, debounced ~400ms, requiring 3+ typed characters. A pure synchronous `os.walk()` + substring scan, no index or subprocess.
- **Kimai time viewer now defaults to a Year period** (previously Week), with a new Year option added to the period toolbar (Year/6M/3M/Month/Week).
- **`utilities/install-servicemenu.sh`**, a new installer for the three Dolphin service menu actions. The tracked `projectflow-servicemenu.desktop` deliberately has no machine-specific path baked in, so it ships with bare `Exec=` filenames that only resolve if `utilities/` happens to be on `$PATH` — a plain `cp` install (the previously-documented method) left every action failing with "could not find the program" unless you separately hand-edited each `Exec=` line to an absolute path. The new script copies the file to `~/.local/share/kio/servicemenus/` and rewrites those lines to the current checkout's real path automatically; safe to re-run any time (e.g. after a `git pull` changes the template). No cache rebuild or Dolphin restart needed either way — service menus are read live, not cached in ksycoca.

### Fixed
- **Settings → "Install Dolphin Service Menu" button silently left two of the three service menu actions broken.** `install_kde_servicemenu()` predates `uploadToProjectFlowDocs`/`openDirectoryInProjectFlow` and only ever rewrote the original `addToProjectFlow` action's `Exec` line, via a single hardcoded string replace. Clicking the button left the two newer actions' `Exec` lines as bare script names (unresolvable without `utilities/` on `$PATH`), so both failed with Dolphin's "could not find the program" error — found via a real user report where the button had just been clicked and one of three actions still didn't work. Now rewrites every `Exec=<script>.sh %F` line via the same regex `utilities/install-servicemenu.sh`'s own `sed` command uses, so the in-app button and the shell installer always produce an identical, complete result.

### Added
- **Per-project Documents folder**, mirroring the existing `images/`/`projects/` pattern: a fixed `documents/` folder (symlink it yourself to a synced location if you want it to travel across machines) with its own subfolder per project (`documents/<slug>/`, e.g. "Home Lab" → `home_lab`). The slug is resolved once and stored in the project's own config so a later rename doesn't orphan the folder.
  - A new **Docs** shortcut button in the Folder Browser toolbar (both the main viewer and the Focus-layout Files panel), right after "⌂⌂ project folder", jumps straight to it — creating it on first click for a pre-existing project, or immediately for a brand-new one (Make Project/New Project).
  - **"＋ New" buttons** on both the Notes and Editor toolbars create a file directly in the project's documents folder and open it — a filename prompt (pre-filled `New Note.md` / `untitled.txt`, freely editable/renamable) is all that's needed.
  - Creating a note or file this way now also files it as a real launcher item automatically — notes go under a new **"Notes"** category (pooled into the Docs bucket, separate from Documentation, which stays reserved for project-folder-derived docs like Scan for Docs/Kickstart), files go under a new **"Project Files"** category (Resources). Both categories are auto-created on first use. Any open folder browser view also refreshes immediately, so the new file is visible without a manual Refresh click.
  - `documents/` is git-ignored, same as `projects/`/`notes/`/`images/`.
- **To-Do viewer tab**, a per-project checklist stored at `documents/<slug>/todo.md` — its own new `MuyaSession` (`todo_webview`), tab, and toolbar, sitting right after Notes in the default viewer tab order. A brand-new file seeds itself with a single `- [ ] ` starter line and places the cursor right after it, so typing immediately continues a checklist item instead of starting a blank paragraph.
  - **"☑ Add Task" toolbar button** prompts for a title and appends it as a new `- [ ] ` line.
  - **"☑ Add as To-Do"** on both the launcher item right-click menu and the Folder Browser's file/folder context menu quick-captures whatever's selected as a task, with a `file://` link back to the source item/file appended to the task text.
  - **Distinct paper theme** (`_todo_paper_css()`) styles each task as its own rounded, offset-color pill row rather than plain checklist text — light theme uses a light-grey row background with bold inky-blue (`#0C426F`) text and an offset-grey circular checkbox; dark theme mirrors the same pattern with a dark teal-blue row. A completed task's checkbox fills solid project-green with a white checkmark, and its text dims — styling loosely modeled on github.com/Lordwill1/todo-list, tuned against several rounds of user feedback on shade/weight/contrast.
  - Real DOM classes driving the styling are Muya's actual GFM task-list markup (`mu-task-list-item`/`mu-task-list-checkbox`/`mu-checkbox-checked`), confirmed via a live DOM dump rather than assumed from the generic github-markdown-css convention. The checkbox `<input>` itself is hidden via `opacity:0`+`position:absolute` rather than `appearance:none` (which doesn't reliably suppress native/themed checkbox paint in this Chromium build even with correct selectors), with the visible circle/checkmark drawn on the row via `::before` instead.
  - An "Open in {editor}" footer button mirrors the Notes toolbar's own external-editor button.
- **De-emphasized (dimmed) viewer tabs for content types a project doesn't actually use.** Every viewer tab (Notes/To-Do/Editor/Terminal/Web/PDF/Image/Time) used to render at the same full brightness regardless of whether the current project has any real content of that type. Tabs with nothing for this project now render in a muted `bg_secondary`/`fg_secondary` style (still fully clickable — dimming is cosmetic only, and the active tab is never dimmed) via a new `_viewer_tab_has_content(mode)` check, wired into both `build_main_content()`'s tab-construction loop and `update_viewer_tab_styling()` so a tab un-dims immediately the moment it gains content (e.g. opening a project's first PDF). Checks both the type's session-only open-tabs list (`pdf_tabs`/`image_tabs`/`web_tabs`/`code_tabs`) *and*, since a tab list alone resets when tabs close even though real content still exists on disk, a persistent scan of the project's own launcher items (`_project_has_pdf_launcher()`/`_project_has_image_launcher()`/`_project_has_web_launcher()`/`_project_has_code_file_launcher()`/`_project_has_command_executing_launcher()`, all built on a new shared `_any_launcher_item_matches(predicate)` helper). Notes and To-Do check for genuine saved content (an existing, non-starter-line `todo.md`, or the project note/an other open note actually having text); Terminal checks for a configured console path or a command-executing launcher item; Time checks for a linked Kimai project.
- **Per-project viewer tab order.** Drag-to-reorder on the viewer tab row (previously a single global, machine-wide order shared by every project) is now saved into the project's own config as `viewer_tab_order`, with a fallback chain to the existing global/canonical order for projects that haven't customized it — makes sense now that dimming surfaces which tabs are actually "live" per project, since a project can reorder its own frequently-used tabs to the front independent of any other project's layout.
- **Project mega-menu (☰) reworked**: **A to Z** now sits before **By Color**; Folder Projects, Shared, and Archived — previously three separate columns/blocks — are now stacked into one combined, scrollable column, freeing a slot for a new **Tasks** column. Tasks walks your Pinned then Recent projects and, for any with outstanding to-dos, shows that project's own button followed by each unchecked task as a truncated one-line entry underneath — click the project to open it (jumping straight to a specific task is left for later). Nothing here creates a project's `documents/`/`todo.md` as a side effect of merely opening the menu.

### Fixed
- The new **Docs** shortcut button's icon rendered noticeably larger than its neighboring text-glyph buttons (↑/⌂/↻/⊞/A-Z) in the Folder Browser toolbar — reduced from the app's usual 16×16 icon size to 13×13 to match their visual weight.
- **A pinned default PDF didn't show up on first load, only after switching viewer tabs.** The initial fit-to-zoom for a restored PDF tab was deferred with a 0ms `QTimer.singleShot`, which isn't long enough to guarantee the main window has actually been shown/mapped by the window manager yet — the viewport width read at that point could still be a stale pre-maximize value. Bumped to 500ms, matching the identical (and already-correct) delay the Image viewer's equivalent restore path already used.
- **`./projectflow-nix` (and `shell.nix`) could fail to start entirely after a nixpkgs/Qt upgrade** — `qt.qpa.plugin: Could not load the Qt platform plugin "wayland"`, then `xcb-cursor0 or libxcb-cursor0 is needed`, even though `libxcb-cursor` was already a declared dependency. Root cause: Qt's xcb plugin `dlopen()`s that library at runtime rather than linking it at build time, so being a nix-shell buildInput alone isn't enough — it also needs to be on `LD_LIBRARY_PATH`. Both launchers now export it explicitly (pulled straight from `NIX_LDFLAGS`, which nix-shell already resolves it into) and force `QT_QPA_PLATFORM=xcb` to skip a doomed `wayland` attempt first (no `qtwayland` dependency is declared).
- **The Terminal tab could light up (un-dim) after switching to an unrelated tab, even with no real terminal content for the project.** `build_main_content()` unconditionally seeds `self.terminal_tabs` with a placeholder tab whenever empty, *after* the tab row for that same rebuild pass is already drawn correctly — so the very next `update_viewer_tab_styling()` call (triggered by switching to any other tab at all) then saw a non-empty list and incorrectly un-dimmed Console. Fixed by dropping the `terminal_tabs` open-tab check entirely for this tab's content test, relying only on a configured console path or a real command-executing launcher item.
- **The Editor tab stayed dimmed despite a real, previously-saved code file launcher (e.g. one created via the Editor's own "＋ New File" button).** The open-`code_tabs` session list resets to empty once that tab is closed, even though the file and its launcher item both still exist. Fixed by also checking the project's launcher items for any path matching a recognized code-file extension, alongside the existing open-tabs check.
- **Fixed a real, reproducible layout-runaway bug**: the pinned-projects row's width calculation divided available width by the *configured* `projects_per_row` setting rather than the actual number of pinned buttons — once pinned projects exceeded that setting, each layout pass computed a too-small cell width, forcing the row wider, which fed into the *next* pass, and so on, growing the window's internal content up to Qt's hard size ceiling. Visible as the launcher column/viewer tabs stretching off past the edge of the window, and could end in a crash if a `QWebEngineView` was also active at the time. Fixed by sizing against whichever is larger — the configured column count or the actual number of pinned buttons.
- **The default/fallback project could drift from the real starting template.** `create_default_project()`'s built-in fallback (used only if `examples/` is missing) was missing the `webview_url` the real template ships with, and `get_config_file_to_use()`'s final fallback could land outside `projects/` entirely instead of alongside every other project file. Both fixed.
- Web tabs now load lazily — a project's remembered web content only renders once the Web tab is actually opened, instead of rendering in the background on every launch regardless of which viewer is active.

## 2026-09-15

### Fixed
- **Images pasted into notes could vanish if the note was later edited via Nextcloud's own web Notes app.** Root cause: pasted/dropped images were embedded as inline base64 `data:` URIs directly in the `.md` file (Muya's built-in fallback, since ProjectFlow never configured an `imagePathPicker`) — technically valid markdown, but a genuinely unusual thing for a `.md` file to contain, and Nextcloud Notes' own editor didn't reliably round-trip a huge inline blob on save. Pasted images are now written as real files under a new `images/` folder (fixed location, mirrors the existing `projects/` folder — symlink it to a synced location like Nextcloud if you want images to travel across devices, same trick already used for `projects/`/`notes/`) and referenced with a normal relative path instead, computed so it stays correct even through a symlink into a different sync root. Applies to every place a Muya-edited note gets written to disk, including the Notes Archive, not just the obvious autosave path.
- **A second, related gap found while fixing this**: a relative image reference didn't render at all inside ProjectFlow's own Notes/Markdown editor, regardless of where the image lived — the editor's webview loads with its base URL fixed at its own asset folder, not the note's folder. Fixed alongside the above; also fixes any existing manually-added relative image reference in a `.md` file, not just newly pasted ones.

### Added
- New Help tip (Tips tab) explaining the `projects/`/`images/` symlink-to-sync trick.
- **`Ctrl+Alt+I` to insert an image in the Notes/Markdown editor.** Muya's own built-in shortcut for this is Shift+Ctrl+I, but that collides with Chromium's reserved "open DevTools" accelerator — QtWebEngine swallows it before it ever reaches the page's own JS (confirmed live: no image picker, no DevTools either), so it silently did nothing. `Ctrl+Alt+I` isn't a reserved browser combo, so it reaches the editor and calls the exact same insert action.
- **Sort-by-date toggle for the Folder Browser** (both the main Folder viewer and the Focus-layout Files panel): a "Date"/"A-Z" button next to the tree/grid view toggle switches between alphabetical and most-recent-first, folders and files each sorted within their own group. List view also gains a "Modified" date column.
- **The Folder Browser's current-path label (both panels) is now editable** — click it to type or paste a path and press Enter to navigate there (Escape or clicking away cancels), the same convention as Dolphin/Nautilus/Explorer address bars. Supersedes the plain selectable/copyable version added earlier the same day — click to edit, the full path is pre-selected in a real text field, so Ctrl+C still copies it just as well.
- **"Remove launcher" replaces "Delete" wording** for individual launcher items (right-click menu, the item-edit dialog's delete button and its confirmation prompt, and the compact edit-row icon's tooltip) — "Delete" could read as deleting the underlying file/note/folder itself, when it only ever removes the shortcut. Category-level delete (removing a whole category) is unchanged, since that's a more significant, separate action.

### Fixed
- **Inserting a real photo (not just a small screenshot) into the Notes/Markdown editor could hang the app entirely**, stuck on an empty "Click to add an image" placeholder with no way to recover short of restarting. Root cause: a picked image gets embedded as an inline base64 string before Muya ever touches it, and Muya's own internal insert/render code chokes on a large one — confirmed as low as ~550KB, not just multi-MB files. Large images are now downscaled/recompressed to a small JPEG (max 1200px, client-side canvas resize) before insertion; small images are unaffected.
- **Two real app-crashing bugs found while building the sort-by-date feature**, both from the same underlying gap: `folder_current_path`/`launcher_folder_current_path` can be set before the Folder Browser has ever actually been opened this session (e.g. from a project's pinned default folder), while the cached directory scan behind it doesn't exist yet — first surfaced as `sorted(None, ...)`, then, after that fix, as a plain `AttributeError` on the still-unset scan-cache attribute. Both reachable only via the new sort-toggle button, the one thing that re-renders from outside the normal "populate this side" path. An uncaught exception here crashes the whole app (PyQt6 aborts the process on an exception escaping a Qt slot) without necessarily printing the traceback — diagnosing the second one needed an explicit `try`/`except` with `traceback.print_exc()` added temporarily to actually see it. Both fixed; nothing cached yet is now a safe no-op instead of a crash.

## 2026-09-14

### Added
- **Sharing projects with a collaborator**: a `.projectflow` folder-project can now be manually labeled "👥 This is a shared project" in Project Settings. Shared projects get a 👥 badge wherever they're listed (Folder Projects, the new "Shared" mega-menu column, title-bar search — which now also indexes folder projects by name) and a safeguard: launchers that run a command (aliases, terminal, rsync, npm, etc.) ask for confirmation on an untrusted shared project before running, with a one-time "Trust & Run" (or a proactive "Trust this shared project" checkbox) to stop asking. Trust is stored locally per machine, never in the shared file itself.
- **Automatic path fallback for shared-project resources**: if a launcher item's absolute path doesn't exist (e.g. two collaborators sync the same folder to different absolute locations), ProjectFlow now tries re-anchoring it onto the project's own current folder path automatically — no manual path-mapping entry needed.
- **Mobile app: offline-friendly link/note pushes**. Sharing a link or a text snippet into a project (via Android's Share sheet) while offline now queues the action locally instead of failing outright — a "📤 N pending · Retry" pill in the header shows what's queued and lets you retry manually, and the queue also flushes automatically ~1.5s after connectivity returns (via `@capacitor/network`) or on the next app start. The project list is now cached locally too, so there's something to pick a target project from even with no connection. Queued operations replay the same fetch-then-save logic used when online, so there's no risk of clobbering a conflicting edit made elsewhere in the meantime.
- **Mobile app: "📋 Paste Text or Link" button**, for content that's awkward to Share directly — e.g. text copied out of WhatsApp/Signal, which don't hand off cleanly through Android's system share sheet. Paste into a small box and pick a project the same way a Share would; works identically online or offline (including queuing).
- **Mobile app: feedback banner when a queued item stays stuck.** Previously "N pending" could sit there indefinitely with no explanation. A retry attempt (manual or automatic) that leaves an item stuck on a per-resource failure — most commonly a Nextcloud file lock, found live while testing this feature — now shows a dismissible banner naming the affected project(s) and suggesting a lock check, instead of a silent, unexplained pending count. Doesn't fire during a genuine offline stretch, since the existing offline pill already covers that case.

### Fixed
- **Mobile app: queued note pushes were missing their horizontal-line separator on sync.** A `---` line directly under existing text is parsed by Markdown as a heading underline, not a horizontal rule, unless a blank line separates it from the text above — the queued/pushed note block now includes that blank line.
- **Mobile app: the offline queue could get stuck showing "pending" forever**, for two separate reasons: overlapping flush attempts (e.g. a manual Retry tap racing the automatic reconnect flush) could re-process the same items concurrently, and a single item that failed for a real, non-connectivity reason (e.g. a locked file on the server, HTTP 423) blocked every other queued item behind it instead of being retried on its own while the rest went through. Both fixed — flushes are now serialized, and a per-item failure no longer blocks the rest of the queue.
- **Baloo tag name was wrong for every folder project**: the "Tag files in this project with Baloo tag '...'" button (and the Tagged Files feature it feeds) showed the literal tag `.projectflow` instead of the project's actual name, since the tag-naming logic derived from the config filename — which for a folder project is always literally `.projectflow`. Now uses the project's own name (falling back to its parent folder name) for these projects instead.
- **Alias quick-jump buttons (Terminal toolbar) didn't `cd` for a directory-only alias**: clicking one for an alias like `android /home/tony/Android` pasted the raw path into the terminal and pressed Enter, which bash tried to run as a command instead of `cd`ing into it (`bash: /home/tony/Android: Is a directory`). Every other alias code path (the generated shell alias file, the launcher item itself, opening externally) already treated a bare directory as an implicit `cd` — this was the one place that didn't. Also added a live "Resolves to: cd ..." preview in the Add/Edit Item dialog for alias items, since the stored value never shows a literal `cd` for this common case.

## 2026-09-13

### Added
- **Folder location shortcuts**: both folder-browsing surfaces (the main Folder viewer and the Focus-layout Files panel) now show a small row of quick-jump buttons above the toolbar for a project's "key locations" — auto-derived from the project's own `file_manager`/`dolphin` launcher items (no new config to set up), capped at 5. Useful for projects whose files live in more than one folder (e.g. a main working folder plus a separate documents/resources folder). The project's own pinned default folder is always included first as "Project Home", and whichever button matches the folder you're currently browsing lights up, updating live as you navigate.

## 2026-09-11

### Added
- **Website title field in Kickstart**: the "Website" section now has a title field (defaults to "Project website") alongside the URL, used as the display name for the "Open Website" launcher — useful for naming it something like "Google Project website" on a project with more than one site.
- **Save feedback for the Notes and Code Editor Save buttons**: the button's own text now briefly turns green with a "✓ Saved" label for ~2 seconds after any save (autosave or manual click) — just the text color, not the whole button, and with no separate status-bar message alongside it, to keep this from being distracting during active editing.

### Fixed
- **Kickstart's "Set as pinned Web URL" (and Project Settings' "Default Viewer Tab") silently failed to switch the viewer.** The pinned default was saved correctly to disk, but the viewer itself stayed on whatever it was already showing — a regression from the 2026-09-09 fix that stopped unrelated background refreshes from resetting the active viewer, which also (unintentionally) blocked these two places from applying a *deliberate* pin change immediately. Both now switch the viewer the moment you set the pin, same as before.
- **"+ Add" (quick-add launcher) was a dead end on a brand-new project with no categories yet** — it just told you to go create a category first via Edit mode. It now auto-creates a starter "Resources" category and adds your item straight into it.
- **A new project's website still opened to Wikipedia even after pinning your own site via Kickstart.** The pinned URL saved correctly, but it was only ever used as a fallback for when no web tab already existed — and the template's own Wikipedia link had already become a real tab on the very first load, so it kept winning on every reopen. Checking "Set as pinned Web URL" now replaces the project's web content outright instead of leaving the old one in place to shadow it.

## 2026-09-09

### Added
- **Monaco Editor backend for the Code Editor**: a new "Code Editor Backend" dropdown in Settings → Applications lets you switch the internal Editor tab from CodeMirror 6 (still the default) to Monaco — the open-source editor component that powers VS Code. Adds in-file JS/TS hover, autocomplete, and signature help, plus CSS/JSON syntax validation, on top of the same syntax highlighting/folding/bracket-matching/multi-tab feature set CodeMirror already provides; the four custom keyboard shortcuts (Ctrl+G goto-line, Ctrl+D copy-line-down, Ctrl+K cut-line, Ctrl+S save) work identically in both. JS/TS semantic error-checking is deliberately left off, since each Editor tab is a standalone file with no project context to validate against. Vendored fully offline (no network dependency at runtime) under `assets/monaco/`; falls back to CodeMirror automatically if the assets aren't present.
- **Drag-to-reorder whole categories**, and a reversible **"Move to Docs"/"Move to Resources"** toggle for a whole category (right-click the category header, edit mode for reordering). Moving to Docs is non-destructive — the category keeps its own name and items, it's just pooled into the Docs bucket for display; toggling it back puts it straight back in Resources.
- A second **Save button at the bottom of the Project Settings form**, since the title-bar one can scroll out of view on a long form. Both buttons save identically, and both now show an "(unsaved changes)" indicator whenever a field has changed since the last save or project load — since saving no longer navigates away from the form, this makes it obvious when a further edit needs saving again.
- **Heading colors in the Notes/Markdown editor**: H2 through H6 each get their own accent color (H1 stays neutral), sourced from the [Open Color](https://yeun.github.io/open-color/) palette (`assets/open-color.css`). Applies everywhere Muya is used — the Notes panel and viewing any general `.md` file. Customizable per level in a new **Themes tab** in Settings — pick a hue (or "None" to disable that level); the light/dark shade is always chosen automatically for readability.
- **New "Themes" tab in Settings**, splitting appearance settings (Theme, Muya Heading Colors) out of the main Settings tab.

### Changed
- Launcher items no longer open when clicked while editing a project — a status-bar hint suggests exiting edit mode instead. Dragging to reorder/move items is unaffected.

### Fixed
- **Mobile app: project names cut off at the top in the "All Projects" list.** Vertical centering relied on `line-height` alone, which some WebViews render inconsistently for `<button>` elements — switched to flexbox centering (`display: flex; align-items: center`) instead, which computes position from the button's actual content box rather than font line-height metrics.

## 2026-09-08

### Added
- **Local automated backup**: a new "Backup" section in Settings lets you point at a backup directory and enable a once-per-day automatic zip backup of your project configs, notes, and app settings, taken at startup and skipped if that day's backup already exists. A "Backup Now" button creates an additional timestamped snapshot on demand in a `snapshots/` subfolder. Added after a Nextcloud sync issue briefly caused real project data loss — an unreachable backup directory always surfaces a visible warning (throttled to once per day for the automatic check) rather than failing silently, since a backup feature that fails quietly would defeat its own purpose.

### Fixed
- **Active viewer resetting on unrelated actions**: editing the project's notes (or any other viewer tab), then clicking something completely unrelated like the footer's "▲/▸ Projects" toggle, could silently snap the viewer back to the project's pinned default (or plain "Web") — because the active-viewer-tab state had no protection against the app's frequent incidental UI refreshes, unlike similar state (the code editor session, launcher tab defaults) that had already been fixed this way. Two independent causes, both fixed: the reload logic that re-applies the pinned default now only runs on a genuine project switch, and restoring a remembered Web tab's content during a rebuild no longer forces the viewer into Web mode as a side effect. The active viewer now stays put through any refresh that isn't an actual project switch.

## 2026-09-07

### Added
- **Rename** right-click action on files/folders in every folder-browsing panel (tree and icon-grid, both sides) — prompts for a new name, refuses on a name collision rather than overwriting.
- **Add Baloo Tag** right-click action on files/folders (shown only when the Baloo Tags integration is enabled in Settings) — prompts for a tag name, pre-filled with the current project's own derived tag, and applies it via the existing xattr-tagging mechanism.
- **"Open This Folder in Right-Panel Viewer"** on the left Quick File Browser Panel's empty-space right-click menu, for folders that contain only files (nothing to right-click for the existing per-item version of this action) — sends the currently-browsed folder itself to the right-hand Folder viewer.

## 2026-09-06

### Added
- **Image insertion in the Notes/Markdown editor**: registered Muya's `ImageEditTool` plugin (previously missing, so selecting text and pressing Ctrl+Shift+I — or the picture icon in the floating selection toolbar — inserted a blank, unfillable image placeholder). The "Embed link" tab lets you paste an image URL or local path; the "Select" tab's "Choose Image" button now opens a real native file picker and embeds the chosen image as a base64 `data:` URL (the same embedding already used for pasted clipboard images — no filesystem path is available from a browser file input, so this was the correct fix rather than a workaround).
- **Immersive view for Zen mode (`Ctrl+F11`)**: on top of the existing launcher/notepad column collapse, Zen mode now hides essentially all remaining chrome — every title-bar button except the project title, the footer, the Projects section, the viewer mode-tab row, and every per-viewer toolbar/tab-strip/footer — leaving just the project title and the raw active viewer content. A small "✕ Exit Immersive" button appears top-right as the way back, in addition to `Ctrl+F11` itself.
- **Icon-only "Files" viewer button**, sitting between Time and the Settings cog, gives direct access to the main Folder viewer (`column2_mode == "folder"`) — previously only reachable indirectly (a `dolphin`/`file_manager` launcher click, "Add to Project" flows, or as an internal fallback). Kept icon-only rather than a full text tab so it doesn't crowd the row of real content-type tabs.
- **"Open in Right-Panel Viewer"** right-click action on folders in the launcher-column Quick File Browser Panel, sending that folder to the Folder viewer on the right.
- **File copy/move in the folder browser**: a Dolphin-style "Copy to..."/"Move to..." right-click action (opens a folder picker, then copies/moves the item there) on every folder-browsing panel, plus real drag-and-drop — drag a file onto a subfolder in the same listing, between the left Quick File Browser Panel and the right Folder viewer (now that they browse independently, see below), or to/from an external file manager like Dolphin — and a "Copy Here / Move Here / Cancel" popup appears at the drop point. Both share one collision-safe copy/move helper (guards against dropping a folder into itself, prompts before overwriting an existing item).
- **Independent left/right folder navigation**: the left Quick File Browser Panel and the right main Folder viewer can now browse two different folders at the same time, instead of always mirroring each other. This was the prerequisite for genuine cross-panel drag-and-drop above — previously a drag "between" the two panels was really a drop onto a second view of the identical folder.
- **Drag-to-reorder the Launcher Tab Bar (Docs/Resources/Files/Apps) and the viewer tab row (Notes/Editor/Terminal/Web/PDF/Image/⏱ Time)**: drag any tab onto another to reorder the row, the same way browser tabs reorder — a plain click still switches tabs as before. The order is a per-machine preference (used across every project, not stored per-project), with a small "↺" button next to each row's pin button to reset back to the default order. Modeled directly on the existing color-swatch strip's own drag-reorder mechanism.

### Fixed
- **Ctrl+S no longer gets hijacked by the Edit Project/Save toggle.** Pressing Ctrl+S while editing a note or a file in the code editor now saves that document directly; the project-settings save/toggle only fires when no document is open for editing, and even then only *saves* an already-in-progress edit session — it no longer silently *enters* edit mode the way it used to.
- **Folder-browser hover color**: hovering a folder item's blue icon used to make it visually disappear, because the hover background (`bg_button_hover`) was the exact same blue (`#3498db`) as the hand-drawn folder icon in light theme. Added a dedicated neutral-grey `bg_list_hover` theme key for the folder tree/icon-grid views specifically (main Folder viewer + the launcher panel's copy), leaving the general button-hover blue untouched everywhere else.
- **Folder drag-and-drop crashed on every drop and never started dragging in the icon-grid view.** The icon grid needed `setDragDropMode(QAbstractItemView.DragDropMode.DragDrop)` explicitly — `setDragEnabled`/`setAcceptDrops` alone left the drag never actually starting in `IconMode`. Separately, every drop crashed with `AttributeError: 'QDropEvent' object has no attribute 'globalPosition'` (unlike `QMouseEvent`, `QDropEvent` has no such method) — fixed by mapping the event's local position to global manually. Both confirmed fixed via live testing.

## 2026-09-04

### Added
- **The Application dropdown in the Add/Edit Launcher dialog, and Settings' "Default Launcher" field, now list every registered handler** — built-in, simple, complex, and custom — not just entries in `icon_preferences.json`. Previously several complex handlers (`terminal_cmd`, `ssh_cd_npm`, `rsync_backup_id`, `rsync_backup_id_port`) and any newly-added custom handler were invisible in the dropdown until an icon was also registered for them, usable only by typing the name manually with no indication that was necessary. New `_all_launcher_app_names()` helper unions all four handler sources.
- **`icon_preferences.json` gained a "System Default (xdg-open)" entry** for the built-in `default` handler, matching `browser`'s existing one.
- **Help → Handlers: a full worked example of building a custom handler** — walks through creating `gmail_msgid`, a handler that opens a specific Gmail message by its Message-ID (a companion to the existing Thunderbird `mid:` example), including a plain-English explanation of the shell command, registering an icon for it, and end-to-end testing with real screenshots. Help → Introduction gained a short pointer to this section.

### Changed
- **Help → Launchers** gained a screenshot section; `help/shell.html`'s `h3` headings now use the same color as `h2` for closer visual consistency between heading levels, and gained a `.helpImgDefault` sizing class for narrower inline screenshots (used by the new Handlers walkthrough).

## 2026-09-03

### Added
- **Logo header on every Help tab** — each `help/tabs/*.html` fragment now opens with a `.helpHeader` (logo + `<h1>`) instead of a bare heading, and `help/shell.html` gained matching table styles (`table`/`th`/`td`, a subtle header-row background, a `.viewer` column style) for the Viewers tab's new "Viewer Technologies" in-depth reference section (renders/architecture per viewer, ported from `docs/technologies.md`).
- **Help → Introduction rewritten**: expanded philosophy/goal/problem/solution framing, a "Projects" examples list, an "Inspiration" section citing prior art on context/activity-oriented desktops (LWN, ACM, Nepomuk), a "ProjectFlow formats" summary (Markdown notes, JSON configs, portability, resource storage), and an "Alternative and complementary approaches" reference list (other project-management tools/paradigms).
- **Help → Launchers** gained a note on the Documentation/Resources tab split and a new "Files" section documenting the launcher column's file browser and Templates-directory tip.
- **New "Code Editor Extensions" setting** (Settings dialog → Settings tab) — a comma-separated list of extra file extensions (e.g. `vue,rs,go`) that route into the built-in code editor, on top of the existing built-in set (`.py`/`.js`/`.css`/`.php`/`.html`/`.htm`/`.json`/`.txt`/`.nix`). Extends rather than replaces the built-in set; an added extension with no matching CodeMirror language package still opens fine as plain text with line numbers.
- **Two "ttyd not found" warnings** for when the Terminal Backend setting is explicitly set to "Real terminal via ttyd" but the `ttyd` binary isn't on PATH — previously this silently fell back to the Jupyter console with no indication anywhere why, which looked like the setting just didn't work. Settings → Applications now shows a live warning under the dropdown (checked on every selection change, before saving); the Terminal tab itself shows a persistent banner above the fallback console when the saved setting is affected. "Auto" mode is unaffected — silent degradation is its whole point.

### Changed
- **"Console Backend" setting relabeled "Terminal Backend"** (Settings → Applications) — matches the Terminal viewer tab's own name; the underlying setting key (`console_backend`) is unchanged.
- **`docs/formats_portability_security.md`** — a written summary of the project's recurring tactical decisions around file formats (markdown notes, JSON configs), portability (relative paths, path-mapping-as-fallback-only, per-machine vs per-project settings), and security safeguards (why risky launcher types like `alias`/`run`/`rsync_backup`/terminal are treated as no riskier than any other desktop app, the "Open All" opt-in + confirmation guards, ttyd's loopback+origin-check binding and process lifecycle, Baloo's merge-only tagging).
- **`docs/technologies.html`** — a plain-language HTML version of `docs/technologies.md`'s viewer-technology reference table, with implementation-level jargon trimmed for a less technical audience.
- **Code Editor keyboard shortcuts**: Ctrl+G now goes to a line (was Ctrl+Alt+G — find-next/previous moved to F3/Shift+F3 only), Ctrl+D copies the current line down, and Ctrl+K cuts the current line (nano-style) — all wired via a `Prec.highest` override in the vendored CodeMirror bundle so they win over CodeMirror's own defaults. Copy-line-down replaces the previous multi-cursor "select next occurrence" binding on Ctrl+D.
- **External links clicked inside Help, Notes, or the Editor now open in the system's default browser** instead of silently doing nothing (`target="_blank"` links) or navigating that surface away from its own content (plain links). New `ExternalLinkPage` class handles both the context-menu/new-tab case and plain in-page clicks, and relabels the right-click "Open link in new tab/window" entries to "Open in external browser" to match what actually happens.
- **Help button moved from the footer to the title bar's top-right**, next to Edit Project, with new theme-aware circled-question-mark and outline-pencil icons replacing the ❓/✏️ emoji.
- **Clicking the Files or Apps launcher tab while in edit mode now shows an explanatory message** instead of silently doing nothing — both tabs have nothing meaningful to render while editing, which previously just looked like an unresponsive tab.
- **Help → Handlers**: removed a duplicate "Browser" entry (previously listed as both Simple and Built-in), added a Terminal technology write-up (ttyd/xterm.js, with links and the actual security guardrails), and added a ProjectFlow row to the Viewer Technologies table.
- **Notes editor and Editor keyboard-shortcut reference tables** added to Help → Viewers.

### Changed
- **Help tabs reordered/renamed**: the old "Examples" tab is now "Handlers" and moved to sit right after Viewers; "Use Cases" is now "Example".
- **Dark theme's viewer-tab-row greens (`bg_green_1`–`bg_green_4`) desaturated** to match the launcher tab row's own subdued blue-grey (`tab_launcher_resting`/`_active`) — the previous, more saturated greens read as noticeably brighter/more vivid sitting next to the blue row. Lightness stops (the actual active-vs-resting selection cue) are unchanged, only saturation came down.
- **Notes' light-mode paper theme now matches the Help viewer's light palette; Help's dark mode now uses Notes' dark palette** for its page/card/text colors — a preference for mixing the better-liked half of each theme, scoped to just that trio of colors so neither viewer's other accent colors (headings, code, links, badges) moved.
- **`README.md` rewritten** to match the in-app Help → Introduction content (retitled "About ProjectFlow"), with Installation instructions kept near the top and a new "Further information" section linking out to the individual Help tab files.
- **Copyedit pass across all Help tabs** — fixed typos, a few broken HTML markup issues, and some technical inaccuracies (e.g. an `alias` example that was missing its required `cd` keyword).

### Fixed
- **"+ Add"/"Remove Selected" buttons visually overlapping the Path Mappings table** (Settings → Settings tab) — the table used the default `Expanding` vertical size policy with only a min/max height range, so it stretched to fill whatever extra space the surrounding form row gave it, leaving a blank strip inside its own border that the buttons sat directly against. Now sized to a `Fixed` height matching its actual row count, recalculated whenever a mapping is added or removed.
- **Crash ("fatal error and was closed") when switching Notes, Web, or Editor tabs.** `_activate_notes_tab()`/`_activate_web_tab()`/`_activate_code_tab()` all defer the real tab switch through one or two async `runJavaScript` round-trips (flushing unsaved content, capturing cursor position) before calling into `_do_activate_*_tab(index)` — if another tab was closed while that round-trip was still in flight, the tab list could shrink out from under the captured `index`, raising `IndexError`. Because that exception escapes inside a `runJavaScript` callback rather than a normal Qt signal/slot connection, PyQt6's default behavior is to call `qFatal()`/abort the whole process instead of just printing a traceback — confirmed via a `coredumpctl` backtrace matching the user's own terminal-printed traceback and native crash dump exactly. All three `_do_activate_*_tab()` methods now clamp `index` to the current tab-list length on entry (or return early if the list emptied out), rather than trusting a possibly-stale value.

## 2026-09-02

### Added
- **Redesigned the Help viewer as a file-based, multi-tab `help/` folder** — replaces the old Python-generated README+EXAMPLES.html 2-tab page. `help/shell.html` is a master page with a shared "paper card" CSS design system and theme-color placeholders (substituted the same way the Muya/CodeMirror editor shells already are); every `help/tabs/*.html` file becomes its own tab, auto-discovered by directory listing — no manifest, no code change needed to add, rename, or remove a tab. Ships with 8 tabs: Introduction, Launchers, Viewers, Integrations, Settings, Examples (the old launch-handler reference, ported into the new shared design), Use Cases (a worked example: setting up a Personal Website project end to end), and Tips (short callouts, e.g. using the Files launcher's "New from Template" action). Tab switching stays pure CSS (no JavaScript), deliberately avoiding a `fetch()`-against-local-file `Chromium` restriction that a JS-driven design would have risked.
- **Small "+" icon button on every category header** (Resources tab, Docs tab, and Standard layout's plain/grouped views) — adds a launcher straight into that category, instead of the header's own "+ Add" always targeting the first category and needing a manual drag afterward. Correctly lazily creates the real "Documentation" category on first use for the pooled Docs bucket, mirroring the existing edit-mode "Add Entry" button's own handling of that case. Excluded on the AI bucket, which has no real category to add into.
- **Per-project "Tag files in this project with Baloo tag '{name}'" button** (Project Settings → new Integrations section) — tags this project's notes file plus every existing local file/folder any of its launcher items reference, a deliberately richer sweep than the global "Create Baloo tags for all projects" button (which stays notes-file-only).
- **New "Integrations" section in Project Settings**, consolidating Kimai Project ID, the new per-project Baloo tag button, and Desktop Menu Entry (moved from its own standalone block) under one heading — mirrors the global Settings dialog's own Integrations tab naming.
- **Both Baloo-tagging buttons (global and per-project) now show a results dialog** listing exactly what got tagged/skipped/failed, not just a status-bar count.
- **Shell-name shadow guardrail for the alias launcher type** — warns (live, as you type, and again on save) when a new alias's name shadows a real shell builtin, keyword, or command (checked against the real shell via `type -t`, not a static list). Fixes a real footgun: naming an alias `cd` silently breaks every later bare `cd <dir>` elsewhere in the same shell, since bash appends the real argument onto the alias's own command. Existing aliases you're redefining (e.g. `ls` → `ls -altr`) are never flagged.
- **"+ Add to Project" footer button on the Notes tab** — an arbitrary note opened via the Notes tab (not the project's own note) can now be added as a launcher item to the currently open project, same as every other viewer already offered.
- **Notes Save button**, next to the Editor's own — Notes now autosaves on a deliberately lazy 15s interval (down from ~1.2s) to reduce the odds of two autosaves clashing when the same note is open in several tabs or on different devices via Nextcloud sync; the Save button covers the resulting gap with both an explicit immediate-save action and a passive "is everything saved?" indicator (muted/grey while clean, bold once dirty). Closing the app now also does a best-effort flush of both Muya sessions (general viewer + Notes) before quitting.

### Changed
- **"Tagged Files" category color changed from purple to KDE's Breeze blue (`#3DAEE9`)** — the previous purple read as too dominant/attention-grabbing for what's meant to be a secondary, supplementary category.
- **Project Settings**: "Console Path" relabeled "Terminal Path"; "Default Viewer" relabeled "Default Viewer Tab" and reordered to sit after "Default Launcher Tab"; per-project Terminal and Browser Links overrides removed in favor of always using the global Settings values (existing projects that already had one set keep honoring it — there's just no UI left to set or clear one).
- **"+ Add" and the per-category "+" buttons now use the same darker blue as the Docs/Resources/Files/Apps tab row** (`tab_launcher_resting`/`_active`) instead of green — reads as visually related to "add a launcher" rather than an arbitrary color. The "☰ Group" toggle, which shared the same green style, is unaffected.
- **New project template minimized** — a freshly created project (via "New Project" or "Make Project") now starts with just two launchers, Home (Places) and Wikipedia (Websites), instead of the previous, more crowded default set. When Kickstart is invoked right after (the normal flow for a folder-linked project), these placeholders are cleared first so Kickstart's own reviewed selections aren't left sitting alongside them.
- **Notes tab strip: the pinned "Project Note" button now always shows its label** — merged the icon and text into one permanent button instead of the label living on a separate tab-group entry that only rendered once more than one tab was open (and vanished again after "Close All", leaving no "Project Note" text visible anywhere). The icon also switches to a white variant when the button is active, for contrast against its green fill.

### Fixed
- **Baloo-tagged files that were already a real launcher item in the project showed up twice** — once under their real category, once again under "Tagged Files". `get_tagged_files()` now excludes any tagged path that already matches a launcher item's path elsewhere in the project.
- **Notes/Documentation markdown editor was nearly unreadable in dark mode** — Muya's bundled `core.css` hardcodes its own `:root` CSS custom properties for text color (`--editor-color`, `--editor-color-80` for headings, etc.) to a light-theme palette, and `.mu-container` applies them directly to every paragraph/heading, silently overriding the app's own `body { color }` rule. `_notes_paper_css()` now also injects a dark-mode `:root` override (body text, headings, blockquotes, tables, code blocks, the floating format toolbar, and links) whenever the theme is dark; light mode is untouched since Muya's own defaults already read fine against the light paper background.
- **Switching Editor (code) or Notes tabs reset the cursor to the top of the file/note**, discarding your place — annoying mid copy-paste between files. Both editors now capture cursor position (and scroll offset) when you switch away from a tab and restore it when you switch back, independent of whether that tab had unsaved changes (moving the caret alone doesn't set either editor's dirty flag, so this is captured unconditionally, not just as a side effect of the existing unsaved-content flush). The Code Editor uses CodeMirror's own selection/scroll state directly (`CodeTabState.view_state`); Notes uses Muya's `getCursorOffset()`/`setCursorByOffset()` API, which round-trips a source-mode `{line, ch}` position through the markdown text itself so it survives Muya's full-document reload on every tab switch. Both are session-only — never written to the project file.

## 2026-09-01

### Changed
- **"Open All" category-header button is now opt-in per category, off by default — including Documentation.** A single click firing every item in a category is a real footgun now that `alias`/`run` launcher items can execute arbitrary commands, and nothing enforces that only "safe" items live in any given category. Toggle it on/off via the category header's right-click menu (new "⚡ Enable/Disable \"Open All\"" entry, alongside the existing Rename/Delete). Even once enabled, opening a category whose items include any command-executing type (`alias`/`run`/`terminal`/`ssh_session`/`npm`/`directorydev`/`rsync_backup*`/a custom `"type": "shell"` handler) now shows a confirmation naming exactly what will run before proceeding — websites/docs/images still open with no extra prompt. Fixed a pre-existing dormant bug as a side effect: right-click Rename/Delete on the Group-by-Type Docs bucket header previously silently no-op'd for any project whose Documentation category isn't literally named "Docs".

### Added
- **Pinned "🏠" quick-jump button, always the first item in the Notes tab strip (Focus layout)** — jumps to (or opens) this project's own note, reusing an already-open project-note tab rather than creating a duplicate. Previously the only way back to the project note with several others open was scanning the launcher column's Docs section for the pinned notes entry, which also always opened a redundant new tab even when the project note was already open. The toolbar's existing "🏠 Project Note" button now shares this same reuse-aware logic instead of its old in-place-navigation approach, which used to silently discard whichever note the active tab had been showing.
- **"+ Add to Project" button in the PDF, Web, Image, Editor, and Folder viewer footers** (main Folder viewer and the launcher column's Quick File Browser Panel both included) — adds whatever's currently showing (the loaded PDF/image/code file, current folder, or web viewer's URL/local HTML/markdown file) as a new launcher item in the currently-open project. A small dialog lets you edit the display name and pick a category — including "Documentation", offered even before that category has ever been created for the project.
- **New `run` launcher type**: point it at a script/command (e.g. `~/Programs/nixupdate.sh --check`) and it opens in the built-in Terminal viewer by default, landing in the script's own directory before running it — a small "$_" icon next to the item opens it in an external terminal instead. Selectable from the "Application" dropdown in the Add/Edit Item dialog, same as any other app type. Deliberately not wired into the shell-alias file/`projects/aliases.json` system — it's a per-launcher convenience, not something meant to be `source`d into a shell profile.
- **`alias`-type launcher items now default into the built-in Terminal viewer too**, with the same external-terminal "$_" icon — previously they always spawned an external terminal with no built-in alternative at all. Unlike every other internal/external inversion in this app, this applies in **both** Standard and Focus layout (not just Focus) since the Console tab exists in both, and there's no viewable-content distinction to invert for a launcher whose whole job is running a command.

### Fixed
- **Code Editor tab labels now disambiguate same-named files from different folders**: two open tabs both named `default.txt` (from different directories) used to show identical, indistinguishable "default.txt" labels in the tab strip — each now gets its immediate parent folder name prefixed (`gtr/default.txt` vs `folder2/default.txt`) whenever another currently-open tab shares its basename.

## 2026-08-31

### Added
- **`.nix` files now open in the internal code editor by default**, alongside the existing `.js`/`.py`/`.html`/`.css`/`.php`/`.json`/`.txt` set — added to `_CODE_ROUTE_EXTENSIONS` and the Editor toolbar's "Open" file-picker filter. No CodeMirror language package is vendored for Nix, so it renders as plain text with line numbers, the same fallback `.txt` already gets.

### Fixed
- **Terminal "+ New Terminal" button now actually opens a new tab when the target folder already has one open**, instead of silently switching to the existing tab there. `_open_terminal_tab()` gained a `force_new` parameter — the toolbar's "+ New Terminal" dialog now passes `force_new=True`, matching what its own tooltip/docstring already promised ("always opens a genuinely new tab") but the implementation didn't actually do, since it went through the same cwd-reuse check every other "open a terminal here" call site uses. Log-tailing, launcher-item routing, and startup restore all keep the reuse behavior unchanged.

## 2026-08-30

### Changed
- **Desktop and mobile app icons swapped repeatedly while trying candidate designs** — `assets/project-flow.svg`, then `assets/flow-8b.svg`, then `assets/diffusion-9a.svg`, then a revised `assets/flow-8b.svg`, then `assets/flow-8c.svg` (which builds the rounded/circular background — `rx="32" ry="32"` — into the source file itself, rather than needing it patched on afterward like flow-8b's revision). The flow-8c swap was also transferred to a connected Android device end-to-end via `./deploy_mobile.sh` (versionCode 16→17) to check the icon on-device, not just render a desktop PNG. Followed immediately by `assets/flow-8d.svg` (same rounded-background structure as 8c, different gradient — a red→dark-green→bright-green sweep instead of 8c's blue→green two-stop), also transferred to device (versionCode 17→18). Then `assets/flow-8e.svg` (adds a white-to-transparent radial highlight behind the central mark, on top of 8d's dark-green→bright-green gradient), also transferred to device (versionCode 18→19). (kept in `assets/` as separate working-copy source files, distinct from `icon.svg`, the name the rest of the pipeline actually references — each edited in place by hand between tries, so the file on disk today is not the same as what was backed up under its own name). Each swap: copy the candidate over `assets/icon.svg` and `mobile/app/resources/icon.svg`, regenerate `assets/icon.png` and the installed KDE `hicolor` icon-theme files (`~/.local/share/icons/hicolor/{scalable,256x256}/apps/projectflow.{svg,png}`) via `rsvg-convert`, `kbuildsycoca6 --noincremental` to refresh KDE's icon association cache. Mobile's `versionCode` bumped once per swap (10→11→12→13→14→15) so Android's icon cache doesn't serve a stale bitmap on the next install (see 2026-08-28's icon-caching fix) — the mobile PNGs themselves still need `./deploy_mobile.sh` to actually regenerate (requires a connected device), not done here. A running desktop instance won't pick up any of these until restarted (`QMainWindow.setWindowIcon()` only reads the PNG once at startup). Starting with the flow-8b→diffusion-9a swap, the outgoing icon.svg/icon.png/hicolor-svg are copied into `assets/icon-backups/` (named after the candidate being replaced, `-v1` suffix added retroactively once a same-named file got revised and swapped back in a second time) before being overwritten, so an earlier look can be restored without regenerating from git history — the very first swap (project-flow.svg → flow-8b.svg) predates this and has no backup beyond its still-intact source SVG. `flow-8b.svg`'s background rect (previously a plain sharp-cornered `64x64` square) was then rounded to its maximum extent — `rx="32" ry="32"`, which for a `64x64` square makes it a full circle inscribed in the canvas — leaving the icon's four corners transparent rather than white; `rsvg-convert`'s PNG output is transparent by default outside a shape with no explicit background fill, confirmed via pixel inspection (`(0,0,0,0)` at the corner, opaque at center).
- **Icon iteration continued past flow-8e** into a different "corner-brackets around window panes" concept: `flow-8g.svg` shipped its first pass with no background fill at all and two of its four corner brackets at 30% stroke-opacity — fine at full size, but at taskbar size (~22-24px) it collapsed into a barely-visible blue blob, confirmed by rendering at 16/22/32px. Fixed in place by adding a white rounded-square background and bringing both faint brackets to full opacity. `flow-8h.svg` repeated the same concept with a background included, but two corners were deliberately left at ~9-12% opacity — legible at 32px but nearly invisible at 22px, leaving a visibly lopsided icon (rejected). `flow-8i.svg` fixed the recurring "too circular" feedback on the background — corner radius reduced from a full circle (`rx="32"`, half the icon's size) to a rounded square/"squircle" (`rx="14"`) — then had its own two faint corner brackets converted from low-opacity strokes to solid, fully-opaque pastel tints (light blue/light green, matched to the lightness of the existing pale-blue window-pane rectangle) so all four corners stay legible at small size, and had its two center rectangles re-centered vertically (a direct Inkscape edit to `assets/icon.svg`, mirrored back into `flow-8i.svg`). This final version shipped to both desktop (`kbuildsycoca6 --noincremental`) and mobile (`./deploy_mobile.sh`, versionCode 19→20).
- Added `docs/icon-development.html` — a self-contained, theme-aware timeline of all 12 icon candidates from this and earlier sessions (thumbnail + one-line verdict each), ending on the currently-shipping icon.
- **The Projects-section visibility toggle moved from a bare-chevron icon button in the title bar to a labeled "▸ Projects"/"▲ Projects" button in the application footer**, at the far left before the "ProjectFlow" label — opposite the "⚙️ Settings" button on the far right, and styled like the other footer buttons instead of the title bar's small icon-only buttons. Closed state shows a right arrow; open state now shows an up arrow instead of the previous down arrow.

### Added (uncommitted from earlier this session)
- **Hideable Projects section**: a new `show_projects_section` setting (default `true`) hides the always-visible Projects-section project switcher (mode buttons, color strip, project grid) to save vertical space, now that the Project mega-menu (☰) can fully replace it for switching projects. Toggleable via the footer button above or a checkbox in Settings → Settings tab. `populate_projects()` and the widgets it touches (`projects_layout`/`color_strip_widget`/`color_sort_btn`) are now explicitly reset to `None` on every rebuild rather than left as stale references, since the mega-menu's own "Set Color"/"Clear Color" actions can still call into them while the section is hidden.
- **Mega-menu (☰) gained a small, de-emphasized Archive block** in its bottom-right corner — closing the one gap left once the Projects section (whose own Archive mode was the only place to reach archived projects) can be fully hidden. Reuses the existing archived-project button/restore/delete-permanently UI; path-gathering logic shared with the main section's Archive mode via a new `_gather_archived_project_paths()` helper.

## 2026-08-28

### Added
- **Mobile app: Android share-to-app support**. ProjectFlow Mobile now registers for Android's `ACTION_SEND` intent (a second `<intent-filter>` in `AndroidManifest.xml`), so it appears in the system share sheet for links and text from other apps. A new custom Capacitor plugin, `ShareReceiverPlugin.java` (mirroring the existing `WebDavPlugin` pattern), exposes the shared content to JS both at cold start and while the app is already running (`MainActivity.onNewIntent`), consuming the intent after reading so a plain re-open doesn't re-surface the same share. A new `ShareTarget.svelte` dialog (modeled on `ProjectPicker.svelte`) shows a preview of the shared content and a project picker — sharing a bare URL adds it as a launcher item under a new "Added Resources" category (matching the desktop app's own Dolphin-service-menu naming), created if it doesn't exist; anything else is prepended to the chosen project's note with a timestamped separator. This is also the mobile app's first write path for project `.json` files (`webdav.js: saveProjectConfig()`) — previously write-only for notes.
- `deploy_mobile.sh` now shows a 👁 toggle on the Setup screen's App Password field to reveal it as plain text — useful on devices with no camera (no QR scan) where the app password has to be typed on a virtual keyboard.

### Fixed
- **Desktop and mobile app icons revised** (`assets/icon.svg` / `mobile/app/resources/icon.svg`) — new artwork (document list + edit-pencil motif), regenerated `assets/icon.png` and the KDE `hicolor` icon-theme files.
- **Mobile icon pipeline was silently using a stale pre-rendered PNG**: a leftover `mobile/app/resources/icon.png` (weeks old) was being picked up by `@capacitor/assets` in preference to `icon.svg`, so every icon edit this session was rebuilding correctly but never actually reaching the installed app. Deleted; `icon.svg` is now the sole source.
- **`versionCode` was hardcoded and never bumped** between debug builds, which let Android's launcher/system icon cache keep serving a stale icon bitmap even after a real resource change and a full uninstall/reinstall — reproduced identically on two unrelated devices/launchers. `deploy_mobile.sh` now auto-increments `versionCode` in `build.gradle` on every deploy.
- **Adaptive icon background color** changed from a near-black navy (`#12151f`) to the icon artwork's own pale-blue fill (`#dde7f1`) — the navy was showing through as an ugly dark ring around the icon on launchers whose adaptive-icon mask shape didn't exactly match the icon's own rounded-rect content.

## 2026-08-27

### Added
- **Kickstart / Project Finder**: a new "🚀 Kickstart" review dialog for intelligent, reviewable project setup, replacing the old always-silent folder detection. Scans a project's base folder and suggests documentation (reusing the existing Scan-for-Docs logic), dev shortcuts (a choice between a combined `directorydev` launcher or three separate editor/terminal/file-manager items), package-manager commands (npm/yarn/pnpm, Python, Rust, Go, Composer, Makefile, Docker, Git, README — extended from the detection `create_folder_project_config()` used to do inline), a project alias (writes both a real shell alias and a matching in-app launcher item), and an optional website (a launcher and/or the pinned Web URL) — all as checkboxes the user can accept, adjust, or skip before anything is written. Reachable three ways: retroactively via a new "🚀 Kickstart" button in the Project Settings viewer (works on any existing project, folder-based or not); automatically right after "Make Project" (which now writes a bare config with no launcher categories and opens Kickstart pre-populated, instead of baking categories in silently); and optionally after "New Project" via a new "Link a base folder?" prompt, since not every project here has one. Re-running Kickstart against a project it's already been applied to adds nothing new by default — every suggestion is checked against the project's existing items and pre-unchecked/disabled when already present.
- **Fullscreen mode**: `F11` toggles true window fullscreen, restoring the exact prior state (maximized or not) on exit via `setWindowState()`'s bitmask rather than guessing with `showNormal()`/`showMaximized()`. `Escape` also exits fullscreen — implemented as a `keyPressEvent()` fallback that only fires when no focused child widget (search box, an open dialog) already consumed the key, so existing Escape behavior elsewhere is unaffected. All five `QWebEngineView`s now have HTML5 fullscreen support enabled and wired to the same toggle, so embedded content (e.g. a video) requesting native fullscreen drives the app's real window state, with Escape-to-exit handled for free since Chromium re-fires the same request on its own.
- **Zen mode**: `Ctrl+F11` collapses the launcher column (and, in Standard layout, the notepad column too) so the active viewer fills nearly the whole window — a second, independent toggle from window fullscreen, so the two can be combined freely. Collapsing a column with real content (unlike Focus layout's already-empty notepad column) needed both `setMinimumWidth(0)` *and* `setMaximumWidth(0)`, since Qt's splitter otherwise falls back to a widget's own `minimumSizeHint()`; re-applied automatically after every UI rebuild since the affected widgets are recreated fresh each time.

### Added
- **Project mega-menu (☰)**: a new hamburger icon button at the top-left of the title bar opens a fast, additional way to switch projects — a large pop-over (sized to ~90% of the screen and centered, so it reads as a real overlay rather than a small dropdown) with a live search box and five side-by-side columns (Pinned / Recent / By Color / All Projects / Folder Projects), each independently scrollable. Purely additive: the existing always-visible Projects section is untouched. Built on `QMenu` + `QWidgetAction` (the standard Qt pattern for embedding arbitrary widgets in a dropdown), reusing the same per-project button (color bar, current-project highlight, right-click pin/color/archive menu, open-in-new-window/desktop) used everywhere else in the app. Archive is deliberately not one of the columns.
- **"X Close All" button** on every multi-instance tab strip (PDF/Image/Web/Notes/Editor), right-aligned, shown once 2+ tabs are open, filled with the tab row's own dark green so it reads as distinct from the individual tab buttons. Reuses each viewer's existing single-tab close function rather than new bulk-close logic, so PDF document handles, Web/Notes autosave flushing, and Editor's per-tab unsaved-changes confirmation all keep working — Editor in particular still asks before discarding a dirty tab, and Notes still always ends on the project's own note rather than zero tabs.

### Changed
- **Simplified the Docs/Resources Group-by-Type view**: removed the file-extension classifier that auto-pooled any `.md`/`.html`/`.htm`/`.pdf`/`.txt` file into Docs regardless of which category it physically lived in, along with the per-item 👁 "Hidden" override that existed to undo it (`.projectflow_settings.json`'s `grouping_overrides`). Docs is now backed by a single ordinary category — canonically named "Documentation" (matching what Scan-for-Docs already created; "Docs" remains only the tab/button label, plus a read-only legacy alias for older projects) — that behaves exactly like any other category: full drag/rename/delete/add-entry, no classification step. It's auto-created the first time something is actually filed into it (Add Launcher, "Move to category" → the now always-present "Documentation (docs)" entry, or Scan for Docs) rather than needing a separate manual "+ Create Docs Category" button, which was removed. AI (the dynamic `ai/`-folder bucket) and the pinned project-notes entry are unaffected — still separate, purely dynamic entities. No automated migration: any project with items previously auto-pooled/hidden into Docs will need those items manually reviewed and re-filed or deleted to match the new model.
- Every remaining yellow/manila-rendering folder icon in the app (`QIcon.fromTheme("folder")`/`SP_DirIcon` fallback, and a few stray 📁/📂 emoji) replaced with the app's own hand-drawn blue folder icon or plain text — the Projects section's "Folder Projects" button, two inline folder-preview icons next to launcher items, the "Move to category" submenu, and a couple of plain-text buttons.

### Fixed
- **Documentation tab's search box didn't filter anything**, while Resources' identical search box worked fine — root cause was the Docs/Resources simplification above: `CategoryDropZone` for the Docs bucket was constructed with the display *label* ("Docs") instead of the item's *true* backing category ("Documentation"), so the code that populates search refs (which looks the drop zone's category name up in the real project data) never found a match and left the ref list empty. The same label/real-name mismatch also meant a same-category drag-reorder within Documentation was always misdetected as a cross-category move, and dragging an item onto an empty/not-yet-created Documentation category could silently lose it. Fixed by resolving the true category name once when the drop zone is built, and having its drop handler create the Documentation category on demand (mirroring `_ensure_documentation_category()`) if a drag lands on it before it exists on disk.

## 2026-08-25

### Added
- **Multi-instance tabs for PDF, Image, Web, Notes, and Editor viewers** — each now supports multiple simultaneously-open items as tabs (a strip of labeled, closable buttons above the content), always opening a new tab rather than replacing what's already open. Terminal was deliberately left single-instance (a real subprocess+port per tab is a different order of complexity than the others, and the existing terminal plus alias quick-jump buttons already cover running several things without leaving the app). PDF/Image tabs are cheap (no subprocess, no renderer, every tab's document/pixmap just stays loaded); Web/Notes/Editor all share one underlying `QWebEngineView` per viewer regardless of tab count, re-navigating it on switch rather than spawning a renderer process per tab. Tabs persist across restarts, with old single-value project configs migrated automatically on read (no manual upgrade needed). Editor tabs specifically preserve unsaved, uncommitted edits in memory when you switch away from a dirty tab — switching never forces a save or a discard — though that in-memory content (never written to disk) doesn't survive an app restart or project switch, same as any editor's undo buffer wouldn't.
- Code editor now opens `.html`/`.htm`, `.json`, and `.txt` files by default too (previously `.html` rendered in the web viewer, and `.json`/`.txt` had no built-in viewer at all) — the "</> Edit Source"/"👁 Rendered" toggle still switches a given `.html` file between editing and rendered views either way.
- **Project Settings viewer**: per-project settings (previously a modal "Project Settings" dialog opened via a "Project Details" button) are now an embedded viewer (`column2_mode == "settings"`), built once and kept alive across UI rebuilds so in-progress edits survive an unrelated refresh elsewhere (e.g. reordering a launcher while it's open). Reached via the title-bar "✏️ Edit Project" button, which now opens it directly, or a new always-visible cog-icon shortcut in the viewer tab row (to the left of the pin button) that doubles as a second "Edit Project" entry point — clicking it enters edit mode if not already editing, or just jumps back to the Settings viewer if you'd wandered off to another tab mid-edit.
- The old title-bar "⊞/▣ layout toggle", "🔍 Scan Docs", and "⇄ path mapping" buttons all moved into the Settings viewer as a "Use three columns view" checkbox, a "🔍 Scan for docs" button, and a "Path mapping" checkbox — each now with inline help text, and Path Mapping moved to the very bottom of the form since it's an obscure setting.

### Changed
- The title-bar Edit Project/Save button and the Settings viewer now share a single Save action — the viewer briefly had its own "💾 Save" button too, which read as two separate saves for the same form; removed in favor of a hint label pointing at the title-bar button.
- Viewer tab row reordered to Notes, Editor, Terminal, Web, PDF, Image (+ ⏱ Time) — action tabs (things you work in) first, viewing tabs (things you look at) last. The code editor's tab is renamed "Edit" → "Editor" so it no longer reads like the title-bar "✏️ Edit Project" button directly above it.
- App icon (`assets/icon.svg`/`.png`) now has subtly rounded corners instead of a hard square.
- Pin buttons (viewer tab row, launcher tab row, Folder viewer's own toolbar) now use a real icon instead of the 📌 emoji — Google's Material Symbols "keep" (thumbtack) glyph, in a fixed-white variant for the colored tab-row backgrounds and a theme-matched light/dark pair for the plain Folder-viewer toolbar button.
- Active-tab indicator on both tab rows reworked to rely purely on background-color contrast rather than a border, matching how `:hover` already signals state elsewhere. Both rows now read brighter-fill = selected in both light and dark theme, backed by a new dedicated `tab_launcher_resting`/`tab_launcher_active` color pair for the launcher row whose contrast against each other was deliberately computed to match the viewer row's own `bg_green_1`/`bg_green_3` contrast magnitude, rather than picking an arbitrary shade.
- `file_manager`/`dolphin` launchers in Focus layout now follow the same main-click=internal/icon=external convention as every other launcher type: main click previews the folder in the built-in browser instead of always launching Dolphin, and the small folder icon now opens externally instead of always previewing internally (previously backwards).
- `terminal`/`konsole` launchers in Focus layout now route into the live embedded terminal on main click when the ttyd console backend is active — cd's into (and runs, if present) the launcher's target directory/command via the same mechanism as the alias quick-jump buttons and log-tailing — instead of always spawning an external terminal; the icon button still opens externally. Falls through to the external terminal unchanged on the qtconsole backend.

### Fixed
- **Web viewer logins never actually survived a restart** — the earlier same-day fix (pinning a storage path on `QWebEngineProfile.defaultProfile()`) didn't work because that profile is *permanently* off-the-record in this Qt/PyQt6 build (confirmed empirically: `isOffTheRecord()` is `True` regardless of any path/policy set on it, so Chromium keeps cookies/cache in memory only no matter what). Fixed properly with a *named* `QWebEngineProfile("projectflow")`, explicitly assigned to `self.webview`/`self.notes_webview` via `setPage()` — named profiles are not off-the-record and do honor `setPersistentStoragePath()`/`setCachePath()`/`ForcePersistentCookies`. Verified a real `Cookies` SQLite file now appears under `~/.local/share/ProjectFlow/webengine-profile/` after a page load.
- The Terminal tab in the viewer tab row always showed a border regardless of selection state, making it look permanently "selected" next to the other tabs — removed; it now looks identical to every other tab when inactive.
- Dark theme's viewer tab row background gradient (`bg_green_1`–`bg_green_4`) was four identical placeholder colors, making the active and inactive tab backgrounds indistinguishable in dark mode — now a real 4-stop progression, matching how light theme's gradient already worked.
- The launcher tab row's active tab was backwards in dark theme (darker instead of brighter, opposite of the viewer tab row) — an earlier fix reused the same two color keys for "resting"/"active" in both themes, but which literal color was actually the brighter one flipped between themes, so it worked by coincidence in light mode and inverted in dark mode. Replaced with explicit per-theme `tab_launcher_resting`/`tab_launcher_active` keys so each theme supplies the correct color for each role directly.
- Toggling "Path mapping" used to immediately rebuild the whole app (`refresh_projects()`) on every click, even mid-edit in the Settings viewer — it's now deferred to the Save button like every other field in that form.
- New projects opened in Standard (3-column) layout instead of Focus layout as intended. Two separate causes: the "New Project" template (`examples/projectflow.json`, also used for first-run setup) had no `layout_mode` key at all; and `load_config()`'s "config file doesn't exist yet" fallback branch hardcoded `layout_mode = 'standard'` in memory, silently overriding the `"focus"` that `create_default_project()` had just written to the new file on disk (only picked up correctly on the *next* reload).
- A pinned PDF (or image) could show correctly in Project Settings but fail to render properly when switching to the PDF/Image tab: `pdf_fit_width()`/`image_fit_width()` size to the viewer widget's current width, which was wrong whenever that widget happened to be hidden at load time — increasingly likely now that Edit Project/Save routinely land on the Settings viewer mid-rebuild. `switch_to_viewer_mode()` now re-fits whenever switching into the PDF or Image tab with content already loaded, regardless of what happened while it was hidden.
- Switching between multiple open Notes or Web-markdown tabs could silently lose the last few seconds of unsaved edits — nothing forced the tab being left to finish autosaving (which only polls every ~1.2s) before its content got replaced. Fixed by force-flushing any pending changes before a tab switch actually loads the next tab's content.
- The code editor's Save button appeared not to work once a file had been switched away from and back at least once: it saved correctly, but only cleared the live session's dirty flag, not the separate per-tab flag the tab strip's "unsaved changes" indicator and the close/discard confirmation actually check — so a saved tab kept reporting as unsaved indefinitely. Found while investigating: closing the file (which does check the right flag) correctly prompted to save, which is why the file was never actually lost — just the button's own feedback was wrong.
- (Pre-existing, found while fixing the above) An incidental UI refresh — e.g. toggling edit mode — while editing a code file with no pinned default could silently break the Save button/Ctrl+S entirely, since the editor session's file path got wiped on every refresh, not just on an actual project switch.

## 2026-08-24

### Added
- **Internal code editor** (CodeMirror 6-based, Focus layout): syntax highlighting, find/replace, goto-line, folding, multi-cursor, and a line-wrap toggle, all via CM6's bundled `basicSetup`. Explicit Save button/Ctrl+S rather than autosave (code is easier to fat-finger than prose), a file-picker "Open" button for arbitrary files, and an "Open in {editor}" footer button matching every other viewer. Vendored as a static bundle (`codemirror-bundle-src/` → `assets/codemirror/`), same pattern as the existing Muya markdown editor. Local `.py`/`.js`/`.css`/`.php` files now open here by default in Focus layout; `.html` keeps rendering by default with an opt-in "Edit Source" toggle. The tab itself is labeled **"Edit"** (internally still `column2_mode == "code"`).
- **Live log tailing** (Focus layout): `.log` files and `tail_log` launcher items now tail live (`tail -n 300 -f`) in the embedded ttyd terminal instead of always spawning an external one, when the ttyd console backend is active. Fixed two real timing bugs in the underlying paste-into-ttyd mechanism along the way (process-alive ≠ page-loaded; page-loaded ≠ WebSocket-ready), which also benefits the pre-existing alias quick-jump buttons.
- **Notes/webview consolidation** (Focus layout): every "open this `.md` file" action (launcher click, folder browser, Apps tab, context menu) now opens into the Notes tab instead of a separate general-webview session, falling back to the project's own note whenever nothing else has been explicitly loaded. Notes gained a small toolbar: an "Open" file-picker button (shared new open-folder icon — see below), a filename label (reads `"{Project Name} project notes"` when showing the project's own note, matching the pinned Docs entry's title), and a "🏠 Project Note" button to jump back. Standard layout is unchanged (its Notes column is a fixed pane, not a switchable tab).
- **Open-button icon**: a single flat monochrome open-folder icon (`assets/icons/open-folder.svg`, rendered to theme-matched light/dark PNGs) replaces the previous mix of 📂/📤 emoji on every file-picker "Open" button (Code editor, Notes, PDF, Image, Terminal) — the emoji rendered as a yellow/manila Windows-style folder on many systems, inconsistent with the app's flat icon language everywhere else.
- **Launcher tab bar icons** (Focus layout): the Docs/Resources/Files/Apps tabs each get a bundled white flat icon (`assets/tab-icons/{docs,resources,files,apps}.png`), matching the wide-viewer tab row's existing icon convention — Docs is a two-page stack, Resources a "layers" glyph, Files reuses the open-folder shape (redrawn in fixed white for the tab's colored background), Apps a plain 2×2 grid.

### Changed
- Viewer tab row now stretches to fill available width instead of a flat per-button minimum, since the Edit (code) tab pushed the row to 6-7 tabs and started clipping; Edit moved to sit before Terminal.

### Fixed
- A newly pinned PDF default could be silently overridden by a stale remembered `pdf_state` from a previous PDF; `_save_project_config()` now keeps `pdf_state`/`image_state` in sync with `pdf_file`/`image_file`.
- **Archive/Joplin/external-editor controls in the Notes tab could silently act on the wrong file**: `archive_notes()`, `view_archive()`, `sync_to_joplin()`, and the "Open in {editor}" footer are all hardcoded to the *project's own* notes/archive paths, not whatever's actually displayed. With an arbitrary note loaded (via the new consolidated Notes tab above), clicking Archive would read the arbitrary note's content but write it into the *project's* archive, then wipe the *project's own* notes file to empty — real data loss. These controls are now hidden whenever a note other than the project's own is being viewed, and reappear when you jump back via "🏠 Project Note".

## 2026-08-23

### Added
- **Project notes pinned as the first Docs entry**: the Docs bucket (Focus layout's Docs tab, and Standard layout's "☰ Group" view) always shows a non-editable `"{Project Name} project notes"` entry first, linking to the same file as the Notes panel/tab — a second way to reach it, since there's no single obvious place documentation-hunters would otherwise look. Docs is now never empty, even for a project with zero authored doc items.
- **Automatic "AI" category**: if a project's default folder contains an `ai/` subfolder (the shared human/AI documentation convention now used across projects), a new **AI** category appears above Docs — populated live from `ai/`'s own files (dotfiles skipped) plus whichever of `CLAUDE.md`/`AGENTS.md`/`CHANGELOG.md`/`Specification.md`/`SPEC.md` exist at the project root. Computed fresh from disk every render, nothing written to the project file; any authored launcher item pointing at one of these files is automatically excluded from the generic Docs bucket to avoid duplicates.
- **"Open Project Folder in {file manager}"** footer button right below the Docs category, shown whenever the project has a default folder pinned.
- **Pin a default Focus-layout launcher tab**: a new 📌 button at the end of the Files/Docs/Resources/Apps tab row writes `launcher_tab_default` into the project's config, overriding the last-opened tab on future loads (mirrors how viewer pins already override the last-opened viewer). Also addable via a new "Default Launcher Tab" field in Project Details.
- **"⌂⌂ project folder" button is now always visible** on both folder-browsing toolbars instead of being hidden until a default folder exists: greyed out (still clickable) when unset — clicking it pins the currently browsed folder as the project's default and the button switches to its normal active style; unchanged "jump to project folder" behavior once one is set.
- **"New from Template"**: right-clicking empty space in either folder-browsing surface now offers a template picker sourced from the freedesktop Templates folder (`XDG_TEMPLATES_DIR`, resolved from `~/.config/user-dirs.dirs`, falling back to `~/Templates`). Supports both conventions found in the wild: plain files/folders copied as-is, and KDE/Dolphin-style `.desktop` `Type=Link` wrapper files that give a friendlier display name than the real target file. Prompts for a name before copying (pre-filled with the template's own name); folders are copied recursively with only the resulting top-level folder renamed.

### Changed
- **Viewer pin buttons consolidated**: the individual 📌 buttons that used to live in each viewer's own toolbar (PDF/Web/Image/Console/Notes/Time) are replaced by a single shared 📌 at the end of the viewer tab row, acting on whichever tab is currently active — mirrors the new single pin button on the launcher tab row. The now-redundant 20px spacer after the launcher tab row was removed, since the pin buttons on both rows already provide visual separation.
- **Notes panel's external-editor button** is now a proper "Open in {Editor}" footer (matching every other viewer's "Open in X" button style/position) instead of a bare 📝 icon sitting among the Joplin/archive controls.
- **Default Viewer dropdown** (Project Details) reordered to match the viewer tab row (Notes, Web, Terminal, PDF, Image, Time, Help) and gained a `notes` option it was previously missing — the Notes pin button already worked, the dropdown just couldn't display/re-select that value.

### Fixed
- The Apps tab's "Markdown" tile did nothing when clicked: it called the same generic `switch_to_viewer_mode("webview")` used for PDF/Image, but unlike those there's no persisted "default markdown file" setting for it to reveal — the general viewer's markdown path is pure runtime state, never saved or restored. Now carries the actual path of the first local `.md` item found and opens it directly.

### Added (launcher editing rework)
- **Resources categories are now fully editable, in both layouts**: the Resources section is no longer one pooled/merged bucket — it shows the project's real categories under their own real names, filtered to hide only their doc-classified items. Because these are real categories again (not a pool), they get full drag-reorder, rename, delete-category, and add-entry for free, in Focus layout's Resources tab and Standard layout's "☰ Group" view, whether or not Edit Project is on.
- **A real "Docs" category**: a category literally named "Docs" merges into the Docs bucket with its true origin instead of going through the doc/resource classifier — filed there *is* the classification. Fully editable exactly like a Resources category (drag/rename/delete/add-entry), sitting alongside the still-pooled AI section and dynamically-discovered doc items from other categories in the same Docs tab. A "➕ Create Docs Category" button appears in edit mode when one doesn't exist yet.
- **👁 Hide toggle for dynamically-discovered docs**: AI items and doc-typed files still living in another category get an inline eye button instead of drag/edit controls, since there's no single real category behind them to manage. Hidden items disappear from the curated views entirely; a "👁 N hidden — Manage" button (shown whenever any exist) opens a small dialog to bring them back.
- **"📁 Move to category"**: replaces the old cosmetic "Move display to" (a Docs/Resources-only display flag) with a real, physical move to any existing category — the same mechanism drag-and-drop already used. Moving a dynamically-discovered item into the real "Docs" category is how it gets promoted to fully editable.

### Fixed (launcher editing rework)
- Entering Edit Project while on the Focus-layout Docs tab could show unrelated Resources-style content (a plain real category list) instead of the AI/Docs view with the new hide toggles — `group_by_type` defaults to `true` in Focus layout (a vestigial leftover from before the tab bar existed) and an unguarded dispatch branch let it hijack Focus's own tab routing whenever that fell through unhandled. Docs and Resources now both stay on the curated view regardless of edit mode; only Files/Apps still fall back to the raw category list while editing.
- A stray "➕ Add Launcher" button appeared under the AI section in edit mode — AI isn't a real category, so it couldn't have worked correctly. Removed.
- `_grouped_hidden_item_ids`/`_group_view_origin` (used to hide items from a pooled view without disturbing their real indices) could leak stale state into a render pass that didn't rebuild them, incorrectly hiding items in what should have been an unfiltered view. Now reset unconditionally at the start of every render.

## 2026-08-22

### Added
- **PDF/Image viewer placeholder graphics**: the plain "No PDF loaded"/"No image loaded" text is now a proper illustrated placeholder (`assets/placeholders/`), scaled to fit the actual viewer box (both width and height) rather than a fixed size — separate landscape and portrait art per asset (`pdf-landscape.png`/`pdf-portrait.png`, same for image), since Standard layout's viewer column and Focus layout's wide viewer have very different proportions. Portrait is picked automatically in Standard layout, landscape in Focus, falling back to landscape if no portrait variant exists for a given asset.
- **Custom app icon**: replaced the generic `preferences-desktop-icons` (a literal cog/settings icon) used everywhere — the in-app window icon, every generated `.desktop` file, and the static `utilities/projectflow.desktop` template — with a real ProjectFlow icon (`assets/icon.svg`/`icon.png`). Installed into `~/.local/share/icons/hicolor/{scalable,256x256}/apps/projectflow.{svg,png}` so the static template and `utilities/generate_menu_items.py` can reference it by theme name (`Icon=projectflow`) without hardcoding a path; the two in-app `.desktop`-file generators use a dynamically-computed `assets/icon.png` path instead, needing no separate install step.
- **Android app icon** replaced to match (`mobile/app/resources/icon.svg`/`icon.png`), regenerated through `@capacitor/assets` and rebuilt.
- **Launcher tab bar (Focus layout)**: the launcher column's old "File Browser" accordion toggle and "☰ Group" toggle are unified into one tab row — **Files / Docs / Resources / Apps** — styled like the wide-viewer's own tab row. Standard layout is unaffected (still shows the plain category list plus the legacy "☰ Group" toggle). Active tab persists per-project (`active_launcher_tab`).
  - **Files**: the existing Quick File Browser Panel, unchanged.
  - **Docs / Resources**: the Group-by-Type classifier collapsed from three buckets (Documentation/Websites/Resources) to two — Websites folded into Resources, sorted first within it.
  - **Apps** (new): a curated, large-icon-grid mini app-launcher built from the project's own launchers — every distinct real application referenced by an item (excluding path-action handlers like npm/ssh/alias/directorydev), plus the project's configured Terminal and Editor always included, plus built-in Markdown/PDF/Image viewer tiles when the project has matching content. Clicking an app tile launches it pointed at the project's folder (`force_external=True`, reusing `open_in_app()` so existing per-app quirks apply); browser tiles (Firefox/Chrome) get `about:blank` instead, since their launch command always templates the path in as a URL.
  - Tab buttons are colored blue (`bg_category`/`bg_category_hover`), matching the category header bars they switch between, with a 20px gap after "Apps" separating them from the viewer tab row.
- **Viewer tab icons**: every viewer tab (Web/PDF/Image/Terminal/Notes) now has a consistent white flat icon (`assets/tab-icons/`), and the tab buttons are wider (175px minimum) to visually balance against the launcher tab row. Previously only some tabs got an icon at all, since `QIcon.fromTheme()` lookups are unreliable across desktop environments/Nix setups — bundling the icons directly guarantees they always show.
- **Generic app-icon fallback**: when an Apps-tab tile's app has no matching system theme icon, it now shows a small bundled neutral "window" icon (`assets/icon-generic-app.png`) instead of falling through to a system name that commonly renders as a gear/cog (confusingly reading as "settings"). Known-tricky app names also get a wider set of icon-name candidates to try first (`code` → also `vscode`/`com.visualstudio.code`, `libreoffice` → `libreoffice-startcenter`, `konsole` → `org.kde.konsole`/`utilities-terminal`, etc.).

### Changed
- **Top-right title-bar buttons restyled**: Edit Project/Save, the Layout toggle, and (while in edit mode) Project Details/Scan Docs now share the same bordered style as the footer buttons (New Project, Settings, etc.) instead of the old solid-green edit-toolbar look — a visible border differentiates them from the plain app background, while the green "active/editing" highlight is preserved via the `:checked` state. The now-unused green edit-toolbar style was removed.
- **Launcher tab order** (Focus layout) changed to **Docs, Resources, Files, Apps** — content tabs first (what you'd reach for most while focused on a project), utility tabs (raw file browsing, app launching) last. Was Files, Docs, Resources, Apps.
- **Viewer tab order** changed to **Notes, Web, Terminal, PDF, Image, Time** (Time only shown when Kimai is configured, now appended last instead of inserted first). Was Time, Web, PDF, Image, Terminal, Notes.

### Fixed
- A deferred placeholder-resize callback could fire after a layout-mode toggle rebuilt the UI and deleted the old widget, raising an uncaught `RuntimeError` from a `QTimer` slot — which PyQt6 treats as fatal and aborts the whole process. Now guarded.
- `QListWidget.setUniformItemSizes(True)` (used for the Apps-tab icon grid) silently dropped the text label of any item with a real (non-null) icon, while items with no icon rendered fine — Qt computes a uniform cell size from an inconsistent reference item across heterogeneous icon presence. Removed; the visually-similar folder icon grid was unaffected since it only ever shows one repeated icon.
- `QIcon.pixmap(size)` for icon-engine-backed theme icons is only a size *request* — it commonly returns the icon's native resolution unchanged (e.g. a 128px Firefox icon asked for 64px still returns 128px) rather than actually scaling. Now explicitly re-scaled after the fact.

## 2026-08-21

### Added
- **"Open in {file manager}" button** below the Quick File Browser Panel's file list (Focus layout), matching the same footer button the main Folder viewer already had.
- **Dolphin-style filter bar** for the folder browser: a "Filter..." text box (with built-in clear button) now sits below the file list on both the main Folder viewer and the Quick File Browser Panel, live-filtering entries by substring match against the filename as you type. Both boxes share state and stay in sync, and filtering re-renders from a cached directory scan rather than re-reading the disk on every keystroke. No "lock" toggle yet — typing a filter currently hides non-matching folders too, same as files.
- **Focus layout is now the default for new projects**: `create_default_project()` (first-run default project) and `create_folder_project_config()` ("Make Project") now write `"layout_mode": "focus"` into the project they create, instead of implicitly defaulting to Standard. Existing projects are unaffected unless their config is explicitly migrated.
- **Optional real-terminal Console backend, built on `ttyd`**: a new `console_backend` setting (Settings → Advanced) lets the embedded Console use a real interactive terminal — nano, vim, htop all work — instead of (or alongside) the existing Jupyter qtconsole. `"qtconsole"` stays the default; `"ttyd"` or `"auto"` (uses ttyd only if the binary is found on PATH) opt in. Renders via a persistent `QWebEngineView` loading a loopback-only `ttyd` process (`127.0.0.1`, random port, never exposed to the network), following the same process-reuse-across-refreshes and safe-webview-reparenting patterns already used for Notes. The Console tab now shows a "Terminal" label next to its icon, matching the other viewer tabs.
- Every viewer's minimum height was raised from 600px to 900px, so short-launcher-list projects give viewers (especially the terminal) more room by default.
- **Alias quick-jump buttons in the terminal**: when the ttyd backend is active, the Console toolbar shows one small button per `alias`-type launcher item from the current project, opposite the path label. Clicking one runs that alias's command directly in the live terminal (paste + submit — xterm.js's `paste()` alone doesn't execute anything, since it's wrapped in bracketed-paste mode). Capped at 10 buttons, following the project's own config order; anything past the cap collapses into a "+N" button that pops up the rest in a menu.
- **"⌂⌂ project folder" button** next to the plain "⌂ home" button on both folder-browsing toolbars — jumps to the project's own `folder_path`, only shown when one is actually set and differs from home.
- **Combined Help viewer**: "Examples" was folded into a new Help page (README + "Launcher Examples" as two tabs, switched with a pure-CSS radio-button pattern — no JavaScript needed for this page, though the app does use it elsewhere). Moved out of the viewer tab row into the footer as "❓ Help" (between "⌨️ Aliases" and "📄 New Project"), since it's reference material rather than a per-project viewer. Old configs with `column2_default: "examples"` are transparently redirected to `"help"`.
- **Viewer resize handle**: a thin draggable bar below the viewer lets you manually resize it. The resulting height is remembered per-machine (`viewer_height` setting, default 1000px) rather than per-project, since how tall feels comfortable depends on the monitor, not the project.

### Fixed
- A `QWebEngineView` added to a `QVBoxLayout` without an explicit stretch factor only claims its own size hint rather than filling available space — on any project with a long enough launcher list to make the page taller than the viewport, this left the terminal a small box floating in the middle of the viewer column with blank space above and below. Fixed by adding the stretch factor (`addWidget(webview, 1)`), matching the fix the main web viewer already had for the same underlying issue.
- The folder browser and terminal could silently open at the wrong directory instead of a project's configured `folder_path`/`console_path`: the launcher-column file browser reset its starting path to home on every project switch before the project's own `folder_path` was applied, and paths starting with a literal `~` (e.g. `~/Public/...`) were never expanded before being handed to `os.listdir()`, causing an error instead of a listing. Both fixed; the terminal now also falls back to `folder_path` when no `console_path` is set, instead of opening wherever the app happened to be launched from.
- The viewer's height was originally a *minimum*, which a tall launcher column would stretch past regardless of the resize handle — making the handle appear broken (no visible effect when shrinking, or when a project's launcher list was already taller than the setting). Changed to a genuinely fixed height. This exposed a second, well-known Qt quirk: with nothing left in that layout able to expand, Qt centers the whole packed block of widgets in the allocated space instead of anchoring it to the top — so on a tall-launcher-list project, the tab row and viewer floated centered in a sea of blank space. Fixed with a trailing stretch to pin everything to the top.

### Security
- The `ttyd` console backend now passes `-O`/`--check-origin`. Binding to `127.0.0.1` alone doesn't stop this: WebSocket connections aren't subject to the same-origin policy the way `fetch`/XHR are, so without this flag any JavaScript running in any browser tab on the machine could open a WebSocket straight to the port and get a shell, regardless of which site served that page — the same attack class seen against other unauthenticated localhost dev servers. `-O` rejects connections whose `Origin` header doesn't match. Documented in the README alongside the `console_backend` setting.

## 2026-08-20

### Added
- **Dolphin-style icon grid view** for the folder browser: a ☰/⊞ toggle switches between the existing tree/details view and an icon grid, sharing the same navigation state and `.projectflow` project-folder badges. Choice persists via `folder_view_mode` setting.
- **"Open in Viewer" right-click actions** on folder-browser files: images/PDFs/Markdown/HTML now offer a direct "Open in Image/PDF/Markdown/Web Viewer" context-menu action, alongside the existing default "Open".
- **Quick File Browser Panel**: a collapsible file browser now lives at the top of the launcher column in Focus layout ("File Browser" toggle, styled like a category header). Expanding it replaces the launcher list with a compact tree/icon-grid browser (Up/Home/Refresh/view-toggle); clicking a file routes straight into the best built-in viewer (image/PDF/Markdown/Web) instead of navigating away, so you can browse and view side-by-side without leaving Focus mode. Right-click still offers the full standard context menu.
- **Group-by-Type is now remembered per project**: toggling "☰ Group" persists the choice into the project's own config, so it's restored exactly as left on the next open — rather than always resetting to the Focus-layout default.
- Folder icons across the whole app (tree, icon grid, launcher panel, toggle button) are now a consistent hand-drawn flat icon instead of the system theme's (which rendered yellow/manila on many setups).
- **Notes panel now uses the live Muya WYSIWYG editor** — the same one already used for standalone `.md` files — instead of the old `QTextEdit`-based rich-text editor and its regex HTML↔Markdown round-trip. Runs on its own persistent, independent `QWebEngineView` (`self.notes_webview`) so it can coexist with whatever's showing in the main viewer.
- **Typora-style "paper on page" theme** for both the Notes panel and the general markdown viewer: a paper-colored card with a drop shadow floating on a tinted page background, in both light (Documentary-theme colors) and dark (custom dark palette) variants. Paper opacity is 90% in Standard layout, 80% in Focus layout.
- Viewer column now holds a 600px minimum height, so projects with short launcher lists no longer squish the viewer — the page grows/scrolls instead.
- **Notes can now be pinned as a project's default viewer** (Focus layout): a 📌 button next to the archive controls sets `column2_default` to Notes, the same way PDF/Web/Image/Console/Folder/Time already could be — open the project and land straight on its notes.
- **Quick File Browser Panel's expanded/collapsed state is now remembered per project**, the same way `layout_mode`/`group_by_type` already are, instead of always starting collapsed.
- Icon-grid folder browser (both the main viewer and the launcher panel) now shows the full filename as a tooltip on every item, and grid cells are taller so more of a long name wraps into view before it needs to truncate at all.

### Changed
- The main viewer's "Folder" tab has been removed — folder browsing now happens via the new launcher-column Quick File Browser Panel (Focus layout) or as an internal fallback mode; its Home/Refresh/view-toggle controls moved to the new panel's toolbar.
- The ⏱ Kimai tab now shows "⏱ Time" instead of just the emoji.
- Header toolbar buttons (search box, Group/Add, viewer tabs, File Browser toggle) are a little shorter across the board.
- The Focus-layout toggle button's "return to Standard" label changed from "▣ Notes" to "▣ 3 Columns" — clearer now that Notes has its own place in both layouts.

### Fixed
- The Quick File Browser Panel's tree widget was only claiming ~50% of its available height due to an unweighted layout-stretch tie with a trailing spacer; it now correctly fills the full column.
- Several `hasattr(self, x) and self.x` truthiness checks around the new panel's widgets were silently false whenever the widget was empty, because PyQt's `QListWidget` implements `__len__` and Python falls back to it for boolean checks — replaced with identity checks (`getattr(self, x, None) is not None`).
- Fixed a crash ("wrapped C/C++ object of type QLabel has been deleted") that could occur when refreshing the UI (e.g. toggling Group-by-Type) after the Quick File Browser Panel had been expanded and then collapsed — its widget references weren't being reset to `None` when not rebuilt, leaving stale pointers to already-destroyed widgets.
- Fixed the paper theme showing a horizontal scrollbar at some widths (padding was being added outside the 90% width instead of included within it — `box-sizing: border-box` now).
- Fixed Focus-mode Notes rendering at a stuck, tiny (~121px-tall) size after switching from Standard layout — `_enter_focus_layout()` was hiding the old right column while it still contained the live `notes_webview`, moments before a rebuild reparented it into the fresh layout, leaving the `QWebEngineView` stuck at a stale size.
- Fixed the general markdown viewer (documentation `.md` items) not re-styling for the new theme when toggling light/dark — its "currently open file" state has to be captured *before* `refresh_projects()` runs, since that call unconditionally clears it.
- Fixed `ForceDarkMode` on the main webview getting stuck permanently on after the first switch to dark theme — it was only ever being set `True`, never back to `False`, so plain web pages (and the markdown viewer, which shares the same webview) stayed dark-filtered even after returning to light mode.
- Fixed the pinned-projects row not correctly re-sizing when the window *shrinks* — its container only reliably re-fires its own resize event when growing, since it's deliberately sized to content rather than stretched. The main window's resize event now explicitly re-triggers it.
- Fixed a 2px height mismatch between the pinned-projects row and the main projects grid (26px vs. 28px) that made the two rows look slightly misaligned.
- Fixed a crash when the Quick File Browser Panel starts expanded (now possible since its state persists) on a project's very first-ever load — `populate_folder_browser()` assumed the main Folder-viewer-tab's widgets always existed already, but they're built later in the same pass; all four render targets are now guarded consistently.

### Removed
- `CleanTextEdit` (the old sanitizing `QTextEdit` subclass), its formatting toolbar, and all its `QTextCursor`-based formatting handlers (bold/italic/heading/lists/link/etc.) — superseded by the Muya editor, which provides its own in-editor markdown-shortcut typing.

## 2026-08-19

### Added
- **Focus layout**: a new two-column layout (launchers | wide viewer) alongside the existing three-column Standard layout, toggled via a title-bar button. Notes move into a viewer tab; launchers that would normally open externally (web links, images, PDFs, local `.md`/`.html`) route into the built-in viewer instead, with small per-item buttons to force-open externally.
- **Layout mode is now per-project**: each project remembers whether it was last viewed in Standard or Focus layout, stored in the project's own config file, and reopens in that layout automatically.
- **Live markdown editor**: `.md` files opened in the viewer now default to an embedded WYSIWYG editor (built on Muya, the standalone editor engine extracted from the MarkText project) with autosave — no more separate Save button. A "👁 Preview" toggle switches to the themed read-only rendering when wanted.
- **Group-by-Type launcher view**: a "🗂️ Group" toggle in the launcher header dynamically regroups all launchers into Documentation / Websites / Resources sections by heuristic (extension, app, URL), without ever touching the project's category structure on disk. Misclassifications can be corrected per-item via right-click → "Move display to…", stored as a settings-side override rather than a file edit. Focus layout now defaults to this grouped view automatically.

### Changed
- The "⇄ Path Mapping" toggle button — an obscure per-project setting that was getting confused with the new Focus layout toggle — now only appears in the title bar while Edit Project mode is active.

### Fixed
- The small 📄 preview button next to markdown launchers now follows the Focus-layout interaction inversion like its `.html`/image counterparts already did: "Open in built-in editor" in Standard layout, "Open externally" in Focus layout (previously it always opened internally, regardless of layout mode).
