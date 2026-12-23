# QA Automation Portfolio

### 🌐 [Click here to view the Live Allure Test Report](https://weilini.github.io/qa-automation-portfolio/)

![Tests](https://github.com/weilini/qa-automation-portfolio/actions/workflows/tests.yml/badge.svg)
[![Coverage](https://codecov.io/gh/weilini/qa-automation-portfolio/branch/main/graph/badge.svg)](https://codecov.io/gh/weilini/qa-automation-portfolio)

A hands-on software engineering portfolio project demonstrating production-ready QA and backend development practices.

---

## About This Project

This repository is a software engineering portfolio project built to production standards: layered automated tests, continuous integration, static analysis, and clear documentation. Every module has tests, every change goes through CI, and every design decision is documented.

**Current focus:** Software Engineering / Platform Engineering
**Long-term goal:** Continuously building my knowledge and skills, and growing this GitHub portfolio with real, working projects.

---

## Project Structure

The codebase is organized by purpose to separate application logic, UI testing, and documentation:

- **`src/`** — Core application and utility modules.
  - Includes Python fundamentals (`basics.py`, `data_structures.py`), advanced concepts (`oop_advanced.py`, `decorators.py`), a REST API client (`api_client.py`), and a CLI To-Do app (`todo/`).
- **`pages/`** — Page Object Model (POM) implementations for UI tests (Login, Checkboxes, Dropdown).
- **`tests/`** — 296 automated tests across three layers.
  - **API Tests:** 55 tests using `responses` for mocking.
  - **E2E Tests:** 52 Playwright UI tests.
  - **Unit Tests:** coverage is measured in CI and shown in the badge above.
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
