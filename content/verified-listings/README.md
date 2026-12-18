# Verified city listings

Source data for the nightly "Emergency locksmith in [city]" pages (backlog item 31 and the city items under it). `build.py` does not read this folder; it only builds pages from `content/pages/*.md`.

- `cities.json` holds the verified local locksmiths for each city, checked on **2026-12-18**.
- Every name, street address, phone, website, hours and service scope was read on the business's own live website. Source URLs are listed per business.
- `license.status` is one of:
  - `verified_official`: matched in an official government open-data dataset (Illinois Professional Licensing data, or NYC Open Data "Issued Licenses").
  - `self_reported_on_site`: the license number is printed on the business's own site, but the official lookup was not completed (Texas TOPS and California DCA are interactive apps that could not be queried automatically).
  - `not_listed_on_site`: no license number was found on the business's site.
- `excluded` lists candidates that were checked and left out, with the reason.
- Before publishing or refreshing a city page, re-open each business's site and re-check its license. Hours and license status change.
- Never add a business that is not in this file unless it has been verified the same way.
