# ALL PASSENGERS BUCKLE UP — Open-Source Client-Side Tools

Free, zero-login, client-side Astro calculator components powering the interactive tools on **[ALL PASSENGERS BUCKLE UP Wiki](https://allpassengersbuckleup-wiki.best/builds/)**.

## Live Online Tools (No Install Required)

- **Quota Planner ($1,500 Day 1 Preset):** https://allpassengersbuckleup-wiki.best/builds/quota-planner/
- **Flight Pay & Net Profit Calculator:** https://allpassengersbuckleup-wiki.best/builds/flight-pay-calculator/
- **Cargo & Hazard Contract Picker:** https://allpassengersbuckleup-wiki.best/builds/cargo-picker/
- **Passport & X-Ray Boarding Checker:** https://allpassengersbuckleup-wiki.best/builds/passport-checker/

## Included Components

- [`src/components/QuotaPlannerCalc.astro`](src/components/QuotaPlannerCalc.astro) — Split any quota target across 1–5 remaining flights with an editable repair/fuel safety buffer. Presets cover the official Dec 12, 2026 Day 1 quota (`$1,500`) and pre-patch launch quota (`$3,500`).
- [`src/components/FlightPayCalc.astro`](src/components/FlightPayCalc.astro) — Estimate gross flight revenue, net profit, quota coverage %, and flights needed using live editable route numbers.
- [`src/components/CargoPickerCalc.astro`](src/components/CargoPickerCalc.astro) — Rank verified Demo cargo and hazardous freight contracts by effective payout, route multiplier, risk tier, and crew size (Solo / Duo / Squad).

## Privacy & Safety

- **100% client-side:** Every calculation runs locally inside your browser using vanilla JavaScript (`<script is:inline>`). No accounts, no external API calls, no analytics beacons, and no data uploads.
- **No game binaries or assets:** This repository contains only original calculator source code and documentation—no copyrighted game screenshots, secrets, or Steam files.
- **Unofficial fan project:** Not affiliated with, endorsed by, or sponsored by Bonkworks or Valve.

## License

[MIT](LICENSE)
