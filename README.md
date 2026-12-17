# El Rinconcito: demo website

Concept site for **El Rinconcito**, 303 FM 487, Jarrell, TX 76537, (737) 215-0300.
Live: https://corbancarroll-1.github.io/el-rinconcito-demo/

## The pitch
A perfect 5.0 from 65 reviews and no menu, prices or hours anywhere outside Maps. This site puts the whole priced menu, caldos by size and live hours online.

## What's real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 5.0★/65, hours (Mon & Wed–Fri 7–7, Tue 7–1, Sat–Sun 9–7) | Google Maps |
| Full menu and prices | The truck's posted menu (Google Maps photo) |
| Logo (est. 2024) | Google listing |
| Tamales by the dozen | **Guess** from a review; not on the menu |
| Food photos | **Still to add**: Chrome went offline before they were pulled |

Look: Lilita One + Work Sans, chalkboard with papel picado colors.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL Open Font License 1.1, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. Hours JSON is validated before use and rendered with `textContent` only. Forms have a honeypot and client-side checks; they send nothing yet.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled form fields with inline errors, count-ups announce only the final number, every animation off under `prefers-reduced-motion`. axe-core (WCAG 2 A/AA): 0 violations.
- Live "Open now / Closed" pill in Central Time from `data/hours.json`: the owner edits one file.

## Before going live
- Confirm everything marked with a dotted underline on the page (listed above).
- Wire the form to a real inbox or SMS service and validate on the server too; add that host to `connect-src` / `form-action`.
