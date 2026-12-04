---
icon: lucide/help-circle
---

# Template Helpers

Template helpers are Python functions that are exposed to CKAN's Jinja2
templating system. They allow templates to call custom logic to format data,
fetch config properties, or retrieve dynamic dataset information using the `h`
global object (e.g., `h.myextension_some_helper()`).

---

## Naming and Namespacing

In older CKAN extensions, helpers were often defined with generic names (e.g.,
`get_featured_datasets` or `get_all_groups`). This creates conflicts if CKAN
core or other extensions register helpers with the same name.

/// admonition | Prefix Your Helpers
    type: important

Always prefix your helper functions with your extension's name (e.g.,
`myextension_recently_updated_info` instead of `recently_updated_info`). This
guarantees namespace safety.

///

---

## Best Practices for Modern Helpers

### Centralize Configuration Access

Instead of reading raw configurations inside helpers using
`tk.config.get(...)`, wrap config parameters in a dedicated `config.py` module
inside your extension and call the config helper function.

=== "Legacy (Direct config access)"

    ```python
    def matomo_url():
        # Directly querying config dictionary - harder to test and maintain
        return toolkit.config.get(
            'ckanext.myextensions.matomo.tracker_url',
            'https://analytics.example.com',
        )
    ```

=== "Modern (Config wrapper)"

    ```python
    from . import config  # Import your extension's centralized config module

    def myextension_matomo_url() -> str:
        # Calls wrapper function from config.py which handles fallbacks and types
        return config.matomo_tracker_url()
    ```

---

### Use Action APIs Instead of Direct DB Queries
Older extensions often query database tables (e.g., `model.Session.query(model.PackageExtra)`) directly inside helpers as a fallback when search indexes (Solr) are slow. This bypasses search caches and couples your extension to the internal database schema, which can change between CKAN versions.

!!! tip "Query via search API"
    Always use action API calls (such as `package_search` or `package_show`) to query datasets instead of writing database-level SQLAlchemy queries.

=== "Legacy (Direct DB fallback)"

    ```python
    import ckan.model as model

    def get_featured_datasets():
        # DB fallback is slow and Couples model to DB schema
        extras_query = model.Session.query(model.PackageExtra).filter(
            model.PackageExtra.key == 'is_featured', # (1)!
            model.PackageExtra.value == 'True'
        ).all()
        # ... logic to fetch packages ...
    ```

    1. This code may work in CKAN v2.11, but it breaks in v2.12, because `PackageExtra` model was removed.

=== "Modern (Action query)"

    ```python
    import ckan.plugins.toolkit as tk

    def yukon_get_featured_datasets() -> list[dict[str, Any]]:
        # Resolves via Solr search index - fast, cached, and API-compliant
        return tk.get_action("package_search")(
            {},
            {
                "fq": "is_featured:true AND type:data",
                "sort": "metadata_created desc",
            },
        )["results"]
    ```

/// admonition | Small facts inside loops
    type: note

This rule applies to searching datasets. When a helper runs once per item on
a list page and only needs a small fact (parent organizations, a follower
count, a single row of extension's own table), reading the model directly is
often the better choice. See [Avoid Actions in
Loops](#avoid-actions-in-loops).

///

---

### Write Typed and Annotated Helpers

Always supply PEP 484 type annotations for parameters and return types. Even
though helpers are usually called from templates, where type-checker has no
power, typing information can be used to detect internal anomalies inside
helper implementation.

```python
def my_count_uploaded_resources(pkg: dict[str, Any]) -> int:
    """Counts the number of uploaded resources in a package."""
    count = 0
    for res in pkg.get("resources", []):
        if res.get("url_type") == "upload":
            count += 1
    return count
```

---

## Helper Performance

Helpers are called from templates, and templates call them inside loops: for
every dataset card on a search page or every row of an organization list. A
helper that costs 20ms is invisible on a dataset page and takes 400ms on a
search page with 20 results. Check how a helper is used before deciding it's
cheap. The [Performance](performance.md) guide explains how to find such
helpers with a profiler.

### Avoid Actions in Loops

Every action call validates input, loads the current user for the
authorization check and dictizes the result. Some actions also run Solr
queries by default (see [Disable Expensive
Defaults](adding-actions.md#disable-expensive-defaults)). When a helper in a
loop needs only a few fields, read them from the model, or load the data once
in the view and pass it to the template.

=== "Legacy (Action per card)"

    ```python
    def myextension_org_parents(org_id: str) -> list[dict[str, Any]]:
        org = tk.get_action("organization_show")({}, {  # (1)!
            "id": org_id,
            "include_dataset_count": False,
        })
        if not org["groups"]:
            return []

        parent = tk.get_action("organization_show")(  # (2)!
            {}, {"id": org["groups"][0]["name"]}
        )
        return myextension_org_parents(parent["id"]) + [parent]
    ```

    1. `include_groups` is enabled by default, so every call runs a facet query
       over the whole search index, even for organizations without parents.
    2. Every level of the hierarchy repeats the full action call with all
       default flags.

=== "Modern (Model query)"

    ```python
    from ckan import model

    def myextension_org_parents(org_id: str) -> list[dict[str, Any]]:
        org = model.Group.get(org_id)
        if not org:
            return []

        return [  # (1)!
            {"id": p.id, "name": p.name, "title": p.title, "type": p.type}
            for p in org.get_parent_group_hierarchy(type=org.type)
        ]
    ```

    1. One recursive SQL query for the whole chain, whatever the depth of the
       hierarchy. Top-level parent comes first, the direct parent is the last.

/// admonition | Authorization
    type: warning

Model queries skip authorization checks. It's acceptable when the helper
exposes only data that is already visible on the page (title of the parent
organization, number of followers). Keep the action call when the helper
returns data that may be restricted for the current user.

///

Other common facts have direct model alternatives as well. For example,
"am I following" and "how many followers" are single-row lookups:

```python
from ckan import model

def myextension_dataset_followers(dataset_id: str) -> int:
    return model.UserFollowingDataset.follower_count(dataset_id)

def myextension_am_following_dataset(dataset_id: str) -> bool:
    if not tk.current_user.is_authenticated:
        return False

    return model.UserFollowingDataset.is_following(
        tk.current_user.id, dataset_id
    )
```

### Cache Per Request

Cards on the same page often share data: datasets of the same organization
show the same parent organization. Cache such lookups in `flask.g` for the
duration of the request:

```python title="helpers.py"
from flask import has_app_context

import ckan.plugins.toolkit as tk


def myextension_org_parents(org_id: str) -> list[dict[str, Any]]:
    cache: dict[str, list[dict[str, Any]]] | None = None
    if has_app_context():  # (1)!
        cache = tk.g.setdefault("_myextension_org_parents", {})
        if org_id in cache:
            return cache[org_id]

    result = _load_org_parents(org_id)

    if cache is not None:
        cache[org_id] = result
    return result
```

1. Helpers can be called outside of a request (from CLI commands or background
   jobs), where `flask.g` is not available.

The per-request cache is thrown away together with the response, so it's never
stale and needs no invalidation. Compare it with other cache types before
choosing one:

| Cache type                                         | Lifetime         | Trade-offs                                                                                        |
|:---------------------------------------------------|:-----------------|:--------------------------------------------------------------------------------------------------|
| Per request (`flask.g`)                            | Current request  | Never stale. Helps only when the same value is used several times on a page.                      |
| Process-wide (`functools.lru_cache`, `cachetools`) | Worker process   | Stale after changes, separately in every worker.                                                  |
| Shared (Redis)                                     | Until expiration | Shared by all workers. Still a network round trip on every call, and stale until the key expires. |

/// admonition | Count round trips
    type: tip

Locally, a trivial SQL query costs about 1-2ms, almost all of it round
trip. Ten fast queries per card are worse than one complex query per page. A
Redis cache doesn't help here: a cache miss is still a round trip per card.

///

### Cache Site-Wide Data

Statistics that are the same for every visitor (counts, totals,
distributions) don't need to be recomputed on every page load. Cache them in
Redis with a short expiration time.

/// admonition | Cache data, not output
    type: warning

Cache only the numbers. Translated labels, URLs and other request-dependent
values must be built on every request, otherwise every visitor sees the
language of whoever filled the cache.

///

```python title="helpers.py"
import json

import ckan.plugins.toolkit as tk
from ckan.lib.redis import connect_to_redis

CACHE_TTL = 300


def _dataset_counts() -> dict[str, int]:
    key = "{}:myextension:dataset_counts".format(  # (1)!
        tk.config["ckan.site_id"]
    )
    redis = connect_to_redis()
    if cached := redis.get(key):
        return json.loads(cached)

    result = tk.get_action("package_search")({}, {  # (2)!
        "rows": 0,
        "facet.field": '["type"]',
        "facet.limit": -1,
    })
    counts = result["facets"]["type"]
    redis.setex(key, CACHE_TTL, json.dumps(counts))
    return counts


def myextension_dataset_stats() -> list[dict[str, Any]]:
    counts = _dataset_counts()
    return [  # (3)!
        {
            "label": tk._("Datasets"),
            "count": counts.get("dataset", 0),
            "url": tk.url_for("dataset.search"),
        },
    ]
```

1. Start the key with `ckan.site_id`, so portals sharing one Redis server
   don't read each other's values.
2. Without `include_private`, `package_search` counts only public datasets,
   so the result is the same for every visitor and safe to share.
3. Labels and URLs are built per request from cached numbers.

The trade-off is a delay: a new dataset appears in the statistics only after
the cached value expires. Redis is not cleared between tests by default, so
tests of cached helpers need the
[`clean_redis`](../testing/fixtures.md#clean_redis-none-and-reset_redis-ckantypesfixtureresetredis)
fixture.

### Batch Queries for Lists

A helper that runs a Solr or SQL query for every item of a list page grows with
the number of items. Facets return counts for all items in a single query:

=== "Legacy (Query per organization)"

    ```python
    def myextension_org_counts(orgs: list[str]) -> dict[str, int]:
        return {
            org: tk.get_action("package_search")({}, {
                "fq": f"owner_org:{org}",
                "rows": 0,
            })["count"]
            for org in orgs
        }
    ```

=== "Modern (Single faceted query)"

    ```python
    def myextension_org_counts(orgs: list[str]) -> dict[str, int]:
        result = tk.get_action("package_search")({}, {
            "rows": 0,
            "facet.field": '["owner_org"]',
            "facet.limit": -1,
        })
        counts = result["facets"]["owner_org"]
        return {org: counts.get(org, 0) for org in orgs}
    ```

`package_search` doesn't support pivot facets, so combinations of two fields
(for example, a vocabulary value per organization) can't come from one
query. Run one faceted query per value of the second field instead: the number
of queries then depends on the number of values, not on the number of items.

/// admonition | Don't load a collection for a single item
    type: tip

The opposite problem is a helper written for a list page and reused for a
single item: `#!django {{ h.myextension_org_tree([organization]) | first }}`.
If the helper builds the tree of every organization in the portal and keeps
only one, it costs as much on the dataset page as on the organization list.
Check how the helper is called, and load only what's needed when it receives a
few items.

///

---

## Chained Helpers

Chained helpers allow extensions to modify or extend the behavior of existing
template helper functions (either CKAN core helpers or helpers registered by
other plugins) instead of completely overriding them.

To modify existing helper, use the `@tk.chained_helper` decorator. The first
argument of a chained helper function is always the `next_helper` callable.

/// admonition
    type: example

```python title="helpers.py"
from typing import Any
import ckan.plugins.toolkit as tk

@tk.chained_helper
def render_datetime(next_helper: Any, datetime_value: Any, *args: Any, **kwargs: Any) -> str:
    """Prepend an icon or add custom timezone formatting to render_datetime helper."""
    # 1. Custom pre-processing on arguments if required
    if datetime_value == "now":
        datetime_value = get_current_utc_time()

    # 2. Invoke the next helper in the chain
    formatted_date = next_helper(datetime_value, *args, **kwargs)

    # 3. Custom post-processing on output
    return f"🕒 {formatted_date}"
```

///


---

## Auto-Registering Helpers

CKAN extensions register all helper functions automatically by applying the
`@tk.blanket.helpers` decorator to the plugin class in `plugin.py`.

```python title="plugin.py"
import ckan.plugins as p
import ckan.plugins.toolkit as tk

@tk.blanket.helpers  # (1)
class MyPlugin(p.SingletonPlugin):
    pass
```

1. Discovery scans your `helpers.py` file and exposes every defined function to
   the Jinja2 template context under the `h` namespace (e.g.,
   `h.my_count_uploaded_resources(package)`).
