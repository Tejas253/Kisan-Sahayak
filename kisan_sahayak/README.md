# Kisan Sahayak — Haryana Farming Assistant

A responsive front-end prototype built with HTML, CSS and vanilla JavaScript.

## Files
- `index.html` — page structure
- `style.css` — responsive styling
- `script.js` — crop guide, symptom checker, market demo, crop shortlist, profit calculator and weather API
- `assets/kisan-sahayak-logo.png` — your supplied Kisan Sahayak logo

## Run it
1. Extract the ZIP to a folder on your computer.
2. In VS Code, choose **File → Open Folder** and select the extracted `kisan_sahayak` folder.
3. Open `index.html`. You can right-click it and choose **Open with Live Server** if you have the Live Server extension, or open the file directly in your browser.
4. Keep the `assets` folder beside `index.html`; it contains the logo used in the header and footer.
5. Internet is required for Google Fonts, remote crop photographs and the Open-Meteo weather request. The rest of the interface runs in the browser.

No build tools or paid libraries are required.

## Important data limitations
- The mandi comparison currently uses **illustrative demonstration values only**. They are not live prices and must not be used for trading decisions.
- Replace the demo array in `script.js` with a verified official AGMARKNET / e-NAM data feed before presenting it as live.
- Weather uses the free Open-Meteo forecast API. Check the India Meteorological Department for official warnings.
- Crop guidance and symptom matching are educational starting points, not a diagnosis or prescription. Confirm decisions with CCS HAU, the local KVK or an agricultural officer.
- The crop recommendation logic is a simple demonstration and does not replace a soil test or expert advice.

## Suggested next development stages
1. Connect an approved, documented mandi data API and show source + update timestamp.
2. Add district-specific HAU / KVK crop packages and verified pest-management guidance.
3. Add photo-based disease triage only with a validated model and expert-reviewed safety messages.
4. Conduct usability testing with farmers and improve accessibility.

## Sources to cite in your competition presentation
- CCS Haryana Agricultural University: https://hau.ac.in/
- AGMARKNET: https://agmarknet.gov.in/
- Haryana Meri Fasal Mera Byora: https://fasal.haryana.gov.in/
- e-NAM: https://www.enam.gov.in/
- ICAR: https://icar.gov.in/
- IMD: https://mausam.imd.gov.in/
- Open-Meteo: https://open-meteo.com/
