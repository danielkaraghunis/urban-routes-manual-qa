> 📦 Projeto movido para o portfólio: https://github.com/danielkaraghunis/qa-portfolio-tripleten

# 🗺️ Urban Routes — Manual QA Testing & Bug Reporting Portfolio

## 📋 Project Overview
This repository documents the end-to-end **Manual Quality Assurance (QA)** testing cycle performed on the **Urban Routes** web mapping and ride-hailing application (TripleTen QA Engineering Bootcamp — Sprint 1).

The objective was to validate UI/UX behavior, map navigation controls, address search functionality, 3D rendering, and viewport modes against design specifications, identifying and documenting defects with clear reproduction steps and severity classifications.

---

## 🎯 Scope of Testing
- **Map Navigation & Rendering:** Panning/scrolling behavior, zoom controls (`+`/`-`), 2D/3D building and landmark rendering, Map/Terrain/Satellite view toggles.
- **Address Search & Pinning:** Input field selection, autocomplete suggestions, address clearing (`X` button), and dynamic map pin placement.
- **UI & Viewport Modes:** Fullscreen mode layout integrity, non-clickable map area/city labels, information popups, and application branding/info modals.

---

## 📊 Test Execution Summary
- **Test Cases Executed:** 24 core functional & UI scenarios (`CASO-1` to `CASO-24`)
- **Defects Identified & Reported:** 14 Bug Reports (`BR1` to `BR14`)
  - 🔴 **Critical:** 5 (`BR6`, `BR7`, `BR8`, `BR9`, `BR10`)
  - 🟠 **High:** 4 (`BR1`, `BR2`, `BR5`, `BR13`)
  - 🟡 **Medium:** 1 (`BR3`)
  - 🟢 **Low / Trivial:** 4 (`BR4`, `BR11`, `BR12`, `BR14`)

---

## 🐛 Highlighted Bug Reports (Critical & High Severity)

| Bug ID | Summary / Title | Expected Result | Actual Result | Severity |
| :--- | :--- | :--- | :--- | :--- |
| **BR6** | Address pin and map zoom do not trigger after filling the "From" field | Map zooms in and displays the address pin matching the project design | No address pin appears and the map does not zoom in | Critical |
| **BR7** | Address pin and map zoom do not trigger after filling the "To" field | Map zooms in and displays the address pin matching the project design | No address pin appears and the map does not zoom in | Critical |
| **BR8** | Clearing the "From" field via the "X" button fails to reset input and remove pin | Input field is cleared and the corresponding pin is removed from the map | Input retains default text (`East 2nd Street, 601`) and fails to reset properly | Critical |
| **BR9** | Clearing the "To" field via the "X" button fails to reset input and remove pin | Input field is cleared and the corresponding pin is removed from the map | Input retains default text (`1300 1st St`) and fails to reset properly | Critical |
| **BR10** | "From" and "To" address fields disappear when activating Fullscreen mode | Fullscreen mode activates while keeping all UI controls and address fields visible | Browser tabs hide, but the "From" and "To" address panels completely vanish | Critical |
| **BR1** | Scrolling the map up and down changes zoom level instead of panning | Map pans smoothly across the viewport according to design | Scrolling triggers zoom-in / zoom-out instead of panning | High |
| **BR5** | Autocomplete station list does not appear when typing "Subway" in "To" field | A dropdown list of subway stations is displayed | No station list or autocomplete suggestions are shown | High |
| **BR13** | Information popup lacks a close (`X`) button and displays a Google Maps link artifact | Info window closes cleanly upon clicking `X` with no visual artifacts | No `X` button is rendered and an unintended Google Maps link artifact appears | High |

---

## 📸 Visual Bug Evidence (Screenshots)

### BR10 — Address fields disappearing in Fullscreen mode
![BR10 Fullscreen Bug](bug-br10-fullscreen-missing-fields.png.png)

### BR8 — Address field failing to clear properly
![BR8 Clear Button Bug](bug-br8-clear-button-issue.png)

### BR13 — Information popup missing close (X) button
![BR13 Popup Bug](bug-br13-popup-missing-close.png)

---

## 🛠️ Tools & Skills Applied
- **Test Design & Execution:** Positive/negative functional testing, UI/UX verification, boundary & state checks.
- **Defect Management:** Structured Bug Reporting (Title, Preconditions, Steps to Reproduce, Expected vs. Actual Results, Priority/Severity triage).
- **Documentation & Version Control:** Google Sheets, Markdown, Git & GitHub.

---

## 📂 Repository Files
- `Github_Urban_Routes_Test_Cases_and_Bug_Reports.xlsx` — Complete test suite (`CASO-1`–`CASO-24`) and full bug report log (`BR1`–`BR14`).
