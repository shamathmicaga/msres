# Test Report

**Suite:** `tests/test_site.py` (Python `unittest`, BeautifulSoup, Node syntax check)
**Run:** `python3 tests/test_site.py`
**Result: 20 run, 20 passed, 0 failed** (raw output in `tests/last_run.txt`)

| # | Test | Result |
|---|---|---|
| 01 | File exists and is under 2 MB | Pass |
| 02 | Doctype, `lang="en"`, title contains school name | Pass |
| 03 | Viewport meta present | Pass |
| 04 | Every in-page `#anchor` link resolves to an element | Pass |
| 05 | All 12 required sections present | Pass |
| 06 | Phone number shown and `tel:` link works | Pass |
| 07 | Address (K M Road, Kadur, 577548, Chikamagaluru) present | Pass |
| 08 | Admission year is 2027-28 with no stale 2026-27 | Pass |
| 09 | 19 teachers in the faculty data | Pass |
| 10 | 8 Board of Management members | Pass |
| 11 | 16 rules of discipline | Pass |
| 12 | 5 school activities | Pass |
| 13 | School, office and Principal timings present | Pass |
| 14 | 5 admission steps, 6 eligibility rows, 8 documents | Pass |
| 15 | Enquiry form has all 10 student and parent fields | Pass |
| 16 | WhatsApp link targets 919945314287 | Pass |
| 17 | 6 facility cards, each with a picture | Pass |
| 18 | 5 embedded photos decode as valid JPEGs; all `data-img` keys defined; alt text present | Pass |
| 19 | Blue palette applied, old maroon removed, torana strip removed | Pass |
| 20 | Script syntax valid, no localStorage, no external scripts or images | Pass |

**Notes:** During the first run, test 14 failed because the test selected the handbook's School Hours table instead of the eligibility table. This was a test selector bug, not a website defect; the selector was corrected and all 20 tests then passed.

**Not covered:** these are static and script checks. Visual layout, real-device rendering and the live WhatsApp hand-off should still be checked manually in a browser after deployment.
