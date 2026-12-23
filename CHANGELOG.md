# Changelog

Notable changes to this project, newest first. Versions match the Git tags.

## Unreleased

- CI now fails when a test fails, and publishes the Allure report either way
- Browser tests and live API tests run in their own weekly workflow
- Coverage is measured in CI and reported through Codecov
- Project renamed to `qa-automation-portfolio`

## v0.6.0 (2026-10-14): QA toolkit

- Selenium tests, as a comparison with Playwright
- Load test with Locust
- Allure reports with features, stories and steps

## v0.5.0 (2026-10-12): API automation

- `APIClient` with sessions, authentication, timeouts and retries with backoff
- Mocked API tests with `responses`: Bearer, Basic and API key authentication, HTTP errors, timeouts and invalid responses
- Response validation with JSON Schema
- Browser tests made opt-in with `RUN_E2E=1`, because slow external sites were delaying CI

## v0.4.0 (2026-09-21): Browser automation

- Playwright tests for locators, forms and assertions
- Page Object Model in `pages/`, with fixtures that return ready-to-use pages

## v0.3.0 (2026-09-20): Testing and tooling

- pytest fixtures, parametrized tests and mocking
- GitHub Actions CI
- Pre-commit hooks with Black, Ruff and mypy

## v0.2.0 (2026-09-16): Python foundations

- Core Python modules with unit tests
- Command-line to-do app with JSON storage
