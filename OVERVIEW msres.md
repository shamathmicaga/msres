# M.S.R. English School, Kadur: Website Overview

**Type:** Single-file static website (`index.html`: HTML, CSS and a little JavaScript; no build step)
**School:** M.S.R. English School, run by Vidyanidhi Educational Institution (R.), K M Road, Kadur, Chikamagaluru Dist. 577548
**Grades:** Pre-Nursery to Class X | **Founded:** 1992-93 | **Contact:** 99453 14287

## What the site contains
| Section | Content |
|---|---|
| Hero + facts strip | School name (English and Kannada), real group photo, key facts including 100% SSLC result 2025-26 |
| About | Vision, mission, history |
| Campus Life (Gallery) | 5 real school photos with captions, results banner |
| General Information | Co-educational background, 4 aims, school motto |
| Leadership | Messages from President, Hon. Principal, Secretary, Principal, Treasurer |
| School Almanac | Year-round events grouped into 3 terms |
| Academics | 8 departments, Abacus and Vedic Maths, upgraded Nursery/LKG/UKG |
| Facilities | Library, Science, Maths and Computer labs, playground, transport |
| Faculty | 19 teachers with qualifications, office staff |
| Board of Management | 8 members |
| Parents' Handbook | School hours, office hours, Principal's office, 16 rules of discipline, 5 activities |
| Admissions | 2027-28 banner, 5-step process, eligibility table, documents checklist, enquiry form |

## Design
Blue and white theme with Indian touches: Kannada section labels, a Saraswati invocation bar, temple-border bands and a mandala motif. Fonts: Rozha One (headings), Mukta (body), Noto Serif Kannada, Lora (quotes). Fully responsive.

## How it works
- Photos are embedded as base64 inside the file, so the site is a single portable file.
- The admission form has no server. It builds a message and opens WhatsApp (99453 14287).
- Students shown in the library, lab and bus pictures are illustrations in the school uniform, not photographs.

## Deploy
Put `index.html` in a folder and drag it onto https://app.netlify.com/drop (also works on GitHub Pages, Cloudflare Pages and Vercel).
