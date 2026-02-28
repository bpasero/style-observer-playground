# style-observer-playground

A browser test playground for investigating `MutationObserver` behaviour on `<style>` elements and their associated `CSSStyleSheet` objects.
11
## Purpose

This project was created to explore and document how browsers handle `MutationObserver` when watching a `<style>` element for CSS rule changes — specifically comparing behaviour between Firefox and Chromium-based browsers.

The core question: does a `MutationObserver` with `{ childList: true }` fire when the text content of a `<style>` element changes via `innerText`?

## Files

| File | Description |
|------|-------------|
| `index.html` | Main test page with a step-by-step UI and event log |
| `mutation-observer-test.js` | Test logic: sets up observers and exposes test functions |
| `minimal-test.html` | Stripped-down self-contained version, useful for filing bug reports |
| `CHANGELOG.md` | Log of notable changes to the project |

## How to use

1. Open `index.html` (or `minimal-test.html`) directly in a browser — no build step required.
2. Click **Create Test Stylesheet** to dynamically create a `<style>` element and attach a `MutationObserver` to it.
3. Use the test buttons to mutate the stylesheet via `innerText` and watch whether the observer fires.
4. Check the **Event Log** on the page and the browser DevTools console for results.

## Test scenarios

- **Add CSS Rule** — appends a new rule by rewriting `innerText`
- **Remove CSS Rule** — removes the last dynamic rule via `innerText`
- **Modify Existing Rule** — changes a property value in an existing rule via `innerText`
- **Insert Rule** — prepends a rule via `innerText`
- **Delete Rule** — removes the first non-base rule via `innerText`
- **Modify Style Element Text** — replaces the entire `innerText` with new CSS

## Findings

Modifying a `<style>` element's `innerText` **does** trigger a `MutationObserver` with `{ childList: true }` because it replaces the text node child of the element. This works consistently across browsers.

Using the CSSOM APIs (`insertRule()`, `deleteRule()`) directly on the `CSSStyleSheet` object does **not** trigger the observer — those mutations happen at the CSSOM level, not in the DOM.
