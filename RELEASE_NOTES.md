# Release notes — MASAR AI 2.1

## Included

- Refined homepage hero with an original inline SVG academic illustration and reduced-motion/focus styling.
- More reliable scholarship search using literal text matching.
- Safer eligibility evaluation: missing English-test requirements are unknown, and major matching avoids misleading substring matches.
- GPA and English-test input validation without cross-scale conversions.
- Versioned, size-limited workspace backup/restore with allow-listed fields and sanitized chat history.
- Catalog validation/audit CLI, catalog template, data governance guidance and security boundary documentation.
- Comparison CSV export and expanded automated tests.

## Verified locally

- Python syntax compilation: passed.
- Automated test suite: 35 passed.
- Catalog audit: 20 demo records; 0 verified HTTPS application links.

## Not verified

Streamlit could not be installed in the build environment because package-index DNS/network access was unavailable. Therefore no browser launch, UI interaction test, device test or cloud deployment test is claimed.
