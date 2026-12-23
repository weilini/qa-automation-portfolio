# QA Automation Portfolio

### 🌐 [Click here to view the Live Allure Test Report](https://weilini.github.io/qa-automation-portfolio/)

![Tests](https://github.com/weilini/qa-automation-portfolio/actions/workflows/tests.yml/badge.svg)
![E2E](https://github.com/weilini/qa-automation-portfolio/actions/workflows/e2e.yml/badge.svg)
[![Coverage](https://codecov.io/gh/weilini/qa-automation-portfolio/branch/main/graph/badge.svg)](https://codecov.io/gh/weilini/qa-automation-portfolio)

A test automation project in Python: unit, API and browser tests, with CI, live reports and coverage tracking.

---

## About This Project

This repository shows how I build and run automated tests: layered test suites, continuous integration, static analysis and clear documentation. Every push to `main` runs the unit and mocked API tests. Tests that depend on external websites run in a separate weekly workflow, so an outage elsewhere does not block a change here.

**Current focus:** QA and test automation

See the [changelog](CHANGELOG.md) for what was added in each version.

---

## Project Structure

The codebase is organized by purpose to separate application logic, UI testing, and documentation:

- **`src/`** — Core application and utility modules.
  - Includes Python fundamentals (`basics.py`, `data_structures.py`), advanced concepts (`oop_advanced.py`, `decorators.py`), a REST API client (`api_client.py`), and a CLI To-Do app (`todo/`).
- **`pages/`** — Page Object Model (POM) implementations for UI tests (Login, Checkboxes, Dropdown).
- **`tests/`** — 295 automated tests across three layers, plus 10 for the practice problems in `dsa_practice/`.
  - **Unit tests:** 171 tests. Coverage is measured in CI and shown in the badge above.
  - **API tests:** 67 tests, of which 57 run without network access and 10 call a live public API.
  - **E2E tests:** 57 browser tests, 52 with Playwright and 5 with Selenium.
  - Uses `pytest` with fixtures, parametrization, and mocking.
- **`docs/`** — Engineering and QA documentation.
  - Includes Playwright POM patterns, API testing guides, and ISTQB CTFL study notes.
- **`qa/`** — QA artifacts, including a Postman collection with 19 assertions for API validation.
- **`dsa_practice/`** — Ongoing Data Structures & Algorithms practice (LeetCode).

---

## Testing Architecture

```text
       [ UI Layer (Playwright) ]  --> E2E browser tests (Page Object Model)
                  |
                  v
       [ API Layer (requests)  ]  --> Integration tests (Mocking, Schemas, Auth)
                  |
                  v
       [ Unit Layer (pytest)   ]  --> Pure function & logic tests (Fixtures)
```

---

## Running the Tests

Requires Python 3.11 or later.

```bash
git clone https://github.com/weilini/qa-automation-portfolio.git
cd qa-automation-portfolio
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# Unit and mocked API tests, as in CI
pytest -n auto --ignore=tests/test_api.py --ignore=tests/load

# Browser tests (need network access; the Selenium tests also need Chrome and ChromeDriver)
playwright install chromium
RUN_E2E=1 pytest tests/e2e --no-cov
```
