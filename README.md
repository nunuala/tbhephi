# tbhephi – Offline Certificate Generator

Simple client-side system that matches the requirements:

1. **Blank ID field** on load + name / date-of-birth shown only after a valid ID is found.
2. **Human verification (CAPTCHA)** auto-generated on every page load (and on every failed attempt / reload).
3. If the entered **Traveler ID** exists in `config.json` → generate a professional PDF certificate and display it in an iframe + offer download.
4. The generated PDF includes:
   - Full name & date of birth
   - Sex, nationality, Traveler ID
   - Full vaccination table
   - Authorization block
   - **QR code** containing traveler ID, name, DOB, vaccines and issue date (scannable for verification)

## Files

| File            | Purpose                                      |
|-----------------|----------------------------------------------|
| `index.html`    | Main UI (Generate + Verify tabs)             |
| `generate.html` | Same as index.html (alias)                   |
| `config.json`   | Registry of the single traveler (source of truth) |
| `template.pdf`  | Original visual template (reference)         |
| `rendersampe.pdf` | Sample rendered certificate                |

## How to use

1. Open `index.html` (or `generate.html`) in any modern browser.  
   (Works fully offline – the registry is also embedded in the HTML.)
2. Enter Traveler ID: **`FMRS337211`**
3. Type the 6-character CAPTCHA shown.
4. Click **GENERATE**.

A PDF preview appears with a download button.  
The Verify tab can be used to confirm the same ID.

## Extending

To support more travelers, add objects to the `traveler` / `vaccinations` structure in both `config.json` and the embedded `registry` object inside the HTML, then adjust the lookup logic to search an array instead of a single record.
