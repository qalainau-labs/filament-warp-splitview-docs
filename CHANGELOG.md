# Changelog

All notable changes to `qalainau/filament-warp-splitview` are documented here.

## [Unreleased]

## [1.4.0] - 2026-12-11

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

## [1.3.1] - 2026-12-07

### Fixed

- With Filament 5.12.5, turning the split view on or off with `toggleable()` and `listColumns()` no longer carries the columns you chose on one side over to the other. The split list and the full-width list remember their columns apart again.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.3.0] - 2026-12-05

### Added

- `HasRelationSplitView` and `RelationSplitView` split a relation manager table with a custom Livewire component, parent-scoped child lookup, per-request authorization and separate URL keys.
- `SplitterPane::collapsible()` offers folding panes with fixed rails, accessible buttons and Enter controls, persisted states, and optional `collapsed()` defaults.
- `rememberRecord()` reopens the last record when returning to the list, separately for each browser, panel, tenant and person. URL selections take priority; unavailable records close silently.
- `maximizable()` lets people hide the list temporarily for a wider form without leaving the page or losing unsaved changes, using toolbar buttons or `f`. Esc or closing the pane brings the list back.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.2.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.1.1] - 2026-11-28

### Fixed

- **The column and filter menus fit in a low split list.** When the list is low (a small window, or the list on top), these menus ran past the lower edge of the list, and people had to scroll the list to reach “Apply columns” or “Apply filters”. While split, a menu that does not fit now stops at the visible edge of the list and scrolls by itself. A menu that fits is not changed, and a height you give with `columnManagerMaxHeight()` or `filtersFormMaxHeight()` still wins.

## [1.1.0] - 2026-11-28

### Added

- **People can bring a hidden column back while split.** With `->listColumns()`, the columns that are not in the list were hidden while split and nobody could show them. Now the ones your table marks as `toggleable()` are offered in the table's column menu: they start hidden, and each person can switch them on. Columns that are not `toggleable()` stay hidden and out of the menu, as before. Nothing to change in your code.
- **The split list remembers its columns apart from the full-width list.** A column switched on or off while split does not change the list with the split switched off, and the other way round. Both are kept in the session, as Filament does for the column menu. This applies to split views with `->listColumns()`; without it both lists show the same columns and share one memory, as before.

### Changed

- While split, a column that is `toggleable()` and in `listColumns()` now starts with the default of your table, not with what the person had chosen in the full-width list (the two lists are remembered apart). The full-width list is not changed.
- While split, searching also looks in hidden `toggleable()` columns that are `searchable()`, as Filament does for columns switched off in the column menu. Tables without `toggleable()` columns behave exactly as before.

## [1.0.6] - 2026-11-28

### Fixed

- **Errors in the browser console on a busy server.** When Livewire dropped or cancelled the answer to opening, creating or closing in the pane, or to turning the table page with the keyboard (it does this under load, when you move away, or when a key is pressed quickly), the browser console showed an error. Opening, creating and closing are now asked once more, the pane never stays in its loading state, and turning the page is never sent twice (it would skip a page).

## [1.0.5] - 2026-11-27

### Fixed

- **Arrow keys stopped working after saving in the pane**: after saving an edit page in the pane, ↓ / ↑ and Esc did nothing until you clicked a row of the list, because the save button is disabled while saving and the browser moved the focus to the page itself. While a record is open, the split view now also takes these keys when the focus is on the page itself: ↓ / ↑ open the next or previous record, Esc goes back to the selected row.

## [1.0.4] - 2026-11-23

### Fixed

- **Console error after leaving a split view in a SPA panel**: in a panel with `->spa()`, going to another page right after the list had changed could log `TypeError: Cannot read properties of undefined (reading 'querySelector')` from `warp-split-view-shell.js`. Work the split view had queued for the next frame, and answers from the server that arrive after you have left, are now ignored once you leave the page. No visible change.
- **`ResizeObserver loop completed with undelivered notifications`**: when a Splitter (or the split view) crossed its `stackBelow()` width, such as when the window was resized or the sidebar was collapsed, the browser reported this error (error trackers such as Sentry record it). The layout now changes in the next frame instead of inside the resize notification. The layout itself is the same as before.

## [1.0.3] - 2026-11-20

### Fixed

- **Console error `warpSplitView is not defined`**: on pages where Livewire re-renders the component inside another Alpine component, the browser console could show `warpSplitView is not defined` (or `warpSplitter is not defined`) before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.0.2] - 2026-11-17

### Fixed

- **Enter on the open row** did nothing on a Warp Table canvas list (`->warp()`), so the keyboard could not move into the pane. It now moves into the pane, after a click on the row as well as after ↑/↓ or j/k.
- **Enter on the open row** did nothing when the page in the pane had no field, link or button in its body, such as a view page. Focus now moves to the pane itself, so ↑/↓ scroll it and Esc returns to the list. Clicking the text in the pane also moves focus into it, so Esc works after that too.

## [1.0.1] - 2026-11-16

### Fixed

- **Warp Table**: on a list drawn by Warp Table (`->warp()`), a click on a row now opens it in the pane instead of going to the record page; ↑↓ and j/k step through the rows, the open row is highlighted with the same colour as in other tables, and Esc in the pane goes back to that row. Needs Warp Table 1.4.0 or later; with older versions the list works as before.

## [1.0.0] - 2026-11-15

### Added

- `HasSplitView` for resource List pages: the table on one side, the selected record on the other. The pane shows the resource's real View, Edit, Create and custom record pages, so header actions, relation managers, form hooks and sub-navigation keep working. One line on the List page; nothing to rewrite.
- `pages()` and `defaultPage()` (a page key or a closure that receives the record), `createInPane()`, `selectFirst()`.
- The URL keeps the open record and page (`?record=…&pane=…`); reloading or sharing the link opens the same record. `queryStringKeys()` renames the keys.
- Redirects of pages in the pane (after saving, deleting or creating) stay in the pane; the list refreshes when a record is saved or deleted. Rows stay real links, so Ctrl/Cmd-click opens the record in a new tab.
- Keyboard: ↓/↑ (or `j`/`k`) for the next and previous record, turning the table page at the edges, Enter to move into the pane, Esc to go back to the list. The shortcuts stay quiet while typing and while a modal or dropdown is open (`keyboardShortcuts()` to turn them off).
- A divider that can be dragged, moved with the arrow keys, reset with a double-click, and whose width is remembered in the browser (`listWidth()`, `resizable()`, `persistWidth()`). The list starts at `24rem` side by side and `40%` on top of each other, and is fitted into its min, max and the room the pane keeps (`min(16rem, 35%)` of the split view) on load and on resize.
- Horizontal or vertical layout (`orientation()`, `vertical()`), a one-column layout with a "Back to list" button on narrow screens (`stackBelow()`), `height()`, and forms in the pane that follow the width of the pane.
- A confirmation before leaving a record with unsaved changes (`unsavedChangesAlert()`), independent of the panel's `unsavedChangesAlerts()`.
- `listColumns()` and `listTable()` for a narrower table while split; `applySplitViewToTable()` and `SplitViewShell` for List pages that override `table()` or `content()`.
- `toggleable()` with `SplitViewToggleAction`: people can switch the split off and on (kept in the session).
- `component()`: show your own Livewire component for the record instead of a page. `emptyState()` for the empty pane.
- The `warp-split-view-changed` browser event (`PaneContext::EVENT_CHANGED`) refreshes the list from any component in the pane; saving or deleting through a model sends it automatically.
- The pane scrolls back to the top when it shows another record or page; the selected row looks the same in tables, stacked layouts and card grids; the toolbar buttons show Filament tooltips.
- Thin scrollbars in the list, the pane and the tables inside them, in a gray that follows light and dark mode. `--warp-splitview-scrollbar-thumb`, `--warp-splitview-scrollbar-track` and `--warp-splitview-scrollbar-width` change them.
- Records are looked up through the resource's query (tenants and global scopes), and pages and records are checked against `canAccess()` and the resource's permissions; a missing record, another tenant's record and a record you may not see show the same message. Filament multi-tenancy supported, including creating in the pane.
- `Splitter` and `SplitterPane`: schema components that cut any page into panes with draggable dividers, nested as deep as you like (two on the left, one on the right, two rows below…). `size()`, `minSize()`, `maxSize()`, `scrollable()`, `label()` and `contained()` per pane; `vertical()`, `height()`, `resizable()`, `persist()`, `stackBelow()` and a default `contained()` per splitter. Dividers move with the mouse, touch and the arrow keys and reset with a double-click; each one changes only the two panes next to it. Works on any Filament page and inside the pane of a split view.
- Panel-wide defaults with `FilamentWarpSplitViewPlugin::make()->configureUsing()`.
- Ten languages: English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, simplified and traditional Chinese. Light and dark mode. SPA mode.
- Laravel Boost guidelines and a `warp-splitview-development` skill.
