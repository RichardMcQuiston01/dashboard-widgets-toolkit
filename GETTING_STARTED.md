# GETTING STARTED

[Back to README](./README.md)

| [Prerequisites](#prerequisites) | [Installation](#installation) | [Working on the package](#working-on-the-package) | [Usage](#usage) | [Examples](#examples) | [Maker Toolkit compatibility](#maker-toolkit-compatibility) |

## Prerequisites

- Node.js 18+ or Bun 1.3+ (or any modern browser bundler).
- React 18 or later, only if you use `/react`.
- TypeScript is optional; type declarations are included.

[Back to Top](#getting-started)

## Installation

```bash
bun add @richardmcquiston01/dashboard-widgets-toolkit
# or
npm install @richardmcquiston01/dashboard-widgets-toolkit
```

Both `import` and `require` work, for every entry:

```js
const {
  resolveWidgets,
} = require('@richardmcquiston01/dashboard-widgets-toolkit/core');
```

[Back to Top](#getting-started)

## Working on the package

Contributing to the toolkit itself (not using it)? The scripts and
conventions are in [CLAUDE.md](./CLAUDE.md).

[Back to Top](#getting-started)

## Usage

### Core: define widgets, register providers, resolve

Each provider gets
your context and returns a payload (or throws). One failing provider never
breaks the dashboard: it comes back as an `error` widget with the reason.

```ts
import {
  defineWidget,
  emptyWidget,
  resolveWidgets,
  type WidgetContext,
  type WidgetProviders,
} from '@richardmcquiston01/dashboard-widgets-toolkit';

interface ShopContext extends WidgetContext {
  shopId: string;
}

const widgets = [
  defineWidget({
    key: 'revenue',
    title: 'Revenue',
    kind: 'KPI',
    sortOrder: 10,
  }),
  defineWidget({
    key: 'low-stock',
    title: 'Low stock',
    kind: 'ALERT_LIST',
    sortOrder: 20,
  }),
  defineWidget({
    key: 'monthly',
    title: 'Revenue by month',
    kind: 'GRAPH',
    sortOrder: 30,
    defaultSize: 'large',
  }),
  defineWidget({
    key: 'audit',
    title: 'Audit log',
    kind: 'TABLE',
    roles: ['admin'],
  }),
];

const providers: WidgetProviders<ShopContext> = {
  revenue: async ({ shopId }) => {
    const { current, previous } = await loadRevenue(shopId); // your code
    return {
      kind: 'KPI',
      value: current,
      previous,
      format: 'currency',
      label: 'Revenue',
    };
  },
  'low-stock': async ({ shopId }) => {
    const rows = await loadLowStock(shopId); // your code
    return {
      kind: 'ALERT_LIST',
      items: rows.slice(0, 5).map((row) => ({
        title: row.title,
        href: row.url,
        thumbnailUrl: row.thumbnailUrl,
        valueLabel: `${row.quantity} left`,
      })),
      total: rows.length,
      emptyText: 'Nothing low on stock.',
    };
  },
  monthly: async ({ shopId }) => {
    const months = await loadMonthly(shopId); // your code
    if (months.length === 0) return emptyWidget('No orders synced yet.');
    return {
      kind: 'GRAPH',
      chartType: 'bar',
      valueFormat: 'currency',
      xLabel: 'Month',
      series: [
        {
          name: 'Revenue',
          points: months.map((m) => ({ label: m.label, value: m.revenue })),
        },
      ],
    };
  },
};

const resolved = await resolveWidgets(widgets, providers, {
  shopId: 'shop-1',
  roles: ['owner'], // "audit" is skipped: it needs "admin"
});
// [{ definition, status: 'ok', data }, { definition, status: 'empty', emptyText }, ...]
```

Payloads are validated by default (turn it off with `{ validate: false }`
for trusted, typed providers). In a client, check JSON from your API the same
way:

```ts
import {
  resolvePayload,
  validateWidgetData,
} from '@richardmcquiston01/dashboard-widgets-toolkit';

const result = validateWidgetData(json, {
  widgetKey: 'revenue',
  expectedKind: 'KPI',
});
if (!result.ok) console.warn(result.error);
// 'Widget "revenue" (KPI): previous must be a finite number, got string.'

const widget = resolvePayload(definition, json); // ok, empty, or error with that message
```

### React: render a dashboard with the viewer's layout

```tsx
import { useEffect, useState } from 'react';
import {
  EMPTY_LAYOUT,
  parseLayout,
  serializeLayout,
  type DashboardLayout,
  type ResolvedWidget,
} from '@richardmcquiston01/dashboard-widgets-toolkit';
import { Dashboard } from '@richardmcquiston01/dashboard-widgets-toolkit/react';
import '@richardmcquiston01/dashboard-widgets-toolkit/styles.css'; // optional

export function ShopDashboard({ widgets }: { widgets: ResolvedWidget[] }) {
  // Read storage after mount, so the same code also works when rendered on
  // the server (there is no `localStorage` there).
  const [layout, setLayout] = useState<DashboardLayout>(EMPTY_LAYOUT);
  useEffect(() => {
    setLayout(parseLayout(localStorage.getItem('layout')));
  }, []);
  return (
    <Dashboard
      widgets={widgets}
      layout={layout}
      onLayoutChange={(next) => {
        setLayout(next);
        localStorage.setItem('layout', serializeLayout(next));
      }}
      locale="en-US"
      linkTarget="_blank"
      onRetry={(key) => refetch(key)} // your code: reload that widget
    />
  );
}
```

`Dashboard` orders widgets by the saved layout (saved order first, new widgets
appended by `sortOrder`, hidden ones removed), and gives each card move
earlier/later, hide and minimize buttons, plus a "Hidden:" bar to bring
widgets back. A minimized widget leaves the grid (so it stops taking space)
and waits in a "Minimized:" bar until the viewer expands it. Without
`onLayoutChange` it is read-only. Use `loadingWidgets` for placeholders while
data loads, and `WidgetGrid` for a plain grid with no layout controls.

Links open in the same tab unless you set `linkTarget` (for example
`"_blank"`); links that open a new tab get a small external-link icon and
"(opens in a new tab)" for screen readers (label `opensInNewTab`).

[Back to Top](#getting-started)

### Vue: render widgets

`/vue` draws the same widgets as `/react`, from the same payloads, with the same
`dwt-*` class names, so `styles.css`, themes and `classNames` work unchanged.
The markup is checked against the React renderers in the test suite. What is
built so far: the cards, one renderer per kind, the chart with its "View as
table" twin, searchable and sortable tables, selection, exports, freshness,
theming, `useWidgets`, and the layout-aware `Dashboard` (hide, show, minimize,
move earlier or later, locks, Customize/Done/Reset/Revert, pages) with
`useStoredLayout`, the Options dialog (`WidgetOptionsDialog`: title, width,
view, declared options) and clones (Duplicate in the Arrange menu, Delete in
the dialog), dashboard filters (`FilterBar`, `useDashboardFilters`) and the
detail view (`WidgetDetail`, `WidgetDetailDialog`, `useDetailData`), and drag
and drop (`draggable`: pointer, touch and keyboard, and onto another page's tab)
with swipe between pages. The design is in `docs/design/vue-renderers.md`.

```vue
<script setup lang="ts">
import {
  ResolvedWidgetCard,
  WidgetSettingsProvider,
  useWidgets,
} from '@richardmcquiston01/dashboard-widgets-toolkit/vue';
import '@richardmcquiston01/dashboard-widgets-toolkit/styles.css'; // optional
import { definitions, providers } from './widgets'; // your code

const { widgets, refresh, gridRef } = useWidgets(definitions, providers, {
  roles: ['owner'],
});
</script>

<template>
  <WidgetSettingsProvider locale="en-US" link-target="_blank">
    <div ref="gridRef" class="dwt-grid">
      <ResolvedWidgetCard
        v-for="widget in widgets"
        :key="widget.definition.key"
        :widget="widget"
        :on-retry="() => refresh(widget.definition.key)"
        :on-refresh="() => refresh(widget.definition.key)"
        freshness
      />
    </div>
  </WidgetSettingsProvider>
</template>
```

A `Dashboard` orders the widgets by the viewer's saved layout and adds the
layout controls when you give it `onLayoutChange`. Keep the layout in
`useStoredLayout`, which loads and saves it through a storage adapter (see
"Storing the layout") without ever blocking the first render:

```vue
<script setup lang="ts">
import {
  Dashboard,
  useStoredLayout,
  useWidgets,
} from '@richardmcquiston01/dashboard-widgets-toolkit/vue';
import {
  EMPTY_LAYOUT,
  createLayoutPersistence,
} from '@richardmcquiston01/dashboard-widgets-toolkit';
import { localStorageAdapter } from '@richardmcquiston01/storage-adapters/browser';
import { definitions, providers } from './widgets'; // your code

const { widgets, refresh } = useWidgets(definitions, providers, {});
const stored = useStoredLayout({
  persistence: createLayoutPersistence(localStorageAdapter()),
  scope: { dashboardKey: 'shop', userKey: 'u1' },
  definitions,
  defaultLayout: EMPTY_LAYOUT,
});
</script>

<template>
  <Dashboard
    :widgets="widgets"
    :layout="stored.layout.value"
    :on-layout-change="stored.setLayout"
    edit-mode="toggle"
    :backup="stored.backup.value"
    :on-backup="stored.setBackup"
    :active-page="stored.activePage.value"
    :on-active-page-change="stored.setActivePage"
    :on-retry="refresh"
    locale="en-US"
  />
</template>
```

`Dashboard` takes the same props as the React one for these features
(`overrideLocks`, `editMode`, `editing` / `defaultEditing` / `onEditingChange`,
`defaultLayout`, `toolbar`, `activePage` / `defaultActivePage` /
`onActivePageChange`, `backup` / `onBackup`, `maxRows`, `maxPages`, `theme` and
the card props `onRetry`, `onSelect`, `exportFormats`, `onExport`,
`onExportError`, `freshness`, `onRefresh`, `headingLevel`, and for filters and
the detail view `filters` / `filterValues` / `onFilterChange`, `loadDetail`,
`onOpenDetail`, `detail` / `defaultDetail` / `onDetailChange` and
`onExportDetail`). `WidgetGrid` is the
plain grid with no layout controls. The Arrange menu has Move earlier, Move
later, Options, Duplicate, Move to page and Hide. Duplicate stores a clone in
the layout; as in React, build the widgets you pass in with
`withClones(definitions, layout)` (for example in a `computed`) so the clone
appears and loads, and give `useWidgets` the same list. `useStoredLayout` returns refs (`layout.value`, `backup.value`,
`activePage.value`, `status.value`, `error.value`, `conflict.value`,
`remoteLayout.value`) and the same functions as the React hook; `scope` and
`definitions` can be refs or getters. Nothing is loaded while rendering on the
server.

How it differs from React:

- Components take their React props by the same names (`onRetry`, `onSelect`,
  `onToggleMinimized`, ...) and Vue slots where React takes nodes: the default
  slot of `WidgetCard` is its body, and its `actions` and `footer` slots add
  header controls and a footer. `ResolvedWidgetCard` has an `actions` slot.
- `useWidgets(definitions, providers, context, options)` takes `definitions` and
  `options` as a value, a ref or a getter, and returns `widgets` as a ref (read
  `widgets.value` in script, `widgets` in a template), plus `refresh`,
  `setOptions`, `setView`, `setFilterValues`, `release` and a `gridRef` to set
  as `ref="gridRef"`. Loading starts when the component mounts, never during
  server rendering, and `loadWhen: 'visible'`, `prefetch`, `refreshMs`,
  `optionValues`, `viewValues` and `filterValues` work as in React.
- `useDashboardFilters(filters, initial)` returns refs (`values.value`,
  `resolved.value`) and `setValues`, `setFilter` and `reset`; pass `values.value`
  to `Dashboard` and to `useWidgets` as `filterValues`. `useDetailData` takes
  its inputs as refs or getters, and `load` must be one of those too (give
  `() => loader`: a bare function is read as a getter).
- `WidgetSettingsProvider` takes `locale`, `link-target`, `class-names`,
  `labels`, `formatters` and `on-formatter-error` as props. A `custom` column's
  formatter returns what Vue can render (a string or `h(...)` nodes).
- `WidgetTheme` takes `theme` (from `createTheme`) and wraps its default slot.

[Back to Top](#getting-started)

## Examples

| [Layout functions on their own](#layout-functions-on-their-own) | [KPI deltas and formatting](#kpi-deltas-and-formatting) | [Styling with Tailwind (or any classes)](#styling-with-tailwind-or-any-classes) | [Widget width](#widget-width) | [Detail view](#detail-view) | [Searchable, sortable tables in the card](#searchable-sortable-tables-in-the-card) | [Declared options](#declared-options) | [Viewer settings: the Options dialog](#viewer-settings-the-options-dialog) | [Alternate views](#alternate-views) | [Clones](#clones) | [Locked widgets](#locked-widgets) | [Edit mode: Customize and Done](#edit-mode-customize-and-done) | [Storing the layout](#storing-the-layout) | [Pages of widgets (core)](#pages-of-widgets-core) | [Filling space](#filling-space) | [Loading data after the page renders](#loading-data-after-the-page-renders) | [Widget Builder](#widget-builder) | [Theming](#theming) | [Changing the text](#changing-the-text) | [Charts](#charts) |

### Layout functions on their own

Pure; the input is never mutated:

```ts
import {
  EMPTY_LAYOUT,
  hideWidget,
  moveWidgetUp,
  toggleMinimized,
  visibleWidgets,
} from '@richardmcquiston01/dashboard-widgets-toolkit';

const definitions = [
  { key: 'revenue', sortOrder: 10 },
  { key: 'low-stock', sortOrder: 20 },
  { key: 'monthly', sortOrder: 30 },
];
let layout = moveWidgetUp(definitions, EMPTY_LAYOUT, 'monthly');
layout = hideWidget(layout, 'low-stock');
layout = toggleMinimized(layout, 'revenue');
visibleWidgets(definitions, layout).map((d) => d.key); // ['revenue', 'monthly']
```

### KPI deltas and formatting

With an explicit locale:

```ts
import {
  formatValue,
  kpiDelta,
} from '@richardmcquiston01/dashboard-widgets-toolkit';

formatValue(1234.5, 'currency', { locale: 'en-GB', currency: 'GBP' }); // "£1,234.50"
kpiDelta(120, 100, { locale: 'en-US' });
// { percent: 20, direction: 'up', sentiment: 'good', text: '+20%', description: '+20% vs previous period' }
kpiDelta(120, 100, { higherIsBetter: false })?.sentiment; // 'bad' (e.g. refunds)
```

### Styling with Tailwind (or any classes)

Components keep their `dwt-*`
classes and append yours per slot. Skip `styles.css` entirely, or keep it and
override its custom properties:

```tsx
<Dashboard
  widgets={widgets}
  classNames={{
    card: 'rounded-lg shadow-sm',
    cardTitle: 'text-sm font-semibold',
  }}
/>
```

```css
.dwt-dashboard {
  --dwt-series-1: #567d62; /* your brand color for single-series charts */
  --dwt-radius: 4px;
}
```

Dark mode follows the OS setting unless the page sets `data-theme="light"`;
`data-theme="dark"` or a `dark` class on `<html>` forces it.

### Widget width

Give a widget a `width` to say how much of the row it
takes, in twelfths (like a 12-column grid): an integer from 2 to 12. A table
with many columns might want half the row:

```ts
defineWidget({
  key: 'top-products',
  title: 'Most popular products',
  kind: 'TABLE',
  width: 8,
});
defineWidget({
  key: 'ratings',
  title: 'Rating breakdown',
  kind: 'BAR_LIST',
  width: 4,
});
```

When any widget in a grid sets `width`, the grid becomes 12 columns
(`dwt-grid--twelve`) and each card spans `--dwt-width` columns. Widgets
without a `width` use one from their `defaultSize` (small 3, medium 4, large
6, full 12). Narrow grids give widgets more room: under 900px a widget gets
twice its width, under 560px it takes the whole row. `fill: 'width'` still
works, sharing the twelfths left over in a row (the core helper for custom
layouts is `fillWidthSpans(items)`). The validator rejects anything but an
integer from 2 to 12.

### Detail view

Set `detail: true` (or `{ title, pageSize }`) on a definition and `Dashboard`
adds a "View" eye button to the card (the title is clickable too). It opens a
modal dialog with search, per-column filters, sortable headers and paging.
Where the data comes from:

```tsx
// fetchAllRows is your code: it returns a DetailData (columns and rows).
<Dashboard
  widgets={widgets}
  loadDetail={(definition, { signal }) => fetchAllRows(definition.key, signal)}
/>
```

- `loadDetail` (close over your own context; the package never fetches)
  returns a `DetailData` table: columns with a `key`, rows of cells with
  `text` and an optional `value` used for sorting and filtering. It is called
  for every widget that sets `detail`, so branch on `definition.key`.
- Return `undefined` for a widget you have no extra data for. A TABLE with no
  `footer`, a BAR_LIST and a chart (the same table as "View as table") then
  show their own card data; for any other widget
  (or a TABLE with a footer, whose card holds only some of the rows) the
  dialog reports that there is no detail data.
- Without `loadDetail`, a TABLE with no `footer`, a BAR_LIST and a chart show
  their own card data and other widgets get no View button.
- A widget with `views` gets `options.view` in `loadDetail`: `base`, or the key
  of the view the provider supplies that the card is showing (converted views
  load the base). Return the rows behind that view, or `undefined` to use the
  card's own data when it is complete (a provider view of a chart or a bar list
  needs no loader).
- `onOpenDetail={(key) => navigate(...)}` replaces the built-in dialog so you
  can open your own page.
- The pieces are exported for your own layout: `WidgetDetail` (controlled by
  a `DetailQuery`), `WidgetDetailDialog` and `useDetailData`. In the core,
  `queryRows` does the filtering, sorting and paging (case- and
  accent-insensitive, numeric-aware), `serializeDetailQuery` /
  `parseDetailQuery` keep the query in a URL, and `validateDetailData` checks
  what your loader returns.

By default (client mode) `loadDetail` returns every row and the toolkit sorts,
filters and pages them in memory, which suits a few thousand rows.

**Server mode** is for data too big for that. Set
`detail: { mode: 'server', pageSize: 25 }` and your loader gets the viewer's
query and returns just that page plus `totalRows` (the rows matching the
search and filters across all pages):

```tsx
// A Prisma loader for an `order` table. The query is already validated by
// you; the toolkit only passes it on.
const loadDetail: DetailLoader = async (definition, { query, signal }) => {
  const where = query.search
    ? { customer_name: { contains: query.search, mode: 'insensitive' } }
    : {};
  const [rows, totalRows] = await Promise.all([
    prisma.order.findMany({
      where,
      orderBy: query.sort
        ? { [query.sort.column]: query.sort.direction }
        : { created_at: 'desc' },
      skip: (query.page - 1) * query.pageSize,
      take: query.pageSize,
    }),
    prisma.order.count({ where }),
  ]);
  return {
    columns: [
      { key: 'customer_name', label: 'Customer' },
      { key: 'total', label: 'Total', numeric: true },
    ],
    rows: rows.map((row) => [
      { text: row.customer_name },
      { text: formatMoney(row.total), value: row.total },
    ]),
    totalRows,
  };
};
```

- Every search, sort, filter or page change calls the loader again with the new
  `query` and aborts the request before it. The old page stays on screen
  (marked `aria-busy`) until the new one arrives. Typing waits 300 ms after the
  last key (`SERVER_INPUT_DEBOUNCE_MS`).
- Pages already loaded are remembered while the dialog is open, by query
  (`detailQuerySignature`; `createDetailPageCache` holds the last 20). Going
  back to an earlier page or sort shows its rows at once, marked busy, while the
  loader is asked again, so what you see is never left stale. Changing a
  dashboard filter or option, or a retry, starts over. Nothing is stored
  outside the open dialog.
- The loader must honor `query.page` and `query.pageSize`. The result is
  checked (`validateDetailData(data, subject, { mode: 'server', pageSize })`):
  `totalRows` is required, and more rows than a page is an error. Column keys
  are yours to map to database fields; only allow keys you listed in `columns`.
- If the viewer is on a page that no longer exists (rows were deleted), the
  dialog asks again for the last page (`clampServerQuery`).
- The card's own data is never a fallback in server mode: a loader that
  returns `undefined` shows an error.
- Building your own page? `useDetailData(definition, load, true, undefined,
options, { query })` does the loading and `WidgetDetail mode="server"` shows
  it. `serverPage` is the core function behind it.

**Deep links.** The package never reads or writes `location`; you keep the
open detail view in the URL with a controlled prop and a few pure helpers. The
URL looks like `?widget=top-products&sort=sold:desc&page=2` (with `q=` for the
search and `f.<column>=` for column filters; the page size is the widget's).

```tsx
const [detail, setDetail] = useState(() => readUrl());
function readUrl(): DetailLink | null {
  const parsed = parseDetailLink(location.search, definitions);
  return parsed.ok ? (parsed.value ?? null) : null; // or log parsed.error
}
useEffect(() => {
  const onPop = () => setDetail(readUrl());
  addEventListener('popstate', onPop);
  return () => removeEventListener('popstate', onPop);
}, []);

<Dashboard
  widgets={widgets}
  detail={detail}
  onDetailChange={(next, reason) => {
    setDetail(next);
    const url = `?${withDetailLink(location.search, next)}`;
    // Opening and closing are history entries (Back closes the dialog);
    // typing, sorting and paging replace the current one.
    if (reason === 'query') history.replaceState(null, '', url);
    else history.pushState(null, '', url);
  }}
/>;
```

- `detail` is `{ key, query, defaultPageSize? }` or `null` (closed); leave it out and `Dashboard`
  keeps the state itself (`defaultDetail` sets the initial one).
  `onDetailChange(next, reason)` has `reason` `'open'`, `'query'` or `'close'`.
- `parseDetailLink(queryString, definitions)` is ok with `undefined` when there
  is no `widget` parameter, and fails with a message naming the widget or
  parameter for an unknown widget, one without `detail`, or a malformed value.
  A link to a widget the viewer cannot see opens nothing.
- `serializeDetailLink(link)` writes the parameters; `withDetailLink(query,
link)` puts them into a query string that has your own parameters (`tab=...`),
  replacing old detail ones, and removes them for `null`.
- A filter or sort in the URL that names a column the loaded data does not
  have is dropped (`sanitizeDetailQuery`), so a stale link opens the table
  instead of an error. With Next.js use `useSearchParams` and `router.push` /
  `router.replace` the same way.
- In server mode a deep link loads the right page on open; client mode sorts,
  filters and pages the loaded rows to match.

**Rows per page and columns.** `detail: { pageSize: 25, pageSizes: [10, 25, 100],
columnVisibility: true }` adds a "Rows per page" select and a "Columns" menu to
the detail view. The viewer's choices are in the query (`pageSize`, `hidden`),
so they are in the deep link too (`size=100`, `hide=note`; `size` is left out
when it is the widget's own). Hidden columns are display only: search, filters
and sort still use them, a server-mode loader is not sent `hidden`, and the CSV
download leaves them out. Neither choice is saved in the layout. See
[docs/design/detail-view.md](./docs/design/detail-view.md).

### Searchable, sortable tables in the card

Set `tableControls: true` on a `TABLE` definition to put a search box and
sortable column headers in the card itself, so a small table needs no dialog.
Use `{ search: false }` or `{ sort: false }` to keep only one. They work on
the rows the card holds: with a `footer` ("and 12 more") rows were left out,
so pair it with `detail` to search the full list. Matching and sorting are the
detail view's (`queryRows`): case- and accent-insensitive, numeric-aware. The
validator rejects `tableControls` on any other kind.

### Selecting rows, bars and chart positions

Cards are display-only until you pass `onSelect`. Then table rows, bar-list
items, alert-list items and chart positions report a pick, and your app decides
what it means: navigate, open your own page, or filter other widgets.

```tsx
<Dashboard
  widgets={widgets}
  onSelect={({ widgetKey, kind, target }) => {
    if (widgetKey === 'recent-orders' && target.type === 'row') {
      router.push(`/orders/${target.cells[0]?.value ?? target.cells[0]?.text}`);
    }
  }}
/>
```

`target` is one of (types in the core, `WidgetSelection` / `SelectionTarget`):

- `{ type: 'row', index, cells }`: a `TABLE` row. `index` is the row's place in
  the payload's `rows`, even when the viewer sorted or searched the table, and
  `cells` carry your `text` and `value`.
- `{ type: 'bar', index, item }`: a `BAR_LIST` item.
- `{ type: 'alert', index, item }`: an `ALERT_LIST` item.
- `{ type: 'point', index, label, values }`: a chart position, with the x label
  and every series' value there (`{ series, value }`, `null` for a gap).

How it behaves:

- **Keyboard and pointer.** Table rows, bars and alert items put a real
  `<button>` on their label (in a table, the first cell that isn't a link), so
  Tab, Enter and Space work; clicking anywhere else on the row also selects.
  Clicking a link, button or input inside a row never selects. A chart keeps its
  arrow-key position (the tooltip), and Enter or Space selects it; a click on a
  position selects it too. The chart's description tells screen readers
  (`labels.chartSelectHint`).
- **Links win.** A cell or alert item with its own `href` stays a link and that
  item isn't selectable; a table row whose every cell is a link is selectable by
  click only.
- **Nothing is decided for you.** The dashboard doesn't open a dialog or filter
  anything. Combine it with the detail view's `detail` / `onDetailChange`, or
  with your own state.
- Also available on `WidgetGrid` (`onSelect`), and on `WidgetContent`,
  `TableWidget`, `BarListWidget`, `AlertListWidget` and `GraphWidget`, where it
  receives just the `target`.

Style the affordances with `.dwt-selectable` (the clickable row or item),
`.dwt-select` (the button) and `.dwt-chart--selectable`.

### Field types: email, url, image, color and custom

A `TABLE` column can say how its cells are shown with `type`. The default is
`text`. The other types read the cell's address, URL or color from its `value`
when that is a string, else from its `text`; the `text` is what's shown (and the
link text, image alt text or swatch label).

```ts
const people: TableWidgetData = {
  kind: 'TABLE',
  columns: [
    { label: 'Name' },
    { label: 'Email', type: 'email' },
    { label: 'Site', type: 'url' },
    { label: 'Photo', type: 'image' },
    { label: 'Brand', type: 'color' },
    { label: 'Status', type: 'custom', formatter: 'statusIcon' },
  ],
  rows: [
    [
      { text: 'Ann Lee' },
      { text: 'Ann Lee', value: 'ann@example.com' },
      { text: 'Acme', value: 'https://acme.example' },
      { text: 'Ann Lee, headshot', value: '/people/ann.jpg' },
      { text: 'Navy', value: '#123456' },
      { text: 'Active', value: 'active' },
    ],
  ],
};
```

- `email`: a `mailto:` link. A display name, a list of addresses or header
  parameters (`?cc=`, `?body=`) are refused.
- `url`: a link that opens in a new tab with `rel="noopener noreferrer"`. Absolute
  `http` and `https` only.
- `image`: an `<img>` with the text as its alt text, 2rem high. `http`, `https`
  and relative URLs only (no `data:`).
- `color`: a small swatch next to the text, never color alone. `#rgb` or
  `#rrggbb`.
- A value a type can't use falls back to the cell's plain text, and
  `validateWidgetData` / `validateDetailData` report it with its row and column
  (`rows[0][1].value "..." is not a plain email address`). A cell with its own
  `href` stays a link.
- Sorting and search keep using `text` and `value`, so the card's table controls,
  the detail view and the "View as table" twin behave the same. Column types
  carry over to the detail view.

`custom` names a formatter you register once; the definition stays JSON:

```tsx
<WidgetSettingsProvider
  formatters={{
    statusIcon: ({ value, text }) => (
      <StatusIcon status={String(value)} label={text} />
    ),
  }}
  onFormatterError={(problem) => console.warn(problem.message)}
>
  <Dashboard widgets={widgets} />
</WidgetSettingsProvider>
```

A formatter is given `{ widgetKey, columnKey, text, value, row }` (`columnKey` is
`c0`, `c1`, ... like sort and filter keys) and returns a `ReactNode`. It changes
what is drawn, not what the data is. The cell's text stays in the page as visually
hidden text, so an icon-only formatter still has an accessible name. A formatter
that is missing, throws, or returns something that fails to render shows the text
and calls `onFormatterError` with a message naming the widget, column and
formatter. `validateFormatters(columns, Object.keys(formatters))` checks ahead of
time that every `custom` column has one. Returned strings are escaped by React;
the toolkit adds no HTML sanitizer.

### Declared options

Give a widget `options` and each one has a default that providers receive. There
is no UI for choosing yet; you (or a stored viewer choice) supply the values.

```ts
const topSellers = defineWidget({
  key: 'top-sellers',
  title: 'Top sellers',
  kind: 'TABLE',
  options: [
    {
      key: 'limit',
      type: 'number',
      label: 'Rows',
      min: 5,
      max: 50,
      default: 10,
    },
    {
      key: 'period',
      type: 'dateRange',
      label: 'Period',
      default: 'last30',
    },
    {
      key: 'order',
      type: 'sort',
      label: 'Order',
      columns: [
        { key: 'c0', label: 'Name' },
        { key: 'c1', label: 'Sold' },
      ],
      default: 'c1:desc',
      apply: 'client',
    },
  ],
});

const providers = {
  'top-sellers': async (context, definition, { signal, options }) => {
    // options.limit === 10, options.period === 'YYYY-MM-DD/YYYY-MM-DD'
    return loadTopSellers(options.limit, options.period, signal);
  },
};
```

- Resolved values are in `ProviderOptions.options` (always present, `{}` when
  the widget declares none) and on the resolved widget as `widget.options`.
  Invalid or unknown chosen values are ignored in favor of the default.
- `dateRange` accepts a preset (`today`, `yesterday`, `last7`, `last30`,
  `last90`, `thisMonth`, `lastMonth`, `thisYear`, `lastYear`) or an ISO
  interval and arrives as an interval; pass `timeZone` and `now` in the resolve
  options to control "today".
- `sort` and `columns` apply to `TABLE` (keys `c0`, `c1`, ...) and `BAR_LIST`
  (`label`, `value`). With `apply: 'client'` the toolkit sorts or trims the
  payload it got and the choice is not part of the cache key; otherwise your
  provider receives the value (a truncated table needs that).
- Cache keys gain `?name=value` for non-default provider-facing values, so
  different choices never share a cached answer.
- With `useWidgets`, pass `optionValues` (by widget key) or call `setOptions`;
  only widgets whose resolved values changed reload, and the old data shows as
  `stale` meanwhile. `createWidgetLoader` has `setOptions(key, chosen)` and an
  `optionValues` starting point.
- A `sort` option also sets the table card's header sort and the detail view's
  starting sort.

### Viewer settings: the Options dialog

While editing (`editMode="toggle"`), each card's Arrange menu has an **Options…**
item. It opens a dialog where the viewer can change the widget's **title**, its
**width** (2 to 12 twelfths of the row, inside the definition's `minWidth` and
`maxWidth`), whether it may **grow to fill** empty space in its row, and every
option the widget declares. Apply, Discard, Reset to defaults and Revert to
before editing each ask first, with an inline ✓ / ✕. Nothing is saved until
Apply.

The choices are stored in the layout as `layout.settings`, so whatever persists
the layout (`useStoredLayout`, `serializeLayout`) saves them too. Layouts without
settings are byte-identical to before.

```tsx
import { optionValuesFromLayout } from '@richardmcquiston01/dashboard-widgets-toolkit/core';

const stored = useStoredLayout({/* ... */});
// Feed the chosen option values to the provider; Reset sends the defaults back.
const optionValues = useMemo(
  () => optionValuesFromLayout(definitions, stored.layout),
  [stored.layout]
);
const { widgets } = useWidgets(definitions, providers, context, {
  optionValues,
});

<Dashboard
  widgets={widgets}
  layout={stored.layout}
  onLayoutChange={stored.setLayout}
  editMode="toggle"
/>;
```

`Dashboard` applies the viewer's title, width and Flexible choice itself; only the
option values need the wiring above.

- **Limits.** `minWidth` and `maxWidth` on a definition keep a table from being
  squeezed or a KPI tile from being stretched; the width list in the dialog stops
  at them. Titles are plain text, at most 80 characters, and can't repeat another
  widget's title (compared trimmed and case-insensitively).
- **Locks.** `locked: { options: true }` (included in `locked: true`) hides
  Options for that widget and makes the layout ignore any settings saved for it.
  `overrideLocks` lifts it for an administrator.
- **Reset layout** restores the arrangement only; titles, widths and option
  values stay. **Revert changes** restores everything from before editing.
- **Server side.** `normalizeLayout(definitions, layout)` also cleans settings:
  it drops unknown widgets and locked widgets, clamps widths, trims titles, drops
  options a definition didn't declare or whose values are invalid, and makes
  titles unique by appending "(#2)". Run it where the layout is saved. Option
  values still reach your provider as untrusted input: validate them there too.
- **Without the UI.** `setWidgetSettings`, `clearWidgetSettings`,
  `applySettings`, `effectiveDefinitions` and `isTitleInUse` are plain functions
  if you want your own settings screen. `WidgetOptionsDialog` is exported to use
  the dialog on its own.
- **Labels and styling.** New `DashboardLabels` entries (`menuOptions`,
  `optionsFor`, `apply`, `resetToDefaults`, ...) and a `dialog` class slot;
  classes are `dwt-options-dialog`, `dwt-options`, `dwt-options-field`.

### Dashboard filters

A filter is a choice made once for the whole dashboard (a date range, a store, a
segment) instead of card by card. Declare filters the way you declare widget
options (`choice`, `number`, `boolean`, `text` and `dateRange`, with defaults),
give the same list and the chosen values to `useWidgets` and `Dashboard`, and
every provider receives the resolved values as `options.filters`.

```tsx
import {
  Dashboard,
  useDashboardFilters,
  useWidgets,
} from '@richardmcquiston01/dashboard-widgets-toolkit/react';
import type { DashboardFilter } from '@richardmcquiston01/dashboard-widgets-toolkit';

const filters: readonly DashboardFilter[] = [
  { key: 'period', type: 'dateRange', label: 'Period', default: 'last30' },
  {
    key: 'store',
    type: 'choice',
    label: 'Store',
    default: 'all',
    choices: [
      { value: 'all', label: 'All stores' },
      { value: 'north', label: 'North' },
    ],
  },
];

const providers = {
  revenue: async (context, definition, { signal, filters }) => {
    // filters.period === 'YYYY-MM-DD/YYYY-MM-DD', filters.store === 'all'
    return loadRevenue(filters.period, filters.store, signal);
  },
};

function SalesDashboard() {
  const chosen = useDashboardFilters(filters);
  const { widgets } = useWidgets(definitions, providers, context, {
    filters,
    filterValues: chosen.values,
  });
  return (
    <Dashboard
      widgets={widgets}
      filters={filters}
      filterValues={chosen.values}
      onFilterChange={chosen.setValues}
    />
  );
}
```

- `Dashboard` shows a filter bar above the cards when it has `filters` and
  `onFilterChange`. `FilterBar` is also exported for placing it yourself. The
  choices belong to you: `useDashboardFilters(filters, initial)` keeps them in
  state, or keep them in the URL or storage and pass them back. They are not part
  of the saved layout.
- A widget gets every filter unless its definition lists the ones it uses:
  `filters: ['store']` receives only `store`, and `filters: []` ignores filters.
  A widget reloads only when a filter it uses changes, keeping what it shows
  (marked `stale`) until the new data arrives.
- Values are checked like options: a choice that isn't valid for its filter is
  ignored in favor of the default, and a `dateRange` arrives as an ISO interval
  (use `timeZone` and `now` in the resolve options to control "today"). Treat a
  `text` filter that reaches a query as untrusted input.
- Cache keys gain `filter.name=value` for the filters a widget uses when they
  differ from the defaults, so different choices never share a cached answer.
  `createWidgetLoader` has `setFilterValues(values)` and `filters` /
  `filterValues` starting points.
- A widget's detail loader receives the same values as `options.filters`
  (server-mode detail views need them to match the card), and a resolved widget
  carries them as `widget.filters`.
- `validateDashboardFilters(filters)` checks a list ahead of time, and
  `resolveFilterValues(filters, chosen)` gives the values a provider will see.

### Exporting: CSV, SVG and PNG

Turn on download buttons on loaded cards by listing the formats you want:

```tsx
<Dashboard widgets={widgets} exportFormats={['csv', 'svg', 'png']} />
```

`'csv'` applies to tables, bar lists and charts and to the detail view; `'svg'`
and `'png'` to charts. The CSV file holds the same rows as the card's "View as
table" (a table's footer is left out; a chart has the x label and one column per
series), is named after the title (`recent-orders.csv`), and prefixes a quote to
text a spreadsheet would run as a formula (`=...`, `+...`, `-...`, `@...`; plain
numbers like `-5` are left alone). A chart exports as a standalone picture: the
legend (redrawn inside the image), the `<title>` and `<desc>`, a background, and
the colors as painted on screen, so a dark theme exports dark. The PNG is drawn
at 2x for sharp text.

To handle the file yourself (save it on a server, or fetch every row first), pass
`onExport={(file) => ...}`; `file` is a text file (`csv`, `svg`: `text`) or a PNG
(`blob`). `onExportError` receives a readable message when a download fails.

The detail view gets a **Download CSV** button too. In client mode the file holds
every row the viewer's search, filters and sort select, not only the page on
screen. A server-mode detail view holds one page, so give `Dashboard`
`onExportDetail` to fetch the rest:

```tsx
<Dashboard
  exportFormats={['csv']}
  onExportDetail={async ({ widgetKey, query, totalRows }) => {
    // query: the viewer's search, filters and sort, page 1, pageSize = totalRows.
    const all = await loadAllRows(widgetKey, query);
    return all; // DetailData: the package builds the file. Return nothing if you saved it yourself.
  }}
/>
```

Without `onExportDetail`, server-mode detail views have no export button (client
mode is unaffected). `queryToCsv(data, query)` does the same filtering for your
own code.

The same text is available without React, for a server response or a script:

```ts
import {
  widgetToCsv,
  detailToCsv,
  exportFileName,
} from '@richardmcquiston01/dashboard-widgets-toolkit';

const csv = widgetToCsv(widget.data, {
  cells: 'value',
  delimiter: ';',
  byteOrderMark: true,
});
if (!csv.ok) throw new Error(csv.error);
```

`cells: 'value'` exports the sort values (1234 instead of "$1,234.00") so a
spreadsheet can calculate. For your own chart buttons, `chartToSvg(figureElement)`
and `svgToPng(result)` are exported. See
[docs/design/export.md](./docs/design/export.md).

#### Printing

`styles.css` includes an `@media print` block, so printing the page (or "Save as
PDF") gives a clean report with no setup: card buttons, the Customize toolbar,
page tabs, drag handles and the filter reset are hidden; each card stays on one
sheet; bar and line colors print (`print-color-adjust: exact`); a chart prints
with its table twin open (browsers with `::details-content`, Chromium 131+); and
an open detail view prints in full. Only the active page prints, and minimized
cards stay minimized, since both are the viewer's choices. Control the paper
size and margins with your own `@page` rule.

### Freshness: "Updated 2 minutes ago", refresh and failed reloads

Show how old each card's data is, and let viewers refresh a card:

```tsx
const { widgets, refresh } = useWidgets(definitions, providers, context, {
  refreshMs: 60_000, // optional polling
});

<Dashboard widgets={widgets} freshness onRefresh={refresh} />;
```

- `freshness` shows "Updated 2 minutes ago" under each loaded card, from the
  widget's `updatedAt` (the time its provider answered, or when a cache stored
  it). The words stay current by themselves: one timer per card fires only when
  the text changes. The exact time is in the tooltip and the `<time>` element.
- `onRefresh` adds a refresh button to each loaded card (pass `useWidgets`'s
  `refresh`). It is busy while the widget reloads. Without `freshness` you still
  get the button, and the other way round.
- **A failed refresh keeps the last good data.** A reload that fails (the
  button, `refreshMs` polling or `refresh()`) no longer turns a card that has
  data into an error card: the data stays and the widget carries `refreshError`
  (which names the widget and what failed). With `freshness` the line then reads
  "Couldn't refresh. Showing data from 5 minutes ago" with a badge (the error in
  its tooltip). Press refresh to retry; success clears it. A first load that
  fails, or a reload after a filter, option or view change (the old data answers
  a different question), still shows the error card.
- While a refresh runs the widget is marked `stale: true` (this was already so
  for cached data and filter changes).

The age words come from `formatAge(updatedAt, now, { locale, justNow })` in the
core, which you can use anywhere (`ageOf` and `msUntilAgeChanges` too). Labels:
`updatedAgo`, `justNow`, `refreshFailed`, `refreshFailedHint`, `refreshWidget`,
`refreshing`; class slot `freshness`. See
[docs/design/freshness.md](./docs/design/freshness.md).

### Alternate views

A widget can offer other ways to show its data. Declare `views`; each is built
from the widget's own payload by a named conversion (plain data, so definitions
stay JSON). The widget's own `kind` is always available as the view `base`.

```ts
defineWidget({
  key: 'top-products',
  title: 'Top products',
  kind: 'TABLE',
  baseViewLabel: 'Table', // default: the kind's name
  defaultView: 'bars', // 'base' (default) or a view key
  views: [
    {
      key: 'bars',
      label: 'Bars',
      kind: 'BAR_LIST',
      convert: { type: 'tableToBarList', label: 0, value: 1 },
    },
    {
      key: 'chart',
      label: 'Chart',
      kind: 'GRAPH',
      convert: {
        type: 'tableToGraph',
        label: 0,
        values: [1, 2],
        chartType: 'bar',
      },
    },
  ],
});
```

Conversions: `tableToBarList`, `tableToGraph` (1 to 8 series columns),
`barListToTable`, `graphToTable` and `barListToGraph`. A table's numbers come
from `TableCell.value`, not the text ("$1,234.00"); a cell without one makes the
widget show an error that names the widget, view, row and column. Column
indexes refer to the table as the provider returns it after any `columns`
option is applied. Conversions are lossy (a bar list has no other columns) and
a table with a `footer` converts only the rows it holds. Switching is instant:
there is no second load.

- **The viewer's choice.** When a definition declares `views`, the Options dialog
  shows a **View** field and the choice is stored as `layout.settings[key].view`.
  `locked.options` also locks the view; the widget then shows its `defaultView`.
- **Without the UI.** `applyView(widget, viewKey)`, `convertView`,
  `viewChoices`, `effectiveViewKey` and `viewNote` are plain functions.
  `validateWidgetDefinition` checks keys, kinds, column indexes and `defaultView`.

#### Views your provider supplies

Some views can't be built from the widget's own payload: a trend behind a KPI,
a table behind an alert list. Declare the view **without `convert`** and your
provider supplies it. It is called with `options.view` set to that view's key
(`'base'` for the widget's own kind) and returns a payload of the view's `kind`:

```ts
defineWidget({
  key: 'revenue',
  title: 'Revenue',
  kind: 'KPI',
  views: [{ key: 'trend', label: 'Trend', kind: 'GRAPH' }],
});

const providers = {
  revenue: async (context, definition, { view, signal }) =>
    view === 'trend'
      ? await loadRevenueTrend(context, signal)
      : await loadRevenueKpi(context, signal),
};

const viewValues = useMemo(
  () => viewValuesFromLayout(definitions, stored.layout),
  [stored.layout]
);
const { widgets } = useWidgets(definitions, providers, context, {
  optionValues,
  viewValues,
});
```

- **One load per view.** Only the view being shown loads; the card shows
  loading until it arrives. Each provider view is cached apart
  (`revenue?view=trend`), so switching back is instant when you pass a `cache`.
  Converted views and `base` all load the base payload, so switching among them
  reloads nothing.
- **Wiring.** `viewValuesFromLayout(definitions, layout)` lists the widgets that
  have a provider view (an empty string means "no choice", so a Reset reaches the
  loader). `useWidgets` also returns `setView(key, view)`, and
  `createWidgetLoader` has `setView` and a `viewValues` starting point.
- **Validation.** The payload is checked against the view's `kind` (an error names
  the widget and what was expected). Options you declare reach the provider for
  every view; `sort` and `columns` options with `apply: 'client'` only apply to
  the base payload, since they name its columns.
- **Mixing.** A widget can have both: converted views for a quick look and a
  provider view for the data a conversion can't build. A clone's provider view
  loads through the original's provider like any other load.
- **Without the hook.** `resolveWidgets(..., { viewValues })` and `resolvePayload`
  take the same map, and `loadViewKey` / `loadViewKind` say what will be asked.
  A provider written before this release ignores `options.view` and always
  returns the base payload; a widget with a provider view needs it to branch.

### Clones

A viewer can **Duplicate** a widget from its Arrange menu to keep it twice with
different settings: another view, width, title or option values. The clone is
stored as `{ key, from }` in `layout.clones` (key `orders#1`, `orders#2`, ...),
its settings under its own key in `layout.settings`, and it loads through the
original's provider. Its Options dialog opens straight away; picking another
view suggests a title such as "Recent Orders Chart", otherwise the title is
"Recent Orders (#1)". Clones have a **Delete this widget** button in the
dialog (with the usual ✓ / ✕ confirmation); originals can only be hidden.

Clones are widgets as far as loading is concerned, so give `useWidgets` the
definitions with the clones added:

```tsx
import {
  normalizeLayout,
  optionValuesFromLayout,
  withClones,
} from '@richardmcquiston01/dashboard-widgets-toolkit/core';

const all = useMemo(
  () => withClones(definitions, stored.layout),
  [stored.layout.clones]
);
const optionValues = useMemo(
  () => optionValuesFromLayout(all, stored.layout),
  [all, stored.layout]
);
const { widgets } = useWidgets(all, providers, context, { optionValues });

<Dashboard
  widgets={widgets}
  layout={stored.layout}
  onLayoutChange={stored.setLayout}
  editMode="toggle"
/>;
```

- **Providers.** A clone's definition has `sourceKey` (the original's key), so
  the loader calls `providers[sourceKey]`. A provider that switches on
  `definition.key` should use `definition.sourceKey ?? definition.key`. The
  cache key also uses the original's key plus the option values, so a clone
  with the same option values reuses the original's cached payload.
- **Adding or deleting a clone** changes the definitions. `useWidgets` updates
  its running loader in place: cards already loaded keep their data, and only
  the new clone loads.
- **Rules.** A clone of a clone is a clone of the original. Clones never inherit
  locks, so the viewer can always move, hide and delete them. A clone exists
  only while its original does; `normalizeLayout` drops the rest, along with
  their settings. A clone key that matches a real widget key is ignored.
- **Locks.** `locked: { clone: true }` (included in `locked: true`) hides Duplicate
  for that widget and makes `normalizeLayout` drop clones of it. `overrideLocks`
  lifts it for an administrator.
- **Room.** In a paged layout Duplicate is disabled, with the reason in its
  accessible name, when the page can't hold the clone's width (about 4 rows by
  default). A layout without pages has no limit.
- **Reset layout** keeps clones (and their settings); **Revert changes** restores
  the pre-edit layout, clones included.
- **Without the UI.** `duplicateWidget(definitions, layout, key)` returns the new
  layout and the clone's key (or an error saying why not), `deleteClone(layout,
key)`, `canDuplicate`, `withClones`, `cleanClones`, `nextCloneKey` and
  `suggestedViewTitle` are plain functions. Labels: `menuDuplicate`, `duplicate`,
  `duplicateBlocked`, `duplicated`, `optionsDelete`, `confirmDelete`, `deleted`
  and `suggestedViewTitle`.

### Locked widgets

Set `locked: true` on a definition when viewers must not rearrange it (a
compliance notice, a system status tile). It can't be moved, hidden or
minimized, and `Dashboard` leaves out those controls. Use an object to lock only
some: `locked: { move: true }` pins the widget but still lets viewers hide or
minimize it.

A widget locked against moving is **pinned**: its place comes from the
definitions (its `sortOrder` among the visible widgets), never from the saved
layout, and the other widgets rearrange around it. Hiding widgets above a pinned
one shifts it up with them, so the arrangement never has gaps.

A lock is what the UI offers, not security. Run `enforceLocks` where you save a
layout:

```ts
const layout = enforceLocks(definitions, parseLayout(request.body.layout));
await saveLayout(userId, serializeLayout(layout));
```

For administrators, either build their definitions without `locked`, give them a
separate admin view, or pass `overrideLocks` to `Dashboard` for the roles you
trust (and `enforceLocks(..., { overrideLocks: true })` on the server only for
those users). `overrideLocks` never changes the locks themselves.

### Edit mode: Customize and Done

By default `Dashboard` shows an **Arrange** icon (four arrows) and a minimize
button on every card whenever you pass `onLayoutChange`. Arrange opens a small
floating menu with Move earlier, Move later, the pages the widget can move to
(with a paged layout) and Hide; items a lock covers are left out, and Move
earlier or later is disabled at the ends. Set `editMode="toggle"` to show the
controls only after the viewer presses **Customize**, so a stray click can't
rearrange the page:

```tsx
<Dashboard
  widgets={widgets}
  layout={layout}
  onLayoutChange={saveLayout}
  editMode="toggle"
  defaultLayout={organizationDefault} // what Reset layout restores
/>
```

While editing, the toolbar offers **Done**, **Reset layout** and **Revert
changes**; cards get a dashed outline, a "Hidden:" bar for restoring widgets,
and a lock icon on locked ones. Reset puts the order, hidden and minimized lists
back to `defaultLayout` (default: `sortOrder`), and Revert restores the layout
as it was when Customize was pressed. Both ask first with an inline "✓" / "X"
confirmation (focus starts on "X", Escape means no). Minimizing, and the
"Minimized:" bar, work outside edit mode too, unless a widget locks it.

To use your own button, control it with `editing` and `onEditingChange` and
hide the built-in toolbar with `toolbar={false}`. The text is overridable
(`labels.customize`, `done`, `reset`, `revertChanges`, `confirmReset`,
`confirmRevert`, `locked`, and more), and the toolbar takes the `toolbar`
class slot. With `overrideLocks`, locked cards show "locked for viewers"
instead.

### Drag and drop

Add `draggable` to `Dashboard` and each card shows a grip button (labelled
"Reorder Revenue") next to the Arrange menu, wherever the layout controls
show (always, or only while Customize is on):

```tsx
<Dashboard widgets={widgets} layout={layout} onLayoutChange={save} draggable />
```

- **Pointer, touch and pen.** Press the grip and move: the card follows the
  pointer, the card it would land on gets an indicator (the page behind scrolls
  near the top and bottom edge), and releasing there moves it into that
  slot. Escape or a cancelled touch aborts. Only the grip drags, so text
  selection and links inside cards keep working.
- **Keyboard.** On the grip, Space or Enter picks the card up, the arrow keys
  move it (one position per press, stepping over pinned widgets), Space or
  Enter drops it and Escape cancels. Moving focus away also cancels. Each step
  is announced in a live region (`labels.pickedUp`, `movedTo`, `dropped`,
  `dragCancelled`).
- **One save per move.** `onLayoutChange` is called once, on drop (a keyboard
  drag does not save each arrow press). The commit is the same `moveWidget` as
  the move buttons, so pinned widgets have no grip and cannot be dropped
  onto, and hidden widgets are skipped.
- **The move buttons stay** in the Arrange menu: they are the single-pointer
  alternative that WCAG 2.5.7 asks for.
- **Styling.** `.dwt-drag-handle`, `.dwt-card--dragging`, `.dwt-card--grabbed`,
  `.dwt-card--drop-before` / `-after`. The indicator color is
  `--dwt-drop-indicator` (default: `--dwt-focus`).
- **Your own handles.** The decisions are pure core functions: `dropTargetKey`
  (hit-testing on card rectangles), `dropPlacement`, `reorderOnto`,
  `listPosition` and `autoScrollStep`; `usePointerReorder` is the React hook.
  To use a drag library instead, call `moveWidget` or `reorderOnto` in its
  drop handler.

Dragging between pages and onto a page tab are not built; use "Move to page".

### Storing the layout

The package never reads or writes storage itself. You write a small **adapter**
for where layouts live; the toolkit supplies everything around it.

```ts
import {
  createLayoutPersistence,
  type StorageAdapter,
} from '@richardmcquiston01/dashboard-widgets-toolkit/core';

// Consumer code, so localStorage is fine here.
const localStorageAdapter: StorageAdapter = {
  async get(key) {
    try {
      const value = window.localStorage.getItem(key);
      return { ok: true, value: value === null ? null : { value } };
    } catch (cause) {
      return {
        ok: false,
        code: 'unavailable',
        error: `Could not read "${key}": ${String(cause)}`,
      };
    }
  },
  async set(key, value) {
    try {
      window.localStorage.setItem(key, value);
      return { ok: true, value: { value } };
    } catch (cause) {
      const full =
        cause instanceof DOMException && cause.name === 'QuotaExceededError';
      return {
        ok: false,
        code: full ? 'quota' : 'unavailable',
        error: `Could not write "${key}": ${String(cause)}`,
      };
    }
  },
  remove: async (key) => {
    window.localStorage.removeItem(key);
    return { ok: true, value: null };
  },
  // Other tabs, via the storage event.
  subscribe(key, onChange) {
    const listener = (event: StorageEvent): void => {
      if (event.key === key) {
        onChange(event.newValue === null ? null : { value: event.newValue });
      }
    };
    window.addEventListener('storage', listener);
    return () => window.removeEventListener('storage', listener);
  },
};

const persistence = createLayoutPersistence(localStorageAdapter);
```

An adapter has `get`, `set` and optionally `remove` and `subscribe`. It never
throws for expected failures: it returns `{ ok: false, code, error }` with a
code (`unavailable`, `quota`, `forbidden`, `conflict`, `invalid`, `corrupt`) and
a message that names the key. Return a `revision` (an ETag, a row version) from
`get` and `set` and honor `ifRevision` in `set` to get conflict detection.

In React, `useStoredLayout` joins it to `Dashboard`:

```tsx
const stored = useStoredLayout({
  persistence,
  scope: { dashboardKey: 'sales', userKey: user.id },
  definitions,
  defaultLayout, // shown until loaded and when nothing is stored
});

<Dashboard
  widgets={widgets}
  layout={stored.layout}
  onLayoutChange={stored.setLayout}
/>;
```

- The dashboard never waits on storage. A failed load or save keeps the
  in-memory layout working and sets `stored.error` (and `status: 'error'`).
- Saves are debounced (`saveDelayMs`, default 500) and flushed when the page is
  hidden.
- `load` repairs what it reads with `normalizeLayout`, so a stored layout never
  shows widgets that no longer exist; a bare layout from `serializeLayout` is
  read as is. Layouts over `maxBytes` (default 64 KB) are refused with a message
  that names the size.
- When the adapter has revisions, a conflicting save follows `onConflict`:
  `'ask'` (default: `status: 'conflict'`, then `stored.resolveConflict('mine' |
'theirs')`), `'overwrite'`, `'keep-theirs'`, or a function
  `(mine, theirs) => layout` to merge.
- A change from another tab or device is applied at once when there are no
  unsaved edits; otherwise it is offered as `stored.remoteLayout`, which you
  accept or ignore with `stored.resolveRemote('use' | 'ignore')`.
- `stored.backup` / `stored.setBackup` keep a pre-edit snapshot under its own key.
  Pass them to `Dashboard` as `backup` / `onBackup`: the dashboard hands over the
  snapshot when an edit session starts and `null` when it ends (`setBackup(null)`
  removes the stored copy, so the adapter needs `remove`). A snapshot still stored
  when editing starts is taken as an interrupted session and Revert goes back to
  it, so Revert survives a reload mid-edit.
- `stored.activePage` / `stored.setActivePage` remember the page in view under a
  separate `:page` key. Pass them as `activePage` / `onActivePageChange`; until a
  page is loaded `activePage` is `undefined` and the dashboard starts on its first.

Wrappers turn one adapter into another: `withPrefix`, `withFallback(primary,
secondary)` (a server first, localStorage when it's down), `withReadCache`,
`readOnly`, `withRetry` (you pass `sleep`, so the core has no timers),
`withEncoding` (compression or your own encryption) and `withLogging` (keys and
codes, never values). `memoryAdapter()` is for tests and server rendering.

On the server, treat a posted layout as untrusted: run
`normalizeLayout(definitions, parseLayout(body))` before saving, take the user
from the session (never from the request), and enforce the size limit.

### Pages of widgets (core)

A dashboard can be split into pages, like the home screens of a phone. A layout
without `pages` is one implicit page, so nothing changes for existing layouts.
Each page has its own `order`, `hidden` and `minimized` lists, a title, and a
capacity of `maxRows` rows of 12 columns (default 4, per page or per call).
Widgets are never split: a widget that doesn't fit in the rest of a row starts
the next row whole, and a page that needs more rows than it allows overflows to
another page.

```ts
import {
  addPage,
  moveWidgetToPage,
  normalizeLayout,
  pageRoom,
  pageWidgets,
} from '@richardmcquiston01/dashboard-widgets-toolkit';

const added = addPage(layout, { title: 'Inventory' }); // Result<DashboardLayout>
if (!added.ok) throw new Error(added.error);
const moved = moveWidgetToPage(definitions, added.value, 'low-stock', 'page-1');
if (!moved.ok) showMessage(moved.error); // e.g. 'Page "Inventory" has no room for ...'

pageRoom(definitions, layout, 'page-1'); // { maxRows, rowsUsed, rowsFree }
pageWidgets(definitions, layout, 'page-1'); // visible widgets, in order
```

- `definition.page` names a widget's home page (a page key or title): widgets no
  page lists yet show there, and a widget locked against moving always does.
- `pageLayout` and `withPageLayout` give one page as an ordinary layout, so the
  move, hide and minimize functions work on a page unchanged.
- Rows are counted the way the grid draws them (`placeRows`), and widgets
  marked `fill: 'width'` grow into the leftover columns without adding a row.
- Run `normalizeLayout(definitions, parseLayout(input), { maxRows })` where you
  save a layout. It drops unknown widgets, enforces locks, keeps each widget on
  one page, fixes titles, and moves overflow, in order, to the next page with
  room or a new page. Nothing is hidden to make room.

#### Pages in `Dashboard`

Pass a layout with `pages` and `Dashboard` shows a tab list and renders only the
page in view. With one page (or none) there is no page bar.

```tsx
<Dashboard
  widgets={widgets}
  layout={layout} // has pages
  onLayoutChange={saveLayout}
  maxRows={4} // rows a page holds; a page's own maxRows wins
  activePage={pageKey} // optional: controlled
  onActivePageChange={setPageKey}
/>
```

- **Tabs and dots.** Tabs are a real `tablist` (arrow keys, Home and End move and
  select; names read "Page 2 of 3: Sales"). Under 640px they collapse to dots
  with Previous and Next buttons. Page changes are announced.
- **Swipe.** On a touch screen, swiping left or right on the page changes page
  (left is the next page, as on a phone's home screen; right-to-left layouts
  flip). It never starts on a button, link, field, drag handle or a table that
  scrolls sideways, it does not wrap past the first or last page, and a mostly
  vertical movement is a scroll. The page bar stays the baseline: nothing
  depends on the gesture. `swipeDirection` and `adjacentPageKey` (core) and
  `usePageSwipe` (React) are exported if you build your own page container.
- **Drag onto a tab.** With `draggable`, drag a card by its handle onto another
  page's tab (or dot) to move it there: the tab is outlined while the card is
  over it, solid when the page can take the card and dashed when the drop would
  be refused (no room, or the widget is pinned), and releasing runs the same
  move as the Arrange menu's "Move to page", with the same refusal message. The
  view stays on the current page. A lone widget on a paged dashboard gets a
  handle too, so a page can be emptied this way. The Move to page menu stays as
  the single-pointer alternative. `tabAtPoint` (core) and the `tabsRef` / `tabFor`
  / `onDropOnTab` options of `usePointerReorder` are exported for your own page bar.
- **Lazy loading by page.** Only the page in view is rendered, so with
  `useWidgets(..., { loadWhen: 'visible' })` (and `gridRef` around the
  dashboard) widgets on other pages load the first time their page is shown, and
  keep their data when the viewer comes back.
- **Prefetching the neighbouring pages.** So a swipe lands on data,
  `nearPageWidgetKeys(definitions, layout, activeKey, reach)` names the widgets
  on the pages next to the one in view (`reach` defaults to 1). Pass them as
  `prefetch` to `useWidgets` with `loadWhen: 'visible'`: they start once the
  cards in view have finished loading (never before), and a new list replaces
  the old one, so a page the viewer already left is not fetched.

  ```tsx
  const { widgets, gridRef } = useWidgets(definitions, providers, ctx, {
    loadWhen: 'visible',
    prefetch: nearPageWidgetKeys(definitions, layout, pageKey),
  });
  ```

  `loader.prefetch(keys)` is the same on the core loader. It pairs with
  releasing: prefetch `reach` pages, release the pages beyond `keep`.

- **Releasing far-away pages.** A page keeps its data after the viewer leaves it,
  which is what makes going back instant but also means a long-lived dashboard
  with many pages only grows. `release(keys)` from `useWidgets` (with
  `loadWhen: 'visible'`) drops the payloads of widgets you name: they show as
  loading and load again the next time their card appears, from your `cache`
  first when you pass one, so a returning viewer sees the old numbers at once
  (marked stale) and fresh ones a moment later. `farPageWidgetKeys(definitions,
layout, activeKey, keep)` names the widgets on pages more than `keep` pages
  (default 1, the neighbours) from the page in view:

  ```tsx
  const { widgets, release, gridRef } = useWidgets(
    definitions,
    providers,
    ctx,
    {
      loadWhen: 'visible',
      cache,
    }
  );
  useEffect(() => {
    release(farPageWidgetKeys(definitions, layout, pageKey, 1));
  }, [pageKey, layout, release]);
  // <div ref={gridRef}><Dashboard widgets={widgets} activePage={pageKey} .../></div>
  ```

  A widget whose card is on screen is never released, option and view choices
  survive a release, and with `loadWhen: 'mount'` `release` does nothing (those
  widgets were promised up front). `loader.release(keys)` is the same on the
  core loader.

- **Editing.** With `onLayoutChange`, editing shows **Add page**, Rename, Move
  left/right and Delete (a trash icon; it asks first) for the page in view. Add
  page asks for a name first, and Escape or ✕ drops the new page again. The
  card's Arrange menu lists the other pages with their free rows and a
  "New page…" choice. Moves, restores and deletes that would overflow a page are
  refused with a message ("Page "Stock" has no room for "Alpha": it would need
  row 3, and the page allows 2."). `maxPages` caps how many pages can be added.
- Labels are overridable (`pageBar`, `pageTabName`, `addPage`, `moveToPage`,
  `pageFull`, `emptyPage`, and more); messages from the core functions are
  English text from `pages.ts`.

### Filling space

By default each card is only as big as its content, so a
short card beside a tall one leaves a gap. Set `fill` on a widget definition
to have it use the free space in its grid row:

```ts
defineWidget({
  key: 'countries',
  title: 'Orders by country',
  kind: 'BAR_LIST',
  fill: 'height',
});
defineWidget({ key: 'notes', title: 'Notes', kind: 'TEXT', fill: 'width' });
defineWidget({
  key: 'trend',
  title: 'Trend',
  kind: 'GRAPH',
  defaultSize: 'large',
  fill: 'both',
});
```

| `fill`   | Effect                                                                             |
| -------- | ---------------------------------------------------------------------------------- |
| `height` | Stretches the card to the height of its row (`dwt-card--fill-height`).             |
| `width`  | Widens the card to take the columns left over in its row (`dwt-card--fill-width`). |
| `both`   | Both.                                                                              |

`Dashboard` and `WidgetGrid` work out the spans from the rendered grid (so it
follows your CSS and the container width) and set `grid-column: span N` on
width-filling cards; on the server, and before the first measurement, the
grid simply lays out normally. The same helper is exported from the core as
`fillColumnSpans(items, columns)` for custom layouts, and `WidgetCard` takes
`fill` and `columnSpan` props.

### Loading data after the page renders

Render the dashboard first and let
each widget's data arrive on its own. `useWidgets` returns placeholders
immediately (so first paint and server rendering never wait), starts every
provider after mount, and replaces each card as its own data arrives:

```tsx
import {
  Dashboard,
  useWidgets,
} from '@richardmcquiston01/dashboard-widgets-toolkit/react';

const { widgets, refresh } = useWidgets(definitions, providers, context, {
  timeoutMs: 8000, // a provider that takes longer becomes an error card
  refreshMs: 60_000, // optional polling; skips widgets still loading
});

return <Dashboard widgets={widgets} onRetry={(key) => refresh(key)} />;
```

Providers receive an `AbortSignal` as a third argument (`(context, definition,
{ signal })`); pass it to `fetch` so a timeout, a refresh or leaving the page
stops the request. Existing two-argument providers keep working.

- `loadWhen: 'visible'` also waits until a card is near the viewport. Attach
  the returned `gridRef` to an element around the dashboard.
- `cache` (your own `{ get, set }` storage: memory, `localStorage`, ...) shows
  the last payload instantly as `stale` while a fresh load runs. Cached
  payloads are validated again, and a failing cache never fails a widget.
- Keep `definitions`, `providers`, `context` and `cache` referentially stable
  (module constants or `useMemo`); a changed value restarts loading.
- Not using React? `createWidgetLoader` (core) is the same logic with
  `subscribe`/`getSnapshot`, `load`, `refresh` and `dispose`; `resolveWidget`
  and `resolveWidgets` accept `timeoutMs`, `signal` and `cache` too.

### Live widgets: streams

A provider answers once. A stream keeps answering: it is handed `emit` and
calls it whenever new data arrives (a WebSocket message, a server-sent event, a
timer). The toolkit opens nothing itself; the stream function is yours, so
credentials and transports stay in your code.

```tsx
import type { WidgetStreams } from '@richardmcquiston01/dashboard-widgets-toolkit/core';

const streams: WidgetStreams<AppContext> = {
  'live-orders': (context, definition, { emit, fail, status, signal }) => {
    const socket = new WebSocket(context.ordersUrl);
    socket.onopen = () => status('connected');
    socket.onmessage = (message) => emit(toLiveKpi(JSON.parse(message.data)));
    socket.onerror = () => fail(new Error('The orders feed dropped.'));
    socket.onclose = () => status('closed');
    return () => socket.close(); // runs when the feed must stop
  },
};

const { widgets } = useWidgets(definitions, providers, context, {
  streams, // keep it stable, like providers
  minIntervalMs: 1000, // at most one repaint per second per card
  onStreamStatus: (key, status) => console.debug(key, status),
});
```

- A key in `streams` wins over the same key in `providers`, which may then be
  left out. The card is `loading` until the first `emit`.
- Every `emit` is validated like a provider result. A malformed message shows
  an error on the card (or, if it already has data, keeps the data and sets
  `refreshError`); the next good message recovers it. `fail(cause)` does the
  same for a dropped connection.
- `minIntervalMs` coalesces bursts: the first emit after a quiet spell shows at
  once, later ones in the interval are held and only the newest is shown.
- `refresh(key)` (the card's Refresh or Retry) stops the feed and starts it
  again, which is a reconnect. A change to the widget's options, view or
  filters does the same, and the handlers carry the new `options`, `view` and
  `filters`. `refreshMs` polling skips running feeds.
- The `signal` aborts and the returned cleanup runs when the feed stops:
  refresh, removal, release of a far-away page, or leaving the page. Late
  `emit` calls after that are ignored.
- `timeoutMs` and the `cache` do not apply to a stream (the cache is still read
  for the first paint but streams never write it).
- Vue: the same `streams`, `minIntervalMs` and `onStreamStatus` options on
  `useWidgets` from `./vue`; in the core, the same keys on `createWidgetLoader`.

### Adapters and payload builders

A provider that reads an API usually does three things: fetch, map the response
to a payload, and handle "nothing there". `defineAdapter` splits the first two
and the builders do the third. The core still never fetches: the `fetch` (or the
Prisma query) is yours, in a `DataSource`.

```ts
import {
  bindProviders,
  defineAdapter,
  toTable,
  type DataSource,
  type Mapper,
} from '@richardmcquiston01/dashboard-widgets-toolkit';

interface OrdersResponse {
  readonly orders: readonly {
    id: string;
    customerName: string;
    totalCents: number;
  }[];
}

// Gets raw data: transport, auth and errors are yours. Pass the signal on.
const ordersSource: DataSource<ShopContext, OrdersResponse> = {
  id: 'orders-recent',
  async load(context, { signal }) {
    const response = await fetch(`${context.apiBaseUrl}/orders?limit=5`, {
      headers: { Authorization: `Bearer ${context.accessToken}` },
      signal,
    });
    if (!response.ok) {
      throw new Error(
        `Orders API returned ${response.status} ${response.statusText}.`
      );
    }
    return (await response.json()) as OrdersResponse;
  },
  // Optional: widgets that name the same id and scope share one running load.
  scope: (context) => context.shopId,
};

// Pure: raw data in, payload out. Test it with a plain object.
const ordersTable: Mapper<OrdersResponse, 'TABLE', ShopContext> = (
  raw,
  context
) =>
  toTable(raw.orders, [
    { label: 'Order', cell: (order) => ({ text: `#${order.id}` }) },
    { label: 'Customer', cell: (order) => ({ text: order.customerName }) },
    {
      label: 'Total',
      numeric: true,
      cell: (order) => ({
        text: formatValue(order.totalCents / 100, 'currency', {
          locale: context.locale,
          currency: context.currency,
        }),
        value: order.totalCents,
      }),
    },
  ]);

const bound = bindProviders(definitions, {
  'recent-orders': defineAdapter('TABLE', ordersSource, ordersTable),
});
if (!bound.ok) throw new Error(bound.error); // lists every mismatch at once
// bound.value is a normal WidgetProviders: pass it to resolveWidgets or useWidgets.
```

- `defineAdapter(kind, source, mapper)` returns a normal provider. The mapper
  may only return that kind's payload (or an empty state); the compiler checks
  it, and at run time the adapter checks the widget's kind and the mapped
  payload's kind too, naming the widget and the source. A thrown error from
  `load` or the mapper shows on that card with the widget's key, and the
  validator still checks the mapped payload with its field path.
- `DataSource.scope(context, options)` is how sharing is opted in. Return a
  string naming everything that changes the request (the user, a date range,
  the option values it reads): while a load with the same `id` and scope is
  running, another call waits for it instead of loading again. The shared load
  gets the first caller's options, and its signal aborts only when every
  waiting caller has aborted. Without `scope`, nothing is shared.
- A view your provider supplies (a `views` entry without `convert`) is a
  different kind from the adapter's, so those widgets need a hand-written
  provider; the adapter's kind checks skip any view but the base one.
- `bindProviders(definitions, providers)` returns a `Result`: every active
  widget needs a provider under its `providerKeyOf` (clones and builder
  widgets find theirs), an adapter must build the kind its widget is, and a
  provider no widget uses is reported (a typo in a key) unless you pass
  `{ allowUnused: true }`, which you want when the list is not every widget
  that can exist (builder widgets, clones you add later). Pass
  `{ streams }` (the same object you give the loader) and a stream-fed widget
  needs no provider; a stream no widget uses is reported the same way.
- The builders (`toText`, `toKpi`, `toGauge`, `toTable`, `toBarList`,
  `toAlertList`, `toGraph`) only construct payloads. `toTable`, `toBarList` and
  `toGraph` return an empty state for an empty list (with `emptyText` if you
  give one). `toAlertList` never does: an empty alert list is good news, which
  its payload carries as its own `emptyText`. Optional fields you leave out are
  left out, not set to `undefined`.

### Widget Builder

The `./builder` subpath lets an administrator (not a developer) make widgets
from a form. The library ships the headless part: pure functions that create
and edit a definition as JSON. You build the screen and keep the JSON. **Data
stays code:** the builder can only combine what you registered and described.

Describe each provider once, next to where you register it:

```ts
import { defineSource } from '@richardmcquiston01/dashboard-widgets-toolkit/builder';

const productsSource = defineSource({
  key: 'products', // the key in `providers`
  label: 'Product sales',
  kind: 'TABLE', // what the provider returns
  columns: [
    { label: 'Product' },
    { label: 'Sold', numeric: true },
    { label: 'Revenue', numeric: true },
  ],
  options: [
    {
      key: 'limit',
      type: 'number',
      label: 'Rows',
      min: 3,
      max: 20,
      default: 5,
    },
    {
      key: 'order',
      type: 'sort',
      label: 'Order by',
      apply: 'client',
      columns: [
        { key: 'c1', label: 'Sold' },
        { key: 'c2', label: 'Revenue' },
      ],
      default: 'c2:desc',
    },
  ],
  views: [{ key: 'trend', label: 'Trend', kind: 'GRAPH' }], // your own `options.view`
  detail: { mode: 'client' },
});
```

Then each function returns a `Result` with a definition that is always valid:

```ts
import {
  addView,
  availableViews,
  exposeOption,
  newWidget,
  uniqueWidgetKey,
  updateWidget,
  validatePatch,
} from '@richardmcquiston01/dashboard-widgets-toolkit/builder';

const created = newWidget(productsSource, {
  key: uniqueWidgetKey('best sellers', existingKeys),
  title: 'Best sellers',
});
if (!created.ok) return showError(created.error);

let widget = created.value;
for (const step of [
  (w) => exposeOption(productsSource, w, 'order', { default: 'c1:desc' }),
  (w) => updateWidget(productsSource, w, { width: 6, roles: ['manager'] }),
  (w) => addView(productsSource, w, availableViews(productsSource, w)[0]!.view),
]) {
  const next = step(widget);
  if (!next.ok) return showError(next.error); // names the widget, field and rule
  widget = next.value;
}
```

- `updateWidget` changes plain fields (`title`, `description`, `roles`, `width`,
  `locked`, `detail`, `filters`, `defaultView`, ...). `key`, `kind` and `source`
  are fixed; options and views have their own functions.
- `validatePatch(source, widget, patch)` returns every problem by field, for
  showing next to form inputs, without making a definition. Keep the form's own
  draft state: an empty title is not a definition.
- `availableViews` lists what the source can serve: its own views and the
  conversions its `columns` allow (a bar list needs a numeric column).
- A widget may narrow a source's option (a smaller range, fewer choices, a
  different default or label), never widen it.

Store `serializeDefinitions(list)` (a `{ version, definitions }` text) in your
database and read it back on the server:

```ts
import {
  mergeDefinitions,
  parseDefinitions,
} from '@richardmcquiston01/dashboard-widgets-toolkit/builder';

const parsed = parseDefinitions(storedText, [productsSource /* , ... */]);
if (!parsed.ok) return showError(parsed.error);
for (const skipped of parsed.value.skipped) {
  console.warn(`Widget ${skipped.key} skipped: ${skipped.error}`);
}
const { definitions, clashes } = mergeDefinitions(
  codeDefinitions,
  parsed.value.definitions
);
// pass `definitions` to <Dashboard> as usual
```

**An admin screen in React.** `useWidgetDraft` holds the form's state and the
building blocks draw the parts that repeat:

```tsx
import {
  WidgetOptionsForm,
  WidgetPreview,
  WidgetViewsForm,
  useWidgetDraft,
} from '@richardmcquiston01/dashboard-widgets-toolkit/react';

function WidgetEditor({ source, definition, onSave }) {
  const draft = useWidgetDraft(source, definition);
  return (
    <>
      <label>
        Title
        <input
          value={draft.patch.title ?? draft.definition.title}
          onChange={(event) => draft.setField('title', event.target.value)}
        />
      </label>
      {draft.problems['title'] && <p role="alert">{draft.problems['title']}</p>}

      <WidgetOptionsForm draft={draft} />
      <WidgetViewsForm draft={draft} />
      <WidgetPreview source={source} definition={draft.candidate} />

      <button
        disabled={Object.keys(draft.problems).length > 0}
        onClick={() => {
          const saved = draft.commit();
          if (saved.ok) onSave(saved.value);
        }}
      >
        Save
      </button>
    </>
  );
}
```

**An admin screen in Vue.** `./vue` has the same blocks (`useWidgetDraft`,
`WidgetOptionsForm`, `WidgetViewsForm`, `WidgetPreview`) with the same markup.
`useWidgetDraft` returns an object of getters over reactive state, so read
`draft.…` inside a template or render function (don't destructure it), and
`source` and `policy` may be refs or getters:

```vue
<script setup lang="ts">
import {
  WidgetOptionsForm,
  WidgetPreview,
  WidgetViewsForm,
  useWidgetDraft,
} from '@richardmcquiston01/dashboard-widgets-toolkit/vue';

const props = defineProps<{
  source: SourceDescription;
  definition: WidgetDefinition;
}>();
const emit = defineEmits<{ save: [definition: WidgetDefinition] }>();
const draft = useWidgetDraft(() => props.source, props.definition);

function save(): void {
  const saved = draft.commit();
  if (saved.ok) emit('save', saved.value);
}
</script>

<template>
  <label>
    Title
    <input
      :value="draft.patch.title ?? draft.definition.title"
      @input="
        draft.setField('title', ($event.target as HTMLInputElement).value)
      "
    />
  </label>
  <p v-if="draft.problems['title']" role="alert">
    {{ draft.problems['title'] }}
  </p>

  <WidgetOptionsForm :draft="draft" />
  <WidgetViewsForm :draft="draft" />
  <WidgetPreview :source="source" :definition="draft.candidate" />

  <button :disabled="Object.keys(draft.problems).length > 0" @click="save">
    Save
  </button>
</template>
```

Plain fields (`title`, `width`, `roles`, `locked`, ...) are edits waiting to be
committed, so a half-typed title never becomes a definition; `draft.candidate`
is what the definition would be with them, or the last valid one while they
have problems. Options and views change `draft.definition` at once, and the
forms show a refused change's reason beside it. `WidgetPreview` draws the real
card from the source's `sample` (add a `sample` payload to `defineSource`), with
no provider call. Pass `labels` to the forms to change their words, and import
the optional stylesheet: the forms' tokens work outside a dashboard.

A stored definition names its provider in `source`, so it loads like any other
widget (clones of it too). A row whose source was removed, or that no longer
fits its source, is skipped with a reason instead of rendering a broken card;
a stored widget never replaces a code widget with the same key. Run
`parseDefinition(s)` on your server before saving and before serving: the
browser's checks are for the form only, and a definition cannot name a provider
you did not register.

**Viewer-created widgets.** The same functions let a viewer, not an
administrator, make widgets for themselves. A `BuilderPolicy` says what they
may do; build it on the server for the signed-in user, and check every save
against it:

```ts
import {
  defineBuilderPolicy,
  parseViewerDefinitions,
  validateViewerSave,
  viewerSources,
} from '@richardmcquiston01/dashboard-widgets-toolkit/builder';

// On the server, from the authenticated user (never from the request).
const policy = defineBuilderPolicy({
  sources: ['products', 'countries'], // an allow-list: absent or empty allows none
  maxWidgets: 5,
  keyPrefix: `u-${user.id}-`, // keeps users' keys apart
  // editable: title, description, width and defaultView unless you list more
  maxOptions: 3,
  maxViews: 2,
});

// Saving: the browser sends JSON, the server decides.
const saved = validateViewerSave({
  policy,
  sources: allSources,
  submitted: request.body,
  previous: storedRowOrUndefined, // the widget being replaced, if any
  owned: theirStoredWidgets, // for the quota
});
if (!saved.ok) return reply(400, saved.error); // names the widget and the rule
await store(user.id, saved.value);

// Loading their widgets: rows the policy no longer allows come back in `skipped`.
const mine = parseViewerDefinitions(storedText, allSources, policy);
```

`validateViewerSave` refuses a source outside the allow-list, a key without the
prefix (or a key that changes on an update), a new widget past `maxWidgets`, too
many options or views, a widget over `maxSize`, and any field outside `editable`
that differs from what is stored, so a viewer cannot send `roles` or `locked` at
all and a value an administrator set on their widget survives their edits.
`viewerSources(policy, allSources)` is the list for the "new widget" picker and
`viewerWidgetKey(policy, title, existingKeys)` makes a prefixed unique key.
Storing and serving only the signed-in user's widgets is yours: the library has no
notion of an owner. The check is pure, so it cannot see two saves racing: count
and insert in one transaction. In React, pass the policy to the draft and the
forms follow it:

```tsx
const draft = useWidgetDraft(source, definition, { policy });
// draft.editable: the plain fields to show; draft.limits: options and views left.
// WidgetOptionsForm and WidgetViewsForm hide "Add" once a limit is reached.
```

The browser's checks are for the form. The server runs `validateViewerSave` with
a policy it built itself.

[Back to Top](#getting-started)

### Theming

Every color, the font and the main spacing come from `--dwt-*` custom
properties. The optional `styles.css` sets them on `.dwt-dashboard` and
`.dwt-card` (light, and dark by `prefers-color-scheme`, `data-theme="dark"` or a
`dark` class on `<html>`). Override any of them in your own CSS, or generate the
CSS with `createTheme`.

| `createTheme` key                       | Variable                                                         | Light                                                             | Dark                                                              |
| --------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `surface`                               | `--dwt-surface`                                                  | `#fcfcfb`                                                         | `#1a1a19`                                                         |
| `page`                                  | `--dwt-page`                                                     | `#f9f9f7`                                                         | `#0d0d0d`                                                         |
| `text`                                  | `--dwt-text`                                                     | `#0b0b0b`                                                         | `#ffffff`                                                         |
| `textSecondary`                         | `--dwt-text-secondary`                                           | `#52514e`                                                         | `#c3c2b7`                                                         |
| `textMuted`                             | `--dwt-text-muted`                                               | `#6b6a66`                                                         | `#a3a29b`                                                         |
| `border`                                | `--dwt-border`                                                   | `rgba(11, 11, 11, 0.1)`                                           | `rgba(255, 255, 255, 0.1)`                                        |
| `grid`                                  | `--dwt-grid`                                                     | `#e1e0d9`                                                         | `#2c2c2a`                                                         |
| `baseline`                              | `--dwt-baseline`                                                 | `#c3c2b7`                                                         | `#383835`                                                         |
| `crosshair`                             | `--dwt-crosshair`                                                | `#898781`                                                         | `#898781`                                                         |
| `link`                                  | `--dwt-link`                                                     | `#1c5cab`                                                         | `#86b6ef`                                                         |
| `focus`                                 | `--dwt-focus`                                                    | `#2a78d6`                                                         | `#3987e5`                                                         |
| `good`                                  | `--dwt-good`                                                     | `#006300`                                                         | `#0ca30c`                                                         |
| `bad`                                   | `--dwt-bad`                                                      | `#d03b3b`                                                         | `#e66767`                                                         |
| `meterTrack`                            | `--dwt-meter-track`                                              | `#cde2fb`                                                         | `#104281`                                                         |
| `barTrack`                              | `--dwt-bar-track`                                                | `#f0efec`                                                         | `#383835`                                                         |
| `buttonHover`                           | `--dwt-button-hover`                                             | `rgba(11, 11, 11, 0.06)`                                          | `rgba(255, 255, 255, 0.08)`                                       |
| `series` (1 to 8)                       | `--dwt-series-1` to `-8`                                         | `#2a78d6 #eb6834 #1baf7a #eda100 #e87ba4 #008300 #4a3aa7 #e34948` | `#3987e5 #d95926 #199e70 #c98500 #d55181 #008300 #9085e9 #e66767` |
| `font`                                  | `--dwt-font`                                                     | `system-ui, -apple-system, 'Segoe UI', sans-serif`                | same                                                              |
| `radius`, `gap`, `padding`, `minColumn` | `--dwt-radius`, `--dwt-gap`, `--dwt-padding`, `--dwt-min-column` | `8px`, `16px`, `16px`, `280px`                                    | same                                                              |

The defaults are declared on the dashboard element itself, so a variable set on
`:root` or on a wrapper `<div>` is shadowed and does nothing. Target
`.dwt-dashboard` and `.dwt-card`, or let `createTheme` write the selectors:

```ts
import { createTheme } from '@richardmcquiston01/dashboard-widgets-toolkit/core';

const result = createTheme({
  name: 'brand',
  base: { link: '#0a7d5a', radius: '12px' },
  dark: { surface: '#10161a', series: ['#4cc2a1', '#f2a65a'] },
});
if (!result.ok) {
  throw new Error(result.error); // names the mode, token and value
}
// Put result.value.css in a <style> element (or your SSR <head>), then add
// data-dwt-theme="brand" to any ancestor of the dashboard.
```

`base` applies in both modes, `light` and `dark` only in theirs and win over
`base`. A token you leave out keeps its built-in value, so a theme can change just
the accent. Colors accept `#hex`, `rgb()`, `hsl()`, `oklch()` and similar,
`var(--name)` and keywords; lengths need a unit. Anything that could end the
declaration (`;`, braces, `url(`, comments) is rejected with an error. Pass
`scope` to use your own ancestor selector instead of the `data-dwt-theme`
attribute.

#### `WidgetTheme`, or the `theme` prop

In React you do not need to write the `<style>` or the attribute yourself:

```tsx
import { Dashboard, WidgetTheme } from '@richardmcquiston01/dashboard-widgets-toolkit/react';

// One dashboard: the prop renders the style and sits inside the scope.
<Dashboard widgets={widgets} theme={result.value} />

// A whole subtree (several dashboards, your own cards): wrap it.
<WidgetTheme theme={result.value}>
  <App />
</WidgetTheme>
```

`WidgetTheme` renders the theme's `<style>` and a `<div data-dwt-theme="brand">`
around its children. With a custom `scope` (your own class or id) it renders only
the `<style>`: the matching ancestor is yours. There are no effects, so the
server renders the same markup, and `nonce` goes on the `<style>` for a strict
Content Security Policy. Several themes can share a page, each on its own subtree.
The detail dialog is inside the dashboard, so it is themed too.

#### Checking contrast and color vision

`createTheme` makes sure a value is valid; `checkTheme` tells you whether the result
is readable. It returns warnings (never an error, the theme is your choice) for each
mode the theme changes, resolving the tokens you left out to the built-in values:

```ts
import { checkTheme } from '@richardmcquiston01/dashboard-widgets-toolkit/core';

for (const warning of checkTheme(result.value)) {
  console.warn(warning.message);
  // checkTheme "brand" light: link (#e65100) on surface (#fff3e0) has contrast
  // 3.46:1; text contrast needs 4.5:1.
}
```

| Check                                                     | Minimum                                                                             |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `text`, `textSecondary`, `textMuted`, `link` on `surface` | 4.5:1 (WCAG AA)                                                                     |
| `focus`, `good`, `bad` on `surface`                       | 3:1                                                                                 |
| chart colors (`series`) on `surface`                      | 2:1                                                                                 |
| neighbouring series                                       | 0.10 apart in OKLab, and 0.05 with simulated protanopia, deuteranopia or tritanopia |

The 2:1 floor for chart marks is lower than WCAG's 3:1 for graphics because the
built-in light yellow is 2.1:1 and charts also have a legend, tooltips and a "View as
table" twin; below 2:1 a mark disappears. The distances are calibrated so the
built-in palettes pass. Each warning has `severity` (`warning`, or `info` when a
value such as `var(--x)`, `color-mix()` or a named color cannot be read, so its
checks were skipped), `mode`, `check`, `tokens`, `message`, and the measured `value`
against the `required` minimum. A translucent `surface` is composited over `page`.
Run it in a test or a build step so a rebrand cannot ship an unreadable chart.
The color functions (`parseColor`, `contrastRatio`, `colorDistance`,
`simulateVision`) are exported too.

#### Presets

`themePresets` are plain `ThemeOptions` objects to pass to `createTheme` (spread
them to change the `name` or `scope`):

```ts
import {
  createTheme,
  themePresets,
} from '@richardmcquiston01/dashboard-widgets-toolkit/core';

const theme = createTheme({ ...themePresets.highContrast, scope: '.app' });
```

- `highContrast`: black on white and white on black, strong borders, a bright focus
  ring, and chart colors that stay apart under color-vision deficiencies.
- `compact`: smaller radius, gap, padding and minimum column. No colors.
- `mono`: grayscale series for print, ordered so neighbours differ strongly (tell
  them apart by the legend and labels).

Each color preset is checked by `checkTheme` in the package's tests.

### Changing the text

Every piece of interface text (buttons, the "Hidden:" and "Minimized:" bars,
the detail view, loading and empty messages) comes from `labels`, so you can
translate or reword it. Pass only what you change; the rest keeps its default
(`DEFAULT_LABELS` lists them all). Labels that name a widget are functions:

```tsx
<Dashboard
  widgets={widgets}
  labels={{
    hide: (title) => `Ocultar ${title}`,
    hiddenWidgets: 'Ocultos:',
    retry: 'Reintentar',
  }}
/>
```

`WidgetSettingsProvider` takes the same `locale`, `linkTarget`, `classNames`
and `labels` once for everything inside it.

### Charts

`GRAPH` widgets render as inline SVG with `role="img"`, a
`<title>` and a `<desc>` summarizing the series (latest, high and low), a
legend when there are two or more series, a hover and keyboard (arrow keys)
tooltip, and a collapsible "View as table" with every value. Colors are CSS
custom properties (`--dwt-series-1` … `--dwt-series-8`) with built-in
defaults from a palette checked for color-vision deficiency in light and
dark modes; a graph may have at most eight series.

[Back to Top](#getting-started)

## Maker Toolkit compatibility

The kind names are upper case, as in Maker Toolkit's `WidgetViewType`, and
the definition mirrors its `widget` table:

| Maker Toolkit (`widget` table / API) | This package                      |
| ------------------------------------ | --------------------------------- |
| `widget_key` / `widgetKey`           | `key`                             |
| `title`, `description`               | `title`, `description`            |
| `view_type` / `viewType`             | `kind`                            |
| `sort_order` / `sortOrder`           | `sortOrder`                       |
| `roles` (empty = everyone)           | `roles` (absent/empty = everyone) |
| `active`                             | `active`                          |
| providers keyed by `widget_key`      | `WidgetProviders` keyed by `key`  |

- `TEXT` and `GAUGE` payloads are unchanged.
- `TABLE` columns and cells became objects (`{label, numeric?}`,
  `{text, href?}`), and `GRAPH` became multi-series with a chart type and
  value format. `upgradeLegacyWidgetData()` converts the older
  `{columns: string[], rows: string[][]}` and `{points}` shapes, and
  `fromLegacyDefinition()` maps a served definition.
- `KPI`, `BAR_LIST` and `ALERT_LIST` are new kinds. Add them to the
  `WidgetViewType` enum before seeding widgets that use them.
- The desktop app's `dashboard-layout.ts` (order, hidden, minimized) is
  `layout.ts` here, with the same JSON shape, so saved layouts carry over.
  It now appends new widgets by `sortOrder` and tolerates corrupt values per
  field.

```ts
import {
  fromLegacyDefinition,
  upgradeLegacyWidgetData,
  validateWidgetData,
} from '@richardmcquiston01/dashboard-widgets-toolkit';

const result = validateWidgetData(upgradeLegacyWidgetData(apiPayload));
```

[Back to Top](#getting-started)

---

[Back to README](./README.md)
