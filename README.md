# Warp Split View

**A list and a detail in one screen, like a mail app. The table of a Filament resource stays on the left; the View or Edit page you already wrote opens on the right when you click a row. One line on the List page. No page to rewrite — header actions, relation managers and save hooks keep working.**

<a href="https://demo.warpui.com/splitview"><img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-splitview-docs/main/art/live-demo.png" alt="Try the live demo: demo.warpui.com/splitview" width="592"></a>

Click a customer, edit it, save, and move to the next one with the arrow keys; drag the divider; shrink the window to the width of a phone — at **[demo.warpui.com/splitview](https://demo.warpui.com/splitview)**. No sign-up needed; the data is reset every hour.

![Warp Split View](https://raw.githubusercontent.com/qalainau-labs/filament-warp-splitview-docs/main/art/banner.jpg)

- [What it does](#what-it-does)
- [Installation](#installation)
  - [AI coding assistants (Laravel Boost)](#ai-coding-assistants-laravel-boost)
- [Quick start](#quick-start)
- [Settings](#settings)
  - [Which pages open on the right](#which-pages-open-on-the-right)
  - [Creating a record in the pane](#creating-a-record-in-the-pane)
  - [Selecting the first row](#selecting-the-first-row)
  - [Reopening the last record](#reopening-the-last-record)
  - [Hiding the list for a while](#hiding-the-list-for-a-while)
  - [Side by side or on top of each other](#side-by-side-or-on-top-of-each-other)
  - [Width of the list and the divider](#width-of-the-list-and-the-divider)
  - [A narrower table while split](#a-narrower-table-while-split)
  - [Keyboard](#keyboard)
  - [Unsaved changes](#unsaved-changes)
  - [Turning the split on and off](#turning-the-split-on-and-off)
  - [Narrow screens (phones)](#narrow-screens-phones)
  - [Height](#height)
  - [Your own Livewire component instead of a page](#your-own-livewire-component-instead-of-a-page)
  - [The empty pane](#the-empty-pane)
  - [Keys in the URL](#keys-in-the-url)
  - [Defaults for the whole panel](#defaults-for-the-whole-panel)
- [Splitting a relation manager](#splitting-a-relation-manager)
- [Splitter: panes of anything](#splitter-panes-of-anything)
  - [Nested panes](#nested-panes)
  - [`Splitter` methods](#splitter-methods)
  - [`SplitterPane` methods](#splitterpane-methods)
  - [Dragging, keys and double-click](#dragging-keys-and-double-click)
  - [Height of a Splitter](#height-of-a-splitter)
  - [Narrow screens with a Splitter](#narrow-screens-with-a-splitter)
  - [Splitter inside the split view](#splitter-inside-the-split-view)
  - [Livewire, modals and SPA mode](#livewire-modals-and-spa-mode)
- [List pages that override `table()` or `content()`](#list-pages-that-override-table-or-content)
- [How it works](#how-it-works)
- [Authorization and multi-tenancy](#authorization-and-multi-tenancy)
- [Limitations and good to know](#limitations-and-good-to-know)
- [Languages, dark mode and SPA mode](#languages-dark-mode-and-spa-mode)
- [Testing](#testing)
- [Requirements](#requirements)
- [Support](#support)
- [License](#license)

## What it does

You have a resource with a table, a View page and an Edit page. Warp Split View puts the table and the page of the selected record next to each other, so people can go through records without leaving the list.

| You want… | Use |
| --- | --- |
| The table on the left and the real View or Edit page of the clicked row on the right | [`use HasSplitView;`](#quick-start) |
| Only some pages on the right, or Edit first | [`->pages()`, `->defaultPage()`](#which-pages-open-on-the-right) |
| "New" to open a form on the right | [`->createInPane()`](#creating-a-record-in-the-pane) |
| The first row open as soon as the page loads | [`->selectFirst()`](#selecting-the-first-row) |
| List above, record below | [`->orientation(Orientation::Vertical)`](#side-by-side-or-on-top-of-each-other) |
| A divider people can drag, and a width that is remembered | [`->listWidth()`, `->resizable()`, `->persistWidth()`](#width-of-the-list-and-the-divider) |
| Fewer columns while the list is narrow | [`->listColumns()`, `->listTable()`](#a-narrower-table-while-split) |
| ↑ ↓ to move between records | [Keyboard](#keyboard) |
| A question before leaving a record with unsaved changes | [`->unsavedChangesAlert()`](#unsaved-changes) |
| A button to switch the split on and off | [`->toggleable()`, `SplitViewToggleAction`](#turning-the-split-on-and-off) |
| One column on a phone, with a "Back to list" button | [`->stackBelow()`](#narrow-screens-phones) |
| A small preview of your own instead of a page | [`->component()`](#your-own-livewire-component-instead-of-a-page) |
| Any parts of a page in panes with draggable dividers, nested as deep as you like | [`Splitter`, `SplitterPane`](#splitter-panes-of-anything) |

Good to know:

- **The pages on the right are your real pages.** Header actions, confirmation modals, relation managers, form hooks such as `mutateFormDataBeforeSave()`, page widgets and sub-navigation work as they do on the full page, because it is the same page class.
- **The URL keeps the state.** `?record=12&pane=edit` opens the same record and page after a reload or when the link is shared.
- **Rows are still links.** Ctrl/Cmd-click or middle-click opens the record on its own page in a new tab.
- **Nothing is stored.** There is no migration and no table.
- **It follows your permissions.** See [Authorization and multi-tenancy](#authorization-and-multi-tenancy).

## Installation

> **Warp Split View is a commercial plugin.** A license is required. After purchase you receive credentials for the private Composer repository.

```bash
composer config repositories.qalainau composer https://qalainau.privato.pub/composer
composer config --auth http-basic.qalainau.privato.pub "your-email" "your-license-key"

composer require qalainau/filament-warp-splitview
php artisan filament:assets
```

There is nothing to publish and no migration: Warp Split View has no tables of its own. Registering the plugin on a panel is optional and only needed for [panel-wide defaults](#defaults-for-the-whole-panel):

```php
use Qalainau\FilamentWarpSplitView\FilamentWarpSplitViewPlugin;

$panel->plugin(FilamentWarpSplitViewPlugin::make());
```

Run `php artisan filament:assets` again after each update of the plugin.

### AI coding assistants (Laravel Boost)

Warp Split View ships instructions for AI coding assistants such as Claude Code, Cursor and Codex. If your app uses [Laravel Boost](https://laravel.com/docs/boost), the assistant learns from them to reach for `HasSplitView` instead of building a master-detail screen out of modals or slide-overs, and how to configure and test it.

- **Guidelines** (`resources/boost/guidelines/core.md`): a short summary that Boost adds to `CLAUDE.md`, `AGENTS.md` and the other agent files.
- **Skill** `warp-splitview-development` (`resources/boost/skills/`): an example for every part. The assistant loads it when it works on a split view.

When `php artisan boost:install` asks "Which third-party AI guidelines/skills would you like to install?", select `qalainau/filament-warp-splitview`. To do it without the question, add the package to `boost.json` and run the command again:

```json
{
    "packages": ["qalainau/filament-warp-splitview"]
}
```

```bash
php artisan boost:install --guidelines --skills -n
```

## Quick start

Add the trait to the List page of a resource:

```php
use Filament\Resources\Pages\ListRecords;
use Qalainau\FilamentWarpSplitView\Concerns\HasSplitView;

class ListCustomers extends ListRecords
{
    use HasSplitView;

    protected static string $resource = CustomerResource::class;
}
```

That is all. The table keeps working — search, filters, sorting, pagination, bulk actions. Click a row and the View page of that customer (or the Edit page, if there is no View page or the person may not view the record) opens on the right.

To change anything, override the static `splitView()` method of the same page:

```php
use Qalainau\FilamentWarpSplitView\SplitView;

public static function splitView(SplitView $split): SplitView
{
    return $split
        ->pages(['view', 'edit'])
        ->listColumns(['name', 'company'])
        ->listWidth('26rem');
}
```

`splitView()` is `static` because the pane needs the settings without having the List page object at hand. Every setting below goes there.

## Settings

All settings are methods of `Qalainau\FilamentWarpSplitView\SplitView`. Each returns the object, so they can be chained.

### Which pages open on the right

```php
$split
    ->pages(['view', 'edit'])
    ->defaultPage('view');
```

- `pages(?array $pages)` — the pages that may open on the right, by their key in the resource's `getPages()`. **Default:** every page of the resource that works with a record (the ones with `{record}` in the URL). The order you give decides which page is tried first.
- `defaultPage(string|Closure|null $page)` — the page that opens when a row is clicked. A closure receives the record as `$record` and returns the page key, so you can open Edit for drafts and View for the rest:

```php
$split->defaultPage(fn (Order $record): string => $record->isDraft() ? 'edit' : 'view');
```

**Default:** `view`, then `edit`, then the other record pages in order — the first one the person is allowed to open.

Notes:

- The page named in the URL (`?pane=edit`) is used only if it is in `pages()` and the person may open it; otherwise the default page opens.
- The URL keeps `pane` only for a page that is not the default, so the links of ordinary rows stay short.
- Other record pages work too: custom pages that use `InteractsWithRecord`, and relation manager pages (`ManageRelatedRecords`).

### Creating a record in the pane

```php
$split->createInPane();      // default
$split->createInPane(false); // "New" goes to the create page as usual
```

With `createInPane()`, a link to the resource's create page (for example the *New customer* button in the page header, which is a link) opens the create form in the pane instead of leaving the screen. After saving, the new record opens in the pane. It applies when the resource has a create page and the person may create records. **Default:** `true`.

### Selecting the first row

```php
$split->selectFirst();
```

Opens the first row when the page loads and nothing is selected. **Default:** `false`. On a narrow screen that shows one column at a time, no row is selected automatically, so the person sees the list first.

### Reopening the last record

```php
$split->rememberRecord();
$split->rememberRecord(false); // default
```

Reopens the last record when someone returns to this list or reopens the browser. `rememberRecord(bool $condition = true)` is opt-in; **default:** `false`. It stores the record key and page in this browser's localStorage, separately for each list page, panel, tenant and signed-in person. The server checks access again; a record that can no longer be opened is silently cleared and the pane closes. Closing the pane also clears the remembered record; opening a create form leaves it unchanged.

A `?record=` in the URL takes priority. Nothing reopens on a narrow screen showing one column at a time. The remembered record is tried before `selectFirst()`; when there is no usable saved value (including blocked localStorage), `selectFirst()` works as usual.

### Hiding the list for a while

```php
$split->maximizable();
$split->maximizable(false); // default
```

Gives a long form more room by hiding the list within the split area. `maximizable(bool $condition = true)` is opt-in; **default:** `false`. The toolbar offers **Hide the list** and **Show the list**. The page stays in place and unsaved values, the selected row, table order and scroll positions remain. The separate **Open in full page** button still takes you to another page.

With keyboard shortcuts enabled, press `f` in the list or pane to toggle (outside input fields, with no modifier keys). Esc in the pane shows the list again and returns focus to the selected row. Closing the pane also shows the list again; saving or selecting another record leaves it hidden. On narrow screens the buttons are hidden and the usual one-column layout applies. This setting is never remembered across page loads.

### Side by side or on top of each other

```php
use Qalainau\FilamentWarpSplitView\Enums\Orientation;

$split->orientation(Orientation::Vertical); // list on top, record below
$split->vertical();                          // the same
```

**Default:** `Orientation::Horizontal` (list on the left, record on the right). With `Vertical`, the list width setting below becomes the height of the list.

### Width of the list and the divider

```php
$split
    ->listWidth('24rem', min: '16rem', max: '60%')
    ->resizable()
    ->persistWidth();
```

- `listWidth(string $width, ?string $min = null, ?string $max = null)` — the starting width of the list (its height when vertical) and the range the divider can be dragged within. Any CSS length (`rem`, `em`, `px`, `%`, `vw`, `vh`, `dvh`, `svh`, `lvh`, `calc(…)`). **Defaults:** `24rem` side by side and `40%` on top of each other, min `16rem`, max `70%`. The pane always keeps `min(16rem, 35% of the split view)` — 16rem in a normal window, less in a small one so the divider can still move — and the width is fitted into min, max and that room again on the first load and whenever the window is resized.
- `resizable(bool $condition = true)` — the divider can be dragged. Double-click it to go back to the starting width. With the divider focused, the arrow keys move it by 16 px (←/→, or ↑/↓ when vertical) and Home/End jump to the smallest and the largest size. **Default:** `true`.
- `persistWidth(bool $condition = true)` — remember the width in the browser (`localStorage`), per List page, orientation and panel. If the browser does not allow storage, the starting width is used. **Default:** `true`.

An invalid length throws an `InvalidArgumentException` straight away, so a typo does not become a broken style.

### A narrower table while split

The list is narrow when split, so you may want fewer columns there.

```php
use Filament\Tables\Table;

$split
    ->listColumns(['name', 'status'])
    ->listTable(fn (Table $table): Table => $table->recordActions([]));
```

- `listColumns(?array $columns)` — the names of the columns the split list starts with; the other columns are hidden **while the split is on**. The full page and the table when [the split is switched off](#turning-the-split-on-and-off) are not touched. **Default:** `null` (all columns).
- `listTable(?Closure $callback)` — change the table in any way, only while split. The closure receives `Table $table` and may return a table. Use it to drop row actions, change the layout (for example a `Stack` of columns for a compact card), or remove a column group. It runs before `listColumns()`.

#### Letting people bring a hidden column back

What fits in a narrow list differs from person to person: one wants the amount, another the due date. Mark such columns as `toggleable()`, as you would for any Filament table, and people can switch them on from the table's column menu (the columns button above the list) while split.

```php
// The table of the resource
TextColumn::make('number'),                 // always shown
TextColumn::make('customer.name'),          // always shown
TextColumn::make('total')->toggleable(),    // can be switched on and off
TextColumn::make('due_on')->toggleable(),   // can be switched on and off
TextColumn::make('internal_code'),          // not toggleable

// The List page
$split->listColumns(['number', 'customer.name']);
```

While split, this list starts with *number* and *customer*. The column menu offers *total* and *due on*; *internal code* is not offered and stays hidden, as before.

| A column that is… | While split |
| --- | --- |
| in `listColumns()` | Shown. If it is `toggleable()`, people can hide it from the column menu. |
| not in `listColumns()`, `toggleable()` | Hidden at first. People can show it from the column menu. |
| not in `listColumns()`, not `toggleable()` | Hidden, and not in the column menu. |

- **The split list and the full-width list are remembered apart.** A column someone switches on or off while split does not change the list with the split [switched off](#turning-the-split-on-and-off), and the other way round. Both are kept the way Filament keeps the column menu: in the session, unless the table has `->persistColumnsInSession(false)`. A split view without `listColumns()` shows the same columns as the full-width list, so there the two share one memory, as before.
- **Reset** in the column menu brings the split list back to the `listColumns()` columns.
- A table without `toggleable()` columns behaves as before: there is nothing to choose, and no column menu appears because of the split view.
- A `toggleable()` column that is in `listColumns()` keeps the default you gave it: `toggleable(isToggledHiddenByDefault: true)` still starts hidden.
- Searching while split also looks in the hidden `toggleable()` columns that are `searchable()`. Filament does the same for any column switched off in the column menu. Columns that are not `toggleable()` are not searched while they are hidden, as before.
- The column menu opens inside the list. When the list is low (a small window, or the list on top) and the menu is long, the menu stops at the visible edge of the list and scrolls, so “Apply columns” stays in reach (1.1.1 and later; the filter menu does the same). To give it a height of your own while split, use Filament's `columnManagerMaxHeight()`: `->listTable(fn (Table $table): Table => $table->columnManagerMaxHeight('16rem'))`.
- The first time someone opens the split list after you update to 1.1.0, it starts with the `listColumns()` columns, whatever they had chosen in the full-width list.

If your List page overrides `table()`, see [List pages that override `table()` or `content()`](#list-pages-that-override-table-or-content).

### Keyboard

```php
$split->keyboardShortcuts(); // default
$split->keyboardShortcuts(false);
```

| Where | Key | What happens |
| --- | --- | --- |
| List | ↓ or `j` | Next record |
| List | ↑ or `k` | Previous record |
| List, on the selected row | Enter | Move into the pane (first field, or first link or button; on a page with neither, such as a view page, the pane itself, so ↑/↓ scroll it) |
| Pane | Esc | Show the list again if hidden, then go back to its selected row |
| List or pane (also when focus falls back to the page itself) | `f` | Hide or show the list, with `maximizable()` enabled and a record or create form open |
| Divider | ← → (↑ ↓ when vertical), Home, End | Resize |
| Nowhere (the focus is on the page itself, such as right after saving in the pane) | ↓ / ↑, Esc | Next / previous record, back to the selected row |

At the last row of a table page, ↓ goes on to the next page of the table; at the first row, ↑ goes to the previous page (see [cursor pagination](#limitations-and-good-to-know)).

The shortcuts do nothing:

- while the person is typing in a field, a select or an editable area;
- while a modal, a dropdown or a select list is open (Esc closes those, as usual);
- with Ctrl, Cmd or Alt held.

The toolbar above the pane has the same moves as buttons: previous record, next record, hide/show the list (with `maximizable()`), open in full page, close.

### Unsaved changes

```php
$split->unsavedChangesAlert(); // default
$split->unsavedChangesAlert(false);
```

When the pane holds a form with changes that are not saved, moving to another row, closing the pane, starting a new record, switching to another page in the pane (View → Edit) or leaving the browser tab asks first: **Discard unsaved changes?** with *Keep editing* and *Discard changes*. A change is any difference between the form data when the page opened (or was last saved) and now; saving resets the starting point.

The question is Warp Split View's own. It works whether or not the panel uses Filament's `unsavedChangesAlerts()`. **Default:** `true`.

### Turning the split on and off

```php
use Qalainau\FilamentWarpSplitView\Actions\SplitViewToggleAction;

public static function splitView(SplitView $split): SplitView
{
    return $split->toggleable(default: true);
}

protected function getHeaderActions(): array
{
    return [
        SplitViewToggleAction::make(),
        CreateAction::make(),
    ];
}
```

- `toggleable(bool $condition = true, bool $default = true)` — lets people switch the split off and on. With the split off, the List page is the plain Filament list again (rows go to the record's page). `$default` is the state the first time. **Default:** not toggleable — the split is always on.
- `SplitViewToggleAction::make()` — the header action that switches it. It is shown only when the page is `toggleable()`.

The choice is kept in the session, per List page. Switching reloads the page, because the columns and the content are decided at the start of each request.

### Narrow screens (phones)

```php
$split->stackBelow('48rem'); // default
$split->stackBelow(null);    // never switch to one column
```

When the split area is narrower than this width (it measures the area, not the window, so it also works with an open sidebar), the list and the pane do not sit side by side. The person sees the list; picking a row shows the record **over the whole area**, with a **Back to list** button in the toolbar. **Default:** `48rem`.

### Height

```php
$split->height('calc(100dvh - 12rem)');
```

**Default:** automatic — the split starts below the page header and reaches the bottom of the screen. The list and the pane scroll separately. Any CSS length is accepted.

### Scrollbars

The list and the pane each have their own scrollbar, so on Windows — and on a Mac with a mouse — two of them sit next to each other. Warp Split View makes them thin and gives them a soft gray that follows light and dark mode. The same goes for the scrollbars inside the split view, such as a wide table that scrolls sideways.

Three CSS variables change the look. Put them in your panel's theme or any stylesheet of the panel:

```css
.fi-warp-splitview {
    --warp-splitview-scrollbar-thumb: var(--primary-500); /* the part you drag */
    --warp-splitview-scrollbar-track: transparent;        /* the groove behind it */
    --warp-splitview-scrollbar-width: thin;               /* thin, auto or none */
}

.dark .fi-warp-splitview {
    --warp-splitview-scrollbar-thumb: var(--primary-400);
}
```

- `--warp-splitview-scrollbar-width: auto` brings back the normal width of the browser. `none` hides the scrollbars; scrolling with the wheel, touch and the keyboard still works.
- To get the browser's own scrollbars back completely, add `scrollbar-color: auto` as well.
- This uses the standard `scrollbar-width` and `scrollbar-color` properties (Chrome and Edge 121+, Firefox, Safari 18.2+). Older browsers show their normal scrollbars.
- On a Mac with a trackpad, scrollbars only show while scrolling. That stays the same; only the color changes.

### Your own Livewire component instead of a page

Some records are better shown as a small preview than as a full page — and some resources have no View or Edit page at all (only modals). For those, put your own Livewire component in the pane:

```php
$split->component(OrderPreview::class);
```

```php
use App\Models\Order;
use Livewire\Component;

class OrderPreview extends Component
{
    public Order $record;

    public function render()
    {
        return view('livewire.order-preview');
    }
}
```

The component receives `record`, the model. The package finds the record through the resource's query and checks that the person may view it before mounting your component, so the component does not need to repeat that. A class that is not a Livewire component throws an `InvalidArgumentException`.

When the component saves or deletes the record through the model (`$this->record->update([...])`, `->delete()`), the list refreshes by itself. After an update that does not go through the model (a query builder `update()`, a raw query, a job), tell the list yourself:

```php
$this->dispatch('warp-split-view-changed');
```

The event name `warp-split-view-changed` is part of the public API (also available as `Qalainau\FilamentWarpSplitView\Support\PaneContext::EVENT_CHANGED`) and works from any Livewire component in the pane — your component, a page or a relation manager.

With `component()`, `pages()` and `defaultPage()` are not used for rows; the toolbar's "Open in full page" button still points to the record's page if there is one.

### The empty pane

Shown while no record is selected:

```php
$split->emptyState(
    heading: 'Pick a customer',
    description: 'Their details open here.',
    icon: 'heroicon-o-user',
);
```

All three arguments are optional; `heading` and `description` also take a closure or an `Htmlable`. **Defaults:** "No record selected", "Click a row in the list to open it here." (in the viewer's language) and an icon.

### Keys in the URL

```php
$split->queryStringKeys(record: 'customer', page: 'tab'); // ?customer=12&tab=edit
```

**Defaults:** `record` and `pane`. A key must start with a letter and contain only letters, digits, `_` and `-`. Use this if your table already uses `?record=` for something else. The pane does not add history entries when you move between records, so the Back button leaves the list instead of walking through every record you looked at.

### Defaults for the whole panel

```php
use Qalainau\FilamentWarpSplitView\FilamentWarpSplitViewPlugin;
use Qalainau\FilamentWarpSplitView\SplitView;

$panel->plugin(
    FilamentWarpSplitViewPlugin::make()
        ->configureUsing(fn (SplitView $split) => $split
            ->listWidth('28rem')
            ->stackBelow('56rem')),
);
```

`configureUsing()` can be called more than once; the closures run in order for every split view of the panel, and the `splitView()` method of each List page runs **after** them, so a page can always override the panel.

## Splitting a relation manager

Use `HasRelationSplitView` to keep a parent's related table on the left and open each selected child in your own Livewire component on the right. This is useful for order lines, contacts and activity records.

```php
use Filament\Resources\RelationManagers\RelationManager;
use Qalainau\FilamentWarpSplitView\Concerns\HasRelationSplitView;
use Qalainau\FilamentWarpSplitView\RelationSplitView;

class OrdersRelationManager extends RelationManager
{
    use HasRelationSplitView;

    protected static string $relationship = 'orders';

    public static function relationSplitView(RelationSplitView $split): RelationSplitView
    {
        return $split->component(OrderPanel::class)->listWidth('22rem');
    }

    // Define table() as usual; split settings are applied automatically.
}
```

The component receives `record` (the selected child model) and `ownerRecord` (the parent model), when it declares matching public properties or mount arguments. For example:

```php
class OrderPanel extends \Livewire\Component
{
    public Order $record;
    public Customer $ownerRecord;

    // render(), save(), ...
}
```

`component()` is required. Without it the relation manager keeps its ordinary table and HTML. Passing a class that is not a Livewire component throws `InvalidArgumentException`.

Available settings have the same defaults and meaning as for `SplitView`: `component()`, `orientation()` / `vertical()`, `listWidth()`, `resizable()`, `persistWidth()`, `listColumns()`, `listTable()`, `keyboardShortcuts()`, `unsavedChangesAlert()`, `selectFirst()`, `stackBelow()`, `height()`, `emptyState()`, `maximizable()` and `rememberRecord()`. One default differs: `stackBelow()` is `'40rem'` (not `'48rem'`), because a relation manager sits inside a record page, often next to its sub-navigation, and would otherwise show one column at a time on a 1280px screen. The automatic height runs from the top of the table to the bottom of the screen (at least 20rem); a relation manager far down the page often reads better with a fixed `height('32rem')`. Widths and remembered records are stored separately for each relation manager and parent.

The record URL key defaults to `<relationship>-record`, for example `?orders-record=12`. Change it with `->queryStringKey('selected-order')`. Each relation manager has its own key; no `pane` key is read or written. Give managers with the same relationship different custom keys when showing them together.

On mount and every subsequent request the pane checks that the manager belongs to the page's resource (including grouped/configured managers), resolves the parent through that resource's tenant-scoped query, and checks page access, parent view or edit access, and the manager's `canViewForRecord()`. Children are looked up again through that parent's relationship, using the child's qualified primary key. HasMany, MorphMany and BelongsToMany are supported. Child view authorization follows Filament's relation manager rules: the related resource when configured, otherwise the model policy, including the manager's authorization flags. Missing, deleted, unrelated and unauthorized children all show the same unavailable message. Custom components must also authorize their own subsequent actions, as with `SplitView::component()`.

A relation manager inside a page already opened in a split view pane keeps its normal table, preventing nested split shells.

**Limitations:** only custom components open in relation panes. Related resource View/Edit pages and creation in the pane are unavailable; there is no full-page toolbar link. `pages()`, `defaultPage()`, `createInPane()` and `toggleable()` are not part of `RelationSplitView`. Panel `configureUsing()` defaults apply to `SplitView` only, because their closures are typed for that class. Configure relation defaults in your own relation manager base class.

## Splitter: panes of anything

`HasSplitView` is made for one thing: a resource table and the selected record. **`Splitter`** is the general part behind it: a schema component that cuts an area into panes with dividers people can drag. The panes hold any schema components — form fields, infolists, sections, table widgets, Livewire components — and a `Splitter` can sit inside a pane of another `Splitter`, so you can build dashboards like *left column split in two, a wide pane on the right, two full-width rows below*.

Use it in the `content()` of any Filament page (or of a resource page, or inside the pane of a split view):

```php
use Filament\Forms\Components\Textarea;
use Filament\Schemas\Schema;
use Qalainau\FilamentWarpSplitView\Schemas\Splitter;
use Qalainau\FilamentWarpSplitView\Schemas\SplitterPane;

public function content(Schema $schema): Schema
{
    return $schema
        ->statePath('data')
        ->components([
            Splitter::make([
                SplitterPane::make([
                    // anything: entries, sections, a table widget…
                ])->size('18rem')->minSize('12rem')->maxSize('50%'),
                SplitterPane::make([
                    Textarea::make('reply'),
                ]),
            ]),
        ]);
}
```

The first pane starts 18rem wide and can be dragged between 12rem and half of the width; the second pane takes the rest. Fields inside the panes are normal fields: `live()`, validation and the form's state path work as everywhere else.

### Nested panes

Put a `Splitter` **alone** in a `SplitterPane` and it fills that pane. Five panes — two on the left, one on the right, two full-width rows below:

```php
Splitter::make([
    SplitterPane::make([
        Splitter::make([
            SplitterPane::make([
                Splitter::make([
                    SplitterPane::make([/* numbers */]),
                    SplitterPane::make([/* tickets per agent */]),
                ])->vertical(),
            ])->size('22rem')->minSize('14rem')->maxSize('50%'),
            SplitterPane::make([
                Livewire::make(NewTickets::class), // a table widget
            ]),
        ]),
    ]),
    SplitterPane::make([Livewire::make(RecentOrders::class)])->size('35%'),
    SplitterPane::make([/* notes */])->size('6rem'),
])->vertical();
```

Each divider changes only the two panes next to it. A `Splitter` that shares its pane with other components does not fill the pane; it gets its own height (see [Height](#height-of-a-splitter)).

### `Splitter` methods

| Method | Default | What it does |
| --- | --- | --- |
| `Splitter::make(array\|Closure $panes)` | — | The panes. **Only `SplitterPane`** is accepted; anything else throws an `InvalidArgumentException` (an array is checked at once, a closure when the page is drawn). |
| `->vertical(bool $condition = true)` | side by side | Puts the panes one above the other. |
| `->orientation(Orientation\|string $orientation)` | `Orientation::Horizontal` | The same with the `Qalainau\FilamentWarpSplitView\Enums\Orientation` enum or `'horizontal'` / `'vertical'`. |
| `->height(?string $height)` | `null` (automatic) | The height of the area, any CSS length (`'32rem'`, `'70vh'`). See [Height](#height-of-a-splitter). |
| `->resizable(bool $condition = true)` | `true` | `false` keeps the dividers still: they are drawn as gaps, cannot be dragged or focused. |
| `->persist(?string $key)` | `null` (not kept) | Remembers where the dividers were left, **in this browser** (`localStorage`, under `warp-split-view-splitter:<key>`). Give every `Splitter` you want remembered its own key, for example `'dashboard'` and `'dashboard-top'`. A nested `Splitter` is not remembered unless it has a key of its own. |
| `->stackBelow(?string $width)` | `'48rem'` | When the `Splitter` itself is narrower than this, the panes are shown in one column, without dividers, each as tall as its content. `null` never stacks. See [Narrow screens](#narrow-screens-with-a-splitter). |
| `->contained(bool $condition = true)` | `true` | The default frame of every pane (see `SplitterPane::contained()`). A pane's own `contained()` wins. |

### `SplitterPane` methods

| Method | Default | What it does |
| --- | --- | --- |
| `SplitterPane::make(array\|Closure $schema = [])` | — | The components in the pane: any schema components. |
| `->size(?string $size)` | `null` | The starting width (side by side) or height (one above the other). Panes **without** a size share what is left. When **every** pane has a size, the last one is treated as having none, so that something takes up the change when the window is resized. |
| `->minSize(?string $size)` | `'4rem'` | How small the pane can be dragged. `%` is a part of the whole `Splitter`. |
| `->maxSize(?string $size)` | `null` | How large the pane can be dragged. |
| `->collapsible(bool\|Closure $condition = true, ?string $collapsedSize = null)` | `false`, `'2.5rem'` | Offer a button to fold the pane into a fixed rail. |
| `->collapsed(bool\|Closure $condition = true)` | `false` | Start folded; only applies together with `collapsible()`. |
| `->scrollable(bool $condition = true)` | `true` | Each pane scrolls on its own, with the thin scrollbar of the plugin. `false` cuts off what does not fit. |
| `->label(?string $label)` | `null` | The name screen readers say for the pane (`aria-label`); the pane becomes a `<section>`. |
| `->contained(bool $condition = true)` | the `Splitter`'s, `true` | `true` draws the pane as a card (background, rounded corners, shadow, padding). `false` takes the card away — use it when the pane holds a `Section`, a table or a widget that draws its own card, so there are no two frames. Scrolling and sizes stay the same; a 2px gap is kept so the inner card's shadow is not cut. A pane that only holds a nested `Splitter` never draws a card. |

`visible()`, `hidden()` and the other standard methods of Filament components work on a pane. A hidden pane is left out together with its divider.

Every length goes into a `style` attribute, so only plain CSS lengths are accepted: numbers with `px`, `rem`, `em`, `%`, `vw`, `vh`, `dvh`, `svh`, `lvh`, `0`, or `calc(…)` of those. Anything else throws an `InvalidArgumentException`.

### Dragging, keys and double-click

- A collapsible pane has an overlaid button. **Enter** on a divider toggles its preceding collapsible pane, or the following one if the preceding pane is not collapsible. Double-click also resets folded states to the `collapsed()` defaults.

- **Drag** a divider with the mouse, a pen or a finger. Only the two panes next to it change, and both stay between their `minSize()` and `maxSize()`. While dragging, the panes do not react to the pointer (tables and iframes do not steal it), and no text is selected.
- **Keys:** click or tab to a divider, then ← → (↑ ↓ when the panes are one above the other) move it 16px, with Shift 64px. Home and End move it as far as it goes. In right-to-left languages, ← and → follow the screen.
- **Double-click** a divider to put **all panes of that `Splitter`** back to their starting sizes. With `persist()`, the remembered sizes are forgotten too. Nested `Splitter`s keep theirs.
- Every divider is a focusable `separator` with `aria-orientation`, `aria-valuenow` (the size of the pane before it, in percent) and a label.
- When the window or the surrounding pane changes size, the panes are fitted again into their min and max.

### Collapsing a pane

Use a folding pane to make room for the work beside it:

```php
Splitter::make([
    SplitterPane::make([/* navigation */])->label('Navigation')
        ->size('20rem')->collapsible(collapsedSize: '3rem')->collapsed(),
    SplitterPane::make([/* workspace */]),
])->persist('workspace');
```

`collapsible()` is opt-in and accepts a boolean or closure. Its optional `collapsedSize` is a validated CSS length (default `2.5rem`); choose **at least 2.5rem** so the button fits. `collapsed()` accepts a boolean or closure and sets the initial state. Folding fixes the pane at that size, hides its content from focus and screen readers, and gives the space to the next pane (or the previous one for the last pane). Expanding restores its previous size within the panes' limits. Buttons work with `resizable(false)` too. A folded pane with a `label()` shows that name in its rail (written top to bottom when the panes are side by side), so people can see what is folded.

With `persist()`, folded states and previous expanded sizes are remembered alongside the sizes; old saved sizes still work. On narrow screens the buttons disappear and all contents are visible. Returning to a wide screen restores the folded state.

Each toggle emits a bubbling `warp-splitter-pane-toggled` event from the pane element, with `detail: { pane: 0, collapsed: true }`. `pane` is its zero-based original index, including hidden panes.

### Height of a Splitter

- **`height()` set:** that height.
- **The outermost `Splitter` on a page:** from where it starts down to the bottom of the screen, at least `20rem` — the same as the split view. When the page is longer than the screen, the page scrolls as usual.
- **Inside a scrolling pane** (a pane of another `Splitter` that it shares with other components, or the right side of a split view): down to the bottom of that pane, at least `20rem`.
- **Alone in a `SplitterPane`:** exactly the size of that pane.

### Narrow screens with a Splitter

When a `Splitter` is narrower than `stackBelow()` (48rem by default), its panes are shown in one column, without dividers, and each pane is as tall as its content — the page scrolls instead of the panes. Nested `Splitter`s follow the same rule with their own width, with one exception: a `Splitter` with the panes **one above the other** that sits in a pane does not stack while the `Splitter` around it is still side by side — its panes already use the full width. Going back to a wider window brings the dividers and the remembered sizes back.

### Splitter inside the split view

A page that opens on the right of a split view can use a `Splitter` too. For example, a View page with the details above and the relation managers below, so both stay on screen:

```php
use Filament\Resources\Pages\ViewRecord;
use Filament\Schemas\Schema;

class ViewCustomer extends ViewRecord
{
    public function content(Schema $schema): Schema
    {
        return $schema->components([
            Splitter::make([
                SplitterPane::make([$this->getInfolistContentComponent()])->size('45%'),
                SplitterPane::make([$this->getRelationManagersContentComponent()]),
            ])->vertical(),
        ]);
    }
}
```

On the right of the split view, the `Splitter` fills the height that is left under the page's heading, so the right side does not get a second scrollbar.

### Livewire, modals and SPA mode

- The panes are redrawn by Livewire like any other component: a `live()` field, sorting or paging a table in a pane updates only the content. The sizes set by dragging are not lost, because the `Splitter`, its panes and its dividers keep the attributes the browser set (`wire:ignore.self`).
- Modals opened from a pane (a table action, a header action) cover the whole screen, not just the pane: the panes have no `transform`, `filter` or `contain`.
- The JavaScript of `Splitter` is a separate file and is only loaded on pages that have one. With `->spa()`, moving between pages does not leave listeners behind.
- The panes look like Filament sections (a white or dark card). A pane that only holds a nested `Splitter` draws no card of its own, and `->contained(false)` takes the card away from a pane that holds a section or a table.

## List pages that override `table()` or `content()`

`HasSplitView` wraps the page's `content()` and `table()`. A List page that overrides them replaces the wrapping, so call it again yourself.

**Your own `table()`** — end it with `applySplitViewToTable()`, otherwise `listColumns()` and `listTable()` are not applied:

```php
use Filament\Tables\Table;

public function table(Table $table): Table
{
    $table = CustomerResource::table($table)->defaultSort('name');

    return $this->applySplitViewToTable($table);
}
```

**Your own `content()`** — wrap the part that contains the table in `SplitViewShell`:

```php
use Filament\Schemas\Components\EmbeddedTable;
use Filament\Schemas\Schema;
use Qalainau\FilamentWarpSplitView\Schemas\SplitViewShell;

public function content(Schema $schema): Schema
{
    return $schema->components([
        SplitViewShell::make([
            EmbeddedTable::make(),
        ]),
    ]);
}
```

Whatever you put inside `SplitViewShell::make([...])` is the left side. The shell must be used on a page that uses `HasSplitView`; otherwise it throws a `LogicException`.

## How it works

- The pane is a Livewire component of its own. It draws the resource's **real page class** (your `ViewCustomer`, `EditCustomer`, …) as a nested component. Because it is a separate component, selecting a record redraws only the pane — the table is not queried again.
- The pane remembers the open record and page and keeps them in the URL.
- Links and redirects inside the pane stay in the pane. After saving, deleting or creating, the page's `getRedirectUrl()` is read: a redirect to the list closes the pane and refreshes the table, a redirect to a page of the same resource opens that page in the pane, and any other address is opened for real.
- When a record is saved or deleted inside the pane, the table on the left is refreshed, so a changed name or a deleted row shows at once.
- Links in the pane that point to a record page of the same resource (for example the *Edit* button on the View page) switch the pane instead of leaving the screen.

## Authorization and multi-tenancy

Warp Split View does not add a permission system of its own; it uses the ones you already have.

- **Records** are found through the resource's Eloquent query (`getEloquentQuery()`), so global scopes apply. In a panel with Filament multi-tenancy, the query is also scoped to the current tenant, and "New" in the pane creates the record in the current tenant.
- **Pages** are opened only if the page's `canAccess()` says yes. View pages also need the resource's `canView()`, Edit pages `canEdit()`, and custom record pages and relation manager pages need `canView()` or `canEdit()`. The create form needs `canCreate()`. The page's own `mount()` checks again.
- **A record that does not exist, a record of another tenant and a record the person may not see all show the same message** — "This record is not available" — so the screen does not reveal which records exist.
- **The values `record` and `pane` come from the URL**, so they can be changed by anyone. They are checked on every request: the record is looked up again through the query, and the page must be in `pages()` and in the resource's `getPages()`.
- The List page of the pane is locked on the server and checked on every request; a page that does not use `HasSplitView` is refused.
- The sizes you set are written into a `style` attribute, so only plain CSS lengths are accepted.

Keep your policies right: the pane is exactly as strict as your resource.

## Limitations and good to know

- **Resource List pages use `HasSplitView`; relation managers use [`HasRelationSplitView`](#splitting-a-relation-manager) with `component()` only.** Relation panes do not open resource View/Edit or Create pages. A resource without a View or Edit page (modals only) can use [`component()`](#your-own-livewire-component-instead-of-a-page). For other pages, [`Splitter`](#splitter-panes-of-anything) splits any content.
- **`Splitter`: `visibleJs()` / `hiddenJs()` on a pane are not supported.** Use `visible()` / `hidden()` (decided on the server).
- **`Splitter`: when all panes have a size and the window becomes wider**, the last pane takes the extra room. If the last pane has a `maxSize()` that stops it, the extra room stays empty.
- **`Splitter`: a pane with `scrollable(false)`** cuts off what does not fit.
- **`#[Url]` parameters of a page in the pane** are read from the URL of the List page (`/customers?record=12&pane=notes&highlight=tea`), so they share the query string with the table's and with the two split view keys. Give them names that do not collide with those.
- **The Cancel button** of Edit and Create pages is not shown in the pane. It goes back in the browser history, which would leave the whole screen.
- **Sub-navigation** (the tabs or sidebar of a resource page group) is shown as a row of links in the pane instead of a sidebar, and the current page is marked. Clicking a link switches the pane.
- **Breadcrumbs** of the pages are hidden in the pane, and the page heading is a little smaller.
- **Esc and tooltips:** when a Filament tooltip is showing (for example over a toolbar button of the pane), Filament's first Esc only closes the tooltip; the next Esc goes back to the list.
- **Two `h1` headings:** the heading of the page in the pane is still an `h1`, so the screen has two (the List page's and the record page's).
- **Switching the split off or on reloads the page** (see [Turning the split on and off](#turning-the-split-on-and-off)).
- **Cursor pagination:** with cursor pagination, ↓ at the last row does not turn the table page (a cursor has no page number to go to). The normal and the simple pagination work.
- The width of the list is remembered in the browser, per List page, orientation and panel. It is not shared between people or devices. The same goes for `Splitter::persist()`, per key.

## Languages, dark mode and SPA mode

- **Ten languages:** English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, simplified and traditional Chinese. Every text of the plugin — the pane, the toolbar, the divider, the question about unsaved changes, the toggle — comes from the language files, and the texts that appear in the browser too. To change a text, override the translation in `lang/vendor/filament-warp-splitview`.
- **Dark mode:** the plugin uses Filament's colors and follows light and dark mode.
- **SPA mode** (`->spa()`): works. The split view handles the `wire:navigate` links of the list and the pane itself, so a row does not leave the screen.
- **Accessibility:** the list, the pane and the divider have labels; the divider is a focusable `separator` that can be moved with the keyboard.

## Content Security Policy (CSP nonce)

If your app sends a Content Security Policy without `'unsafe-inline'` in `script-src` and gives each response a nonce with Laravel's `Vite::useCspNonce()` (in a middleware, before the page is rendered), the plugin's inline scripts carry that nonce, so nothing is blocked. This is the small script that registers the plugin's Alpine components early on every panel page. Livewire and Filament add the same nonce to their own scripts. Without a nonce, the plugin outputs exactly the same HTML as before.

```php
use Illuminate\Support\Facades\Vite;

// In a middleware, before $next($request):
Vite::useCspNonce();

$response = $next($request);
$response->headers->set(
    'Content-Security-Policy',
    "script-src 'self' 'nonce-".Vite::cspNonce()."' 'unsafe-eval'",
);
```

Keep `'unsafe-eval'`: the Alpine.js bundled with Livewire evaluates `x-data` and `x-on` expressions with `new Function`.

## Testing

The pages in the pane are the same classes as the full pages, so you test them as you always do. To test the pane itself, use `SplitViewPane`:

```php
use Qalainau\FilamentWarpSplitView\Livewire\SplitViewPane;

use function Pest\Livewire\livewire;

it('opens the customer in the pane', function (): void {
    $customer = Customer::factory()->create();

    livewire(SplitViewPane::class, ['listPage' => ListCustomers::class])
        ->call('select', $customer->getKey())
        ->assertSee($customer->name)
        ->call('show', 'edit')
        ->assertSee('Save')
        ->call('close')
        ->assertSee('No record selected');
});
```

The methods of the pane: `select($key, $page = null)`, `show($page)`, `create()` and `close()`.

## Requirements

- PHP 8.3 or later
- Filament 5.8.3 or later
- Laravel 12 or 13

### Tested on

Before each release, the full test suite runs on PHP 8.3, 8.4 and 8.5 × Laravel 12 and 13 × SQLite, MySQL, MariaDB and PostgreSQL, with each database at its newest and its oldest supported version. A version is released only when every combination passes.
[See the results for each release](https://github.com/qalainau-labs/filament-warp-splitview-docs/tree/main/test-runs).

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. If the Warp tables live on a database connection other than the default one, add `--database=<connection>` to check the migrations and tenant rows there. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

## Support

Questions and bug reports: [warpui.com/support](https://warpui.com/support?plugin=splitview).

## License

Warp Split View is commercial software. See [LICENSE.md](LICENSE.md).

## Warp Table

Warp Split View also works with Warp Table’s canvas table (`->warp()`). Row clicks, highlighting, ↑/↓ and j/k navigation, Enter on the open row to move into the pane, page changes and returning focus from the pane use Warp Table’s optional JavaScript API. Native Filament tables continue to work as before.
