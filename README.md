# Gerna Farm — Biography of a House

An interactive, single-repo static Progressive Web App (PWA) documenting the verified history of **Gerna Farm, Pendle Road, Downham, near Clitheroe, Lancashire (BB7 4BU)** — set on the northern flank of Pendle Hill in the Ribble Valley within the historic Downham Hall / Assheton Estate.

## Research Principles
Every claim in this archive is strictly labeled by evidential confidence:
- **Confirmed** — Directly attested in a primary record, published documentary edition, or named archival source.
- **Likely** — Strongly supported inference from primary evidence (e.g., etymology or approximate move dates computed from stated intervals).
- **Lead** — Open research target awaiting primary verification (e.g., 1841–1921 census household schedules, estate leases, or probate entries).

No occupant, date, room layout, or census entry is invented or guessed.

## Features
- **Timeline of Occupants & Eras** — From medieval *Greenhow* / *Grenawe* (c. 1300–1306) and the 1558 Assheton acquisition, through the 1844 barn rebuilding and 1841–1921 census research slots, to the post-war Clement family (c. 1945–1982) and modern Aspinall family. Filterable by confidence level.
- **Interactive Map (Leaflet)** — Centered on Gerna Farm (`53.8908, -2.3335`), plotting Gerna Hill reef knoll (`SD 7892 4349`), Downham Hall, St Leonard's Church, Clay House Farm (1839), Old Well Hall, Downham Mill, and Worsaw Hill — with direct links to side-by-side **National Library of Scotland (NLS)** historic Ordnance Survey maps (`Lancashire Sheet XLVII`).
- **Stories, Architecture & Etymology** — Narrative arc of the farmstead, *grēne + hōh/haugr* etymology, the tall 1844 barn, Downham's tithe-free status, and village lore.
- **Sources & Evidence** — Full bibliography with clickable links, Lancashire Archives catalogue references (`DDHCL`, `DDX 28/341`), and pre-filled **FamilySearch** deep links for Downham, Lancashire censuses (1841–1921).
- **Installable Offline PWA** — Material Design 3 light/dark theme with `manifest.webmanifest` and offline `sw.js`.

## Current Highlight Findings
- **Earliest medieval forms:** *Greenhow* (c. 1300, *Whalley Coucher*; 1305, *De Lacy Compoti*) and *Grenawe* (1306), deriving from Old English *grēne* ('green') + *hōh* ('mound/spur') or cognate Old Norse *haugr*.
- **Estate history:** Held by the Assheton family since **1558**; reincorporated into the Honour of Clitheroe in **1945** (Ralph Assheton, later 1st Baron Clitheroe).
- **Tithe status:** Samuel Lewis's *Topographical Dictionary of England* (1848) notes Downham chapelry was **"nearly all tithe-free"**.
- **Barn date:** The Historic Farm Buildings Group Lancashire Conference (20 Sep 2014) recorded **"the incredibly tall Gerna Farm barn of 1844"**.
- **20th–21st century occupants:** **Max & Elsie Clement** (family moved after WWII; ran Gerna for 25 years until c. 1982) and **Colin & Jennie Aspinall** (confirmed residents by August 2011).

## Running Locally
This is a zero-build static site. Serve the folder with any static HTTP server:
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000`.
