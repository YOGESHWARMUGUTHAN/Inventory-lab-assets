# Task 1: Inventory lab assets

This is a practice lab audit using synthetic data.

I used Google Sheets and Excel. I checked each row with a formula, then counted the events for each asset to make the asset register.

## Result
24 events, 3 assets.

- LAB-01: 8 events (3 high)
- LAB-02: 10 events (4 high)
- LAB-03: 6 events (3 high)

## Assumptions
- There was no owner column, so I added made-up owner names.
- Severity can be low, medium or high.
- Event type can be access_denied, configuration_change or login.
- Decision can be allow, deny or review.

## Tests
I tested normal data, a missing value and a wrong value. Results are in the output folder and screenshots are in the evidence folder.

## Limitations
- The owners are not real.
- An asset with no events would not be listed.
