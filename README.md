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
- **Interactive Map (Leaflet)** — Centered on Gerna Farm (`53.8869790, -2.3193420`), plotting Gerna Hill reef knoll (`SD 7892 4349`), Downham Hall, St Leonard's Church, Clay House Farm (1839), Old Well Hall, Downham Mill, and Worsaw Hill — with direct links to side-by-side **National Library of Scotland (NLS)** historic Ordnance Survey maps (`Lancashire Sheet XLVII`).
- **Stories, Architecture & Etymology** — Narrative arc of the farmstead, *grēne + hōh/haugr* etymology, the tall 1844 barn, Downham's tithe-free status, and village lore.
- **Sources & Evidence** — Full bibliography with clickable links, Lancashire Archives catalogue references (`DDHCL`, `DDX 28/341`), and pre-filled **FamilySearch** deep links for Downham, Lancashire censuses (1841–1921).
- **Installable Offline PWA** — Material Design 3 light/dark theme with `manifest.webmanifest` and offline `sw.js`.

## Current Highlight Findings
- **Earliest medieval forms:** *Greenhow* (c. 1300, *Whalley Coucher*; 1305, *De Lacy Compoti*), *Grenawe* (1306), and *Gernhaw* (1844 baptism register), deriving from Old English *grēne* ('green') + *hōh* ('mound/spur') or cognate Old Norse *haugr*.
- **Estate history:** Held by the Assheton family since **1558**; reincorporated into the Honour of Clitheroe in **1945** (Ralph Assheton, later 1st Baron Clitheroe).
- **Tithe status:** Samuel Lewis's *Topographical Dictionary of England* (1848) notes Downham chapelry was **"nearly all tithe-free"**.
- **Barn date:** The Historic Farm Buildings Group Lancashire Conference (20 Sep 2014) recorded **"the incredibly tall Gerna Farm barn of 1844"**.
- **Verified occupancy chain (1844–present):**
  - **1844–1849:** **James & Mary Hartley** (Gamekeeper) — St Leonard’s Downham baptisms (*Gernhaw / Gerna*, LDS Film `1278942`).
  - **1861–1895:** **James & Mary Worswick** (Farmer; also qualified at **Cuerdale Hall** in 1894–95, another Assheton estate) — FreeCEN 1861 & 1891 + Lancashire Voting Registers 1885–87, 1889–91, 1894–95.
  - **1905–1910+:** **Arthur William Hartley** (grandson of James Hartley, b. c. 1867 Rochdale) — Lancashire Voting Registers 1905 & 1910 + 1891 FreeCEN household at Lane Head.
  - **c. 1946–1967:** **Richard & Margaret Clement (née Lawson)** — *Clitheroe Advertiser & Times*, 26 May 1967, p. 7 (moved from Thornley & Oakenclough; ~20 years at Gerna).
  - **1960–c. 1982:** **Max & Elsie Clement** — *Downham Village Newsletter*, Aug 2011 (ran Gerna 25 years).
  - **Confirmed by 2011:** **Colin & Jennie Aspinall** — *Downham Village Newsletter*, Aug 2011.

## Running Locally
This is a zero-build static site. Serve the folder with any static HTTP server:
```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000`.
