# Billing Code Tree and Uptake Map

Reconcile a master billing-code list with a reporting tree and actual usage.

[Try the live demo](https://athar-karim.github.io/billing-code-and-uptake-map/) · [Athar Karim’s portfolio](https://athar-karim.github.io/) · [Methodology](docs/methodology.md)

## Get Started

1. Download or clone this repository.
2. From its folder, run:

   ```sh
   python3 -m http.server 8000
   ```

3. Open http://localhost:8000/. Open a billing branch and compare modeled uptake with the billing evidence.

No build step is required. Keep the contents and relative paths together.

## What’s Included

- **index.html**: standalone browser demo; sample data is embedded or provided in an adjacent fixture.
- **docs/methodology.md**: decision, walkthrough, technical notes, and limitations.
- **LICENSE**: MIT terms for the materials included in this distribution.

No separate runtime files are needed.

## Scope

This is a browser demonstration on sample data, not a production application or a release of any private workbook or service. Treat a code or mapping change separately from a genuine change in product uptake.

Built by Athar Karim. See the [portfolio](https://athar-karim.github.io/) for the broader project.
