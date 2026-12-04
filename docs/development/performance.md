---
icon: lucide/gauge
---

# Performance

Slow pages in CKAN portals rarely come from a single slow function. More
often, a cheap-looking helper or action runs once per item on a list page, or
an action computes data that the page never uses. Such problems are invisible
in code review and easy to spot in a profiler.

This guide describes how to profile a CKAN page and lists the patterns that
are most likely to slow it down.

---

## Profiling Setup

Profile pages on a local environment. You need an instance that you can freely
fill with test data and restart at any moment.

1. Enable debug mode by setting `debug = true` in `ckan.ini`. This turns on the
   Flask debug toolbar.
2. Open the portal, expand the toolbar and tick the **Profiler** panel.
3. Reload the page. The Profiler panel shows how long the view took, and
   clicking it opens the full table of function calls.

/// admonition | `Another profiling tool is already active`
    type: warning

The profiler is built on `cProfile`, which allows only one active profiler
per process. If the dev server runs in threaded mode (`ckan run -t` or
`ckan.devserver.threaded = true`), concurrent requests clash and the page
fails with `ValueError: Another profiling tool is already active`. Run the
server without threads while profiling.

///

### Warm Up the Template Cache

Jinja2 compiles each template the first time it's used and caches the
result. The first load after a restart includes compilation time, which shows
up in the table as `jinja2/environment.py:compile` and `jinja2/parser.py`
rows. Reload the page a few times before measuring, and take the slowest of the
warm loads.

---

## Reading the Profiler Output

| Column               | Meaning                                                                                  |
|:---------------------|:-----------------------------------------------------------------------------------------|
| Calls                | How many times the function was called. `35/5` means 35 calls, 5 of them non-recursive. |
| Total time (ms)      | Time spent in the function itself, excluding the functions it called.                    |
| Per call (ms)        | Total time divided by calls.                                                             |
| Cumulative time (ms) | Time spent in the function _including_ everything it called.                             |
| Per call (ms)        | Cumulative time divided by calls.                                                        |
| Function             | File, line and function name.                                                            |

Sort by the second **Per call (ms)** column (cumulative per call) to get an
overview.

### Find the Deepest Slow Row

Cumulative time includes everything called below a function, so every function
on the call stack between the view and the slow code reports roughly the same
number. When `flask/templating.py:render_template` shows 35ms, it doesn't mean
Flask is slow. It means that templates rendered by Flask took 35ms. Look for
the **deepest** row that still has a large cumulative time: that's where the
time is actually spent.

### Filter Out the Noise

Rows from `jinja2`, `flask`, `werkzeug` or `requests` appear near the top
because they _contain_ extension code, not because they are slow. Skip them at
first and search the table for `.py` or `ckanext` instead.

When looking for the slow part, check the code in this order:

1. The portal extension. It is written and tested by a single team.
2. Third-party extensions. They are used across several portals.
3. CKAN core. It runs on thousands of portals and is reviewed by the community.

/// admonition | Likelihood, not a rule
    type: note

Often the extension is only the entry point: it calls a CKAN action or a
helper from another extension in a way that does more work than needed. The
expensive rows are inside CKAN, but the fix belongs to the extension.

///

`werkzeug/_reloader.py` rows come from the file watcher of the dev
server. They don't exist in production and can be ignored.

### Watch the Call Counts

A function that takes 20ms isn't a problem until it's called 20 times. On list
pages, look for rows whose call count equals the number of items on the page
(for example, 20 with `ckan.datasets_per_page = 20`). That's a sign of code
running once per item: a helper in a card template, or a query inside a loop.

Even call counts on everything inside a block are a sign that the block is
[rendered twice](../frontend/templates.md#calling-blocks-in-conditions).

---

## Which Pages to Profile

Start with pages that are both visited the most and do the most work:

| Page              | Why it tends to be slow                                                                                       |
|:------------------|:--------------------------------------------------------------------------------------------------------------|
| Home              | Several blocks (featured datasets, recent datasets, statistics, organizations), each of them a separate query. |
| Dataset search    | A Solr query with facets, plus a card per result. Anything slow in the card is repeated for every dataset.    |
| Dataset read      | The full dataset with all resources, plus organization, groups and related content shown by the theme.        |
| Resource read     | Same as dataset read, plus resource views and previews.                                                       |
| Organization list | Dataset counts and images for every organization. With a hierarchy, the tree itself is extra work.            |
| Organization read | A dataset search filtered by the organization, with the same per-card costs as dataset search.               |
| User read         | User details, followers and the list of user's organizations in the sidebar.                                  |

### Baseline: the About Page

The view of the About page only renders a template. Whatever it costs is the
price of the base layout, header, footer and assets that every page pays
for. Measure it first, and compare other pages against it.

---

## Realistic Test Data

An empty portal hides most problems, because per-item costs appear only when
there are items. A dataset search page that takes 100ms with no datasets can
take 700ms with 20 of them. At minimum, fill the first page of search results
using [test factories](../testing/test-factories.md#command-line-data-generation):

```bash
ckan generate fake-data -f ckanext.myextension.tests.conftest:DatasetFactory -n 20
```

The data must also match the _shape_ of production data, not only its
volume. If the factory creates every dataset in a new top-level organization,
while in production datasets belong to child organizations nested under
parents, any code that walks the organization hierarchy looks cheaper locally
than it really is.

/// admonition | Local numbers are optimistic
    type: note

Locally, PostgreSQL and Solr run on the same machine and a trivial query costs
about 1-2ms, almost all of it round trip. On a real server every query also
pays network latency, so the difference between a page with 5 queries and a
page with 50 queries only grows.

///

---

## Common Performance Problems

Most slow pages are caused by one of the following patterns. Each of them is
described in detail in the corresponding guide.

1. **Actions called inside loops.** An action is never a plain getter: it
   validates input, checks access and dictizes the result. See [Avoid Actions
   in Loops](template-helpers.md#avoid-actions-in-loops).
2. **Heavy defaults of core actions.** `organization_show` and `group_show`
   run Solr queries for data that is included by default. See [Disable
   Expensive Defaults](adding-actions.md#disable-expensive-defaults).
3. **Costs hidden behind innocent options.** `include_groups` sounds like a
   list of names, but it triggers a facet query over the whole search index.
   When a row is unexpectedly expensive, follow it down to the actual Solr or
   SQL call.
4. **Many small queries.** Ten fast queries per card are worse than one complex
   query per page. Count queries, not only slow ones, and [cache repeated
   lookups per request](template-helpers.md#cache-per-request).
5. **Site-wide data computed for every visitor.** See [Cache Site-Wide
   Data](template-helpers.md#cache-site-wide-data).
6. **A query per item on a list page.** See [Batch Queries for
   Lists](template-helpers.md#batch-queries-for-lists).
7. **A whole collection loaded to show one item.** Look for helpers that
   accept a list and are called with a single item, followed by `|first`.
8. **Blocks rendered twice.** See [Calling Blocks in
   Conditions](../frontend/templates.md#calling-blocks-in-conditions).
9. **Test data that's smaller or flatter than production.** See [Realistic
   Test Data](#realistic-test-data).

Reading the code behind slow rows often reveals correctness bugs as well,
especially in search results that are [silently
truncated](adding-actions.md#search-results-are-limited).

---

## Known Costs in CKAN Core

Some costs come from CKAN itself. They can't be fixed inside an extension,
but they explain rows you'll see in almost every profile:

* **Organization and group read views** call `organization_show`/`group_show`
  with default flags, so every read page runs the dataset count query and the
  full-index facet query of `include_groups`.
* **`organization_list(all_fields=True)`**, used by the organization index
  view, calls `organization_show` for every organization on the page.
* **User info box** (`user/snippets/info.html`) requests the user's
  organizations and groups with dataset and member counts only to show how
  many there are. For a sysadmin, it's every organization in the portal.
* **Dataset read view** calls `resource_view_list` for every resource of the
  dataset. Profile a dataset with realistic resources before drawing
  conclusions about this page.
* **Solr connections** are not reused. `make_connection()` creates a new
  `pysolr.Solr` client for every query, so every search opens a new TCP (and
  possibly TLS) connection.
* **Core `page.html`** renders the sidebar twice. See [Calling Blocks in
  Conditions](../frontend/templates.md#calling-blocks-in-conditions).
* **`tracking` plugin** adds view statistics to every `package_search`
  result in `after_dataset_search`: one query to `tracking_summary` per
  dataset and one more per resource. The cost grows with the size of the
  table, and on long-running portals it can dominate every page with a search.

/// admonition | Clean up tracking data
    type: tip

`tracking_summary` stores daily counts for every tracked URL, not only for
datasets: `/about`, search pages, organization pages, and so on. After years
of tracking, these rows make up most of the table, while search results only
need rows of datasets (`package_id` is set) and resources
(`tracking_type = 'resource'`). On a portal with 10 years of tracking data,
search pages took up to 30 seconds and became fast again after the rest was
removed:

```sql
DELETE FROM tracking_summary
WHERE package_id IS NULL AND tracking_type <> 'resource';
```

Make a backup first. `ckan tracking update` rebuilds summary rows from
`tracking_raw`, so recalculating past dates brings the deleted rows back
unless they are removed from `tracking_raw` as well.

///
