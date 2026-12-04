---
icon: lucide/terminal
---

# Unit Tests

Unit tests verify that individual components - like action functions, auth
functions, database models, and helper methods - behave correctly in isolation.

CKAN extensions use **Pytest** as their test runner.

---

## Directory Layout

All tests are placed in a `tests/` directory under your extension's package root:

```
ckanext-myextension/
├── pyproject.toml
└── ckanext/
    └── myextension/
        └── tests/
            ├── conftest.py          # Shared fixtures
            ├── test_helpers.py      # Template helper tests
            ├── test_models.py       # DB Model tests
            ├── logic/
            │   ├── test_action.py   # Action tests
            │   └── test_auth.py     # Auth tests
            └── views/
                └── test_views.py    # Flask routing tests
```

/// admonition | Test Docstrings & Use-Case Clarity
    type: tip

Tests should always include a concise docstring explaining what scenario or behavior is being tested in human-readable terms. This makes it straightforward to audit test coverage and easily identify missing use-cases.

```python
def test_item_update_read_only_field():
    """Verify that updating read-only fields returns a validation error."""
    # ...
```
///

---

## Running Unit Tests

Run your test suite using the `pytest` command line. Specify the path to your
testing configuration file (typically `test.ini`):

```bash
# Run all tests
pytest --ckan-ini=test.ini

# Run tests in a specific folder
pytest --ckan-ini=test.ini ckanext/myextension/tests/logic/

# Run a specific test file
pytest --ckan-ini=test.ini ckanext/myextension/tests/logic/test_action.py
```

/// admonition
    type: tip

You can specify path to config file inside `pyproject.toml`, under
`tool.pytest.ini_options` section. If you omit `--ckan-ini` when running tests,
this default value will be used instead.

```toml title="pyproject.toml"
[tool.pytest.ini_options]
addopts = "--ckan-ini=test.ini"
```

///


---

## Test Filtering & Marks

Use Pytest marks to categorize tests and selectively run tests with specific
group.

```python
import pytest

@pytest.mark.unit
def test_some_pure_logic():
    assert 1 + 1 == 2
```

Configure filters to run or exclude specific marks:

```bash
# Run only unit-marked tests
pytest -m unit --ckan-ini=test.ini

# Exclude integration-marked tests
pytest -m "not integration" --ckan-ini=test.ini
```

---

## Code Coverage

Measure coverage statistics to identify untested code paths:

```bash
pytest --ckan-ini=test.ini --cov=ckanext.myextension --cov-report=term-missing
```

/// admonition
    type: tip

Include configuration for `coverage` into pyproject to reduce number of CLI arguments.

```toml title="pyproject.toml"
[tool.coverage.run]
branch = true
omit = ["ckanext/myextension/tests/*", "ckanext/myextension/migration/*"]
source = ["ckanext/myextension"]
```
///

---

## Test Suite Performance

Use `--durations` to find the slowest phases of the test suite. Disable the
cache provider, so the results are not affected by the previous run:

```bash
pytest --ckan-ini=test.ini --durations=40 -p no:cacheprovider
```

In CKAN extensions, the slowest phases are usually `setup`, not test bodies:
loading plugins, building the Flask app and running migrations before every
test. Most of it can be removed with fixtures:

* [Reuse loaded plugins and the app](fixtures.md#reusing-loaded-plugins)
  between tests with the same config.
* [Run migrations once per
  session](fixtures.md#clean_db-none-and-reset_db-ckantypesfixtureresetdb).
* [Set call-time options with
  `monkeypatch`](fixtures.md#ckan_config-ckantypesfixtureckanconfig) instead
  of `ckan_config` marks.
* [Merge parametrized cases](fixtures.md#parametrization) that check the same
  data.
* [Create only related objects that the test
  needs](test-factories.md#the-factory-fixture-entity_factory).
* [Mock real URLs in test data](test-factories.md#using-factoryfaker).

/// admonition | Compare several runs
    type: tip

Once the suite takes about a minute or two, the difference between two runs
of the same code can be larger than the effect of a small change. Compare
the median of a few runs instead of a single run:

```bash
for i in 1 2 3; do pytest --ckan-ini=test.ini -p no:cacheprovider -q 2>&1 | tail -1; done
```

///

/// admonition | Parallel execution
    type: note

`pytest-xdist` rarely works for CKAN extensions out of the box. All tests
share one database and one Solr core, so parallel workers interfere with each
other unless each of them gets its own database and core.

///
