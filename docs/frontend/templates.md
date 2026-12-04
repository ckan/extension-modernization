---
icon: lucide/file-code
---

# Templates

CKAN frontend pages are rendered using the **Jinja2** templating
engine. Extensions override, extend, and modularize HTML structures using clean
template layouts and inheritance structures.

---

## Template Directory Layout

Place templates inside a `templates/` directory under your package root:

```
ckanext-myextension/
├── ckanext/
│   └── myextension/
│       ├── plugin.py
│       └── templates/
│           ├── page.html
│           ├── myextension/
│           │   └── index.html
│           └── snippets/              # Reusable template fragments
│               └── item_card.html
```

Ensure this directory is registered in your `plugin.py` using `IConfigurer`:
```python
def update_config(self, config: tk.CKANConfig):
    tk.add_template_directory(config, "templates")
```

---

## Template Inheritance

To override or modify an existing CKAN template (like `package/read.html`), you can define a template with the exact same path and name in your extension.

To inherit from the core version of that template (rather than completely overwriting it), use the `{% ckan_extends %}` tag. This functions similarly to Flask's `{% extends %}` but avoids infinite recursion.

```django title="templates/package/read.html"
{# 1. Inherit from the core read.html template #}
{% ckan_extends %}

{# 2. Override specific blocks #}
{% block secondary_content %}
    {# 3. Call super() to keep the core content of this block #}
    {{ super() }}

    {# 4. Add custom markup #}
    <div class="custom-sidebar-widget">
        <h3>My Custom Extension Widget</h3>
        <p>This content is added to the sidebar.</p>
    </div>
{% endblock %}
```

/// admonition | Top-level variables can't be overridden
    type: note

`{% ckan_extends %}` lets you override blocks, but not the `{% set %}`
statements placed at the top level of the parent template, outside of any
block. If you need to change such variable (for example, the arguments of a
helper call that the snippet stores in a variable), you have to copy the whole
template into your extension instead of extending it.

///

### Calling Blocks in Conditions

`self.<block>()` renders the block into a string. When it's used in a
condition, the block is rendered once for the condition and once again when
the template outputs it. Every helper and action call inside the block runs
twice.

CKAN's own `page.html` does this to decide whether the page has a sidebar, so
every sidebar is rendered twice on every page. Portal themes often copy the
trick, for example to choose between layouts with and without a sidebar. Render
the block once into a variable and use the variable for both:

=== "Legacy (Rendered twice)"

    ```django title="templates/page.html"
    <div class="row wrapper{% if self.secondary()|trim == '' %} no-nav{% endif %}">
      {% block secondary %}
        ...
      {% endblock %}
    </div>
    ```

=== "Modern (Rendered once)"

    ```django title="templates/page.html"
    {% set secondary_html = self.secondary() %}
    <div class="row wrapper{% if secondary_html|trim == '' %} no-nav{% endif %}">
      {{ secondary_html }}
    </div>
    ```

/// admonition | Overriding `main_content`
    type: tip

To apply the fix to core layout, override the `main_content` block of
`page.html` in your theme. Jinja2 doesn't allow defining the same block twice
in one template, so if your `page.html` already overrides nested blocks
(`toolbar`, `primary`, `secondary`), render them through `self`
(`#!django {{ self.toolbar() }}`, `#!django {{ self.primary() }}`) instead of
copying core markup.

///

In the profiler, a block rendered twice shows up as even call counts on every
function called inside it. See [Performance](../development/performance.md)
for details.

---

## Template Variables & Helpers

Templates have access to several global objects:

* `h`: The helpers registry. Call helper functions to format data or access config properties (e.g., `#!django {{ h.lang() }}`).
* `g`: Global template rendering context.
* `request`: current request object
* `current_user`: currently authenticated `User` object, or `AnonymousUser`.

```html
{# Example of formatting a date helper #}
<span class="date">{{ h.render_datetime(package.metadata_modified) }}</span>
```

---

## Snippets

Snippets are reusable HTML fragments that can be included in other templates. They should be placed under a `snippets/` folder. Use the `{% snippet %}` tag to render them, passing variables as keyword arguments.

### The Snippet file
```django title="templates/snippets/item_card.html"
<div class="item-card">
    <h4>{{ title }}</h4>
    <p>{{ description | default('No description provided') }}</p>
</div>
```

### Rendering the Snippet
```django title="templates/myextension/index.html"
{% extends "page.html" %}

{% block content %}
    <h1>Items</h1>
    {% for item in items %}
        {# Render the snippet passing local variables #}
        {% snippet 'snippets/item_card.html', title=item.name, description=item.description %}
    {% endfor %}
{% endblock %}
```

/// admonition | Helpers inside snippets
    type: tip

A snippet rendered in a loop repeats every helper call it contains. A helper
that calls an action or runs a query inside a dataset card runs for every
search result. Prefer passing the data the snippet needs from the view, and
check [Helper Performance](../development/template-helpers.md#helper-performance)
before calling expensive helpers from snippets.

///
