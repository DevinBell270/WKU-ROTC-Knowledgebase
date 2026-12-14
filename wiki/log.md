# Wiki log

Append-only. `grep "^## \[" wiki/log.md | tail -5` for recent activity.

## [2026-09-08] schema | Initial LLM Wiki

Instantiated Karpathy three-layer wiki: `raw/` immutable captures, `wiki/` compiled pages, `AGENTS.md` schema. Cursor rule `.cursor/rules/llm-wiki.mdc` always applies.

## [2026-09-08] ingest | Catalog 2026–2027 + department site + PMS correction

Ingested undergraduate catalog department / BS 733 / minor 420 / MIL courses; department homepage, scholarships, courses, major, minor, contact, benefits, nurse corps, history, veteran, rotc_program; WKU News 2026-05-07 commencement; Herald 2025-11-11 Veterans Day; human correction that LTC David Schnaak is PMS/chair.

Created overview, index, source-conflicts, entities, programs, concepts, mil-catalog, history, and source summaries.

Standing override: catalog listing of LTC Anthony Struzik is stale.

## [2026-09-17] ingest | Housing LLC pages (ROTC + campus-wide)

Captured WKU Housing & Residence Life LLC overview, FAQ, apply excerpt, ROTC LLC page, Zacharias Hall, halls index, and Fall 2025 assignment locations. Compiled [[living-learning-communities]], expanded [[living-learning-community]], added [[zacharias-hall]], [[housing-llc]], and filed query [[rotc-llc]].

Current ROTC LLC building on Housing: Zacharias Hall (subject to change). Fall 2025 page had ROTC in Meredith. Housing “gen ed” heading on MIL 101/102 is unverified vs catalog Colonnade. February 2026 LLC dates on the capture are elapsed.

## [2026-09-17] ingest | Social Scout FB keepers (9/11 stair climb + IMT lab)

Filed Facebook captures `raw/social/2026-09-12-911-stair-climb.md` and `raw/social/2026-09-11-imt-lab.md`. Compiled [[wku-rotc-facebook-social-2026-09]]. Linked Ranger Team 9/11 stadium stair climb and IMT lab on [[hilltopper-battalion]]. No named cadets in these posts. Captions verbatim; Instagram in that window was behind a login wall.

## [2026-09-21] ingest | Social Scout pack (Yates Memorial Run + training)

Filed seven keepers under `raw/social/` (Yates IG carousel, IG wrap, Chaney's IG, FB wrap page-URL-only, CDT Harlow learning the ropes, Almost FTX, Getting the basics down). Compiled [[wku-rotc-social-2026-09-21]] and [[eric-d-yates]] (caption facts only: 1LT Eric D. Yates; KIA September 17, 2010; 16th annual memorial run September 19, 2026). Updated [[hilltopper-battalion]] and [[index]]. Harlow is name-only (`CDT Harlow`); class/major/hometown not in source. Wilkinson and full Harlow cadet-card bios were not ingested.

## [2026-09-24] ingest | WKU News Military Friendly® Top Ten (Mar 2026)

Captured `raw/news/2026-03-27-military-friendly-top-ten.md` (WKU News 2026-03-27, article 12981). Topic is Military Student Services / military-connected students; no ROTC, Military Science, or cadet mention. Compiled [[wku-news-military-friendly-2026]], [[kent-johnson]] (Director of Military Student Services), and a MSS section on [[veterans-and-prior-service]] (Top Ten rankings, named programs, $250/credit-hour wording, Military Connected Students of WKU, wku.edu/veterans). Pointers on [[scholarships]] and [[contact-and-location]] so the $250 rate is not treated as ROTC money. Distinct from ROTC scholarships/stipends. No new [[source-conflicts]] row (Herald Military Times “Best for Vets” is a different ranking).

Judgment call left for the human: **Military Connected Students of WKU** is named on multiple pages but has no standalone page; the article only names it and the advocacy one-liner.

## [2026-09-24] meeting | ROTC staff: highlight Military Friendly® on ROTC site

ROTC program staff, in a meeting on 2026-09-24, asked that the WKU News Military Friendly® rankings be highlighted on the ROTC website as a point of pride: proof that WKU supports military students and families, and that the campus atmosphere for military-connected students compares well with other universities.

Recorded as usage guidance on [[veterans-and-prior-service]] (Recruiting / web copy use) and pointed from [[overview]] and [[brandon-smith]]. No `raw/corrections/` file: AGENTS.md reserves that layer for operational-fact overrides (PMS, office practice, local policy), not meeting requests about web copy. Copy may use only the article’s published ranking and $250-per-credit-hour wording, with the 2026–2027 designation year. Comparative slogans (“best for military students,” “better than other universities”) are not in the source; the “compares well” line is staff intent, not a sourced claim.

## [2026-09-24] ingest | Staff correction: Basic Course is four MIL classes

Filed `raw/corrections/2026-09-24-basic-course-four-classes.md` (same 2026-09-24 meeting, relayed by Devin Bell). No-obligation window is the full two-year [[basic-course]]: MIL 101, MIL 102, MIL 201, MIL 202 (freshman and sophomore years). Recruiting copy that says students get only two classes before they have to commit is wrong. Catalog 2026–2027 already matches (four-semester basic course; no obligation by participating). Obligation still begins with the written [[advanced-course]] contract, or with a [[scholarships|scholarship]] that requires agreeing to commission (a scholarship student may contract earlier). Compiled [[human-correction-basic-course]], [[basic-course]], [[army-rotc]], [[overview]], [[scholarships]], [[brandon-smith]]. No [[source-conflicts]] row: no ingested page said “two classes.”

## [2026-09-28] ingest | Social Scout pack (Big Red, Almost FTX, nursing, Parents Weekend)

Filed five keepers under `raw/social/` from the 2026-09-21 → 2026-09-28 window (`@wkuarmyrotc` + `WKUROTC`): Big Red push-up board IG + FB (~Sep 27; captions not identical), Almost FTX / OPORD terrain IG (~Sep 24; distinct from the Sep 17 reel; live hashtag `#leadfromtherop`), nursing cadets IG (~Sep 24; caption-only, no names), Parents Weekend tailgate IG (~Sep 21 invite for Saturday September 26, 3pm till 6pm). Compiled [[wku-rotc-social-2026-09-28]]. Updated [[hilltopper-battalion]] and [[army-nurse-corps]] social-proof only. No cadet names in these captions. Scout “dual-track” and “south lawn” are pack framing / media description, not caption program or location text. Do not use for degree, contract, or NSTP rules.

## [2026-10-05] ingest | Social Scout pack (Color Guard football, Cadet Orr Almost FTX)

Filed three keepers under `raw/social/` from the 2026-09-28 → 2026-10-05 window: Color Guard at WKU football IG (~Sep 28; line breaks not confirmable), Almost FTX Cadet Orr IG (~Oct 1; quote spelling **wonder** as posted), FB album (~Oct 1–2) as cross-platform confirmation only. Facebook caption **not captured verbatim**; Scout report: same as IG #2, ending in 7th Brigade Army ROTC — do not reconstruct. Scout caveat: FB login wall blocked older in-window posts (possible Color Guard FB cross-post unchecked). Compiled [[wku-rotc-social-2026-10-05]]. Updated [[hilltopper-battalion]] (Color Guard; second Almost FTX with Orr quote, linked to 2026-09-24 Almost FTX). Name form **Cadet Orr** only; first name, class, major, hometown not in source; no entity page. Media descriptions are Scout’s, not captions.

## [2026-10-12] ingest | Social Scout pack (Cadet of the Month Nishimwe, game-day volunteers)

Filed three keepers under `raw/social/` from the 2026-10-05 → 2026-10-12 window: Cadet of the Month October 2026 IG (~Oct 9, **Cadet Nishimwe**), game-day stadium volunteers IG (~Oct 8), FB cross-post (~Oct 9, shown as “3d”; captions not identical to IG). Grammar as posted: “him and his team … and make it.” “2026 Mogadishu event” is caption wording only — not characterized. Name form **Cadet Nishimwe** (surname) only; pronoun **he** from caption; first name, class year, major, hometown not in source; no entity page (cadet-card entity ingests cancelled). Scout: no Nishimwe FB cross-post visible; FB login wall beyond these posts. Compiled [[wku-rotc-social-2026-10-12]]. Updated [[hilltopper-battalion]] (Cadet of the Month; game-day volunteers linked to Big Red push-up board). Media descriptions are Scout’s, not captions.

## [2026-10-19] ingest | Social Scout pack (Ranger Team sneak peek)

Filed two keepers (one post, two platforms) under `raw/social/` from the 2026-10-12 → 2026-10-19 window: Ranger Team sneak peek IG (~Oct 15) and FB (~Oct 15–16, shown as “3d”). Caption spelling **peak** as posted (“sneak peak”). IG ends `@7bde_rotc`; FB ends `7th Brigade Army ROTC` — do not blend. No named cadets. No roster, competition, or schedule facts added. Compiled [[wku-rotc-social-2026-10-19]]. Updated [[hilltopper-battalion]] (sneak peek linked to Ranger Team 9/11 stair climb). Media descriptions are Scout’s, not captions.

## [2026-10-26] ingest | Social Scout pack (Whiskey Company CFT, CST ruck, 6 mile ruck)

Filed four keepers under `raw/social/` from the 2026-10-19 → 2026-10-26 window: Whiskey Company first CFT FB reel (~Oct 21), ruck/CST FB reel (~Oct 24), 6 mile ruck IG (~Oct 22) and FB album (~Oct 22–23). FB dates approximate (~). Caption wording **competed** and hashtag `#boldwarrierbrigade` as posted. “Every cadet who participated passed the CFT in under 30 minutes.” Named cadets **CDT E. Critser** (23m and 22s) and **CDT E. Nishimwe** (18m and 35s) as posted only; no entity pages; no times beyond caption. Do not add CFT standards or Whiskey Company facts beyond the caption. FB 6-mile album caption not captured line-for-line (Scout: same as IG, ending “7th Brigade Army ROTC Western Kentucky University”) — do not reconstruct. Compiled [[wku-rotc-social-2026-10-26]]. Updated [[hilltopper-battalion]] (CFT; CST ruck; Halloween PT costume-contest teaser). Media descriptions are Scout’s; CFT/CST reels not watched.

## [2026-11-02] ingest | Social Scout pack (survival skills, Halloween PT, Happy Halloween reel)

Filed three keepers under `raw/social/` from the 2026-10-26 → 2026-11-02 window: survival skills IG (~Oct 26; hooches, ranger rolling, camo, field hygiene as captioned), annual Halloween PT IG (~Oct 29), Happy Halloween reel IG (~Oct 31) with FB cross-post URL `https://www.facebook.com/reel/2187081565497383/` and Scout-reported 195 reactions in the same file. Media not inspected; Halloween reel video not watched. No named cadets. Halloween PT caption: “annual Halloween PT”; closes the Oct 22 costume-contest teaser — **winner not named**. “Almost FTX!!” is caption wording only. FB Halloween reel caption truncated at “See more”; visible start matches IG — do not reconstruct. No public FB versions of #1 or #2. Compiled [[wku-rotc-social-2026-11-02]]. Updated [[hilltopper-battalion]].

## [2026-11-09] ingest | Social Scout pack (October Cadets of the Month, LLAB Ag farm, Almost FTX tensions)

Filed four keepers under `raw/social/` from the 2026-11-02 → 2026-11-09 window: October Cadets of the Month IG (~Nov 2; **Cadet Critser** / Whiskey, **Cadet Najjar** / Kilo, **Cadet Soumare** / Uniform as captioned; “why they joined” slide text not captured), LLAB at `@wku_agriculture` farm IG (~Nov 7), Almost FTX tensions reel IG (~Nov 5) and FB cross-post (pack listed one caption block; FB caption not independently captured — do not reconstruct). No cadet entity pages. Company names Whiskey / Kilo / Uniform only as captioned. Distinct from the Oct 9 Cadet Nishimwe COTM post — do not blend. Media and carousel slide text not inspected/captured. Scout skipped a Nov 3 rifle-meme post. Compiled [[wku-rotc-social-2026-11-09]]. Updated [[hilltopper-battalion]].

## [2026-11-16] ingest | Social Scout pack (Homecoming Parade, Preston Center pool)

Filed two keepers under `raw/social/` from the 2026-11-09 → 2026-11-16 window: Homecoming Parade FB (~Nov 13; caption “WKU Homecoming Parade “Big Red’s World Tour””; hashtag `#boldwarrierbrigade` as posted; companion video no caption) and Preston Center pool FB (~Nov 12; **no caption**; location tag “at Preston Center” only — do not invent the training). Media not inspected. Scout: IG not verifiable this week due to login wall (not a confirmed zero); FB feed beyond Nov 13 blocked. Compiled [[wku-rotc-social-2026-11-16]]. Updated [[hilltopper-battalion]].

## [2026-11-23] ingest | Social Scout pack (Fall FTX, AFT, Norwegian Foot March)

Filed six keepers under `raw/social/` from the 2026-11-16 → 2026-11-23 window: Fall FTX Black Hawk IG+FB (~Nov 22; **black hawk** lowercase; **Brigadier General Wertzler** as captioned only — no entity page); FTX confidence course IG (~Nov 21; **Hilltppper** as posted); Kilo Company AFT IG (~Nov 18) and Whiskey Company AFT IG (~Nov 17) — **AFT** as captioned, do not expand or add standards; Norwegian Foot March IG (~Nov 16; hosted by `@thewabashbattalion` at University of Southern Indiana; seven cadets + times in caption order). Pack heading “collab @kyarmyguard” is Scout framing, **not caption**, **not a KB fact**. No cadet entity pages. Scout: FB checked only the newest post (login wall). Media not inspected. Compiled [[wku-rotc-social-2026-11-23]]. Updated [[hilltopper-battalion]].

## [2026-11-30] ingest | Social Scout pack (Wertzler Army Values, Fall FTX land nav, Thanksgiving)

Filed six keepers under `raw/social/` from the 2026-11-23 → 2026-11-30 window: meeting BG Wertzler / Army Values IG (~Nov 24; caption’s claim that Wertzler “serves as the Deputy Adjutant General for the Kentucky National Guard” — attributed to that post only; Army Values list as posted; **Cadet Mains**, **Cadet Najjar**, **Cadet Martin** name forms only — no entity pages); Fall FTX land nav IG (~Nov 25); night land nav IG (~Nov 26; **Hilltppper**, **at out Fall FTX** as posted); Thanksgiving IG (~Nov 27; media unseen; **Hilltppper**, **future hold** as posted); ruck reel IG (~Nov 29; “A walk in the park… allegedly / Embrace the suck”) and FB (~Nov 28 3:20 PM; caption truncated, permalink not captured — do not reconstruct). Distinct from the ~Nov 22 Black Hawk caption (no DAG title there). Do not invent FTX location, dates, or course details. Scout “Why” is not a KB fact. IG dates estimated from relative ages. Scout: IG grid/FB feed hit login walls; week **may be incomplete**. Compiled [[wku-rotc-social-2026-11-30]]. Updated [[hilltopper-battalion]]; forward link from [[wku-rotc-social-2026-11-23]].

## [2026-12-07] ingest | Social Scout pack (2026 Branch Night, MSIV four-years reel)

Filed four keepers under `raw/social/` from the 2026-11-30 → 2026-12-07 window: 2026 Branch Night IG (posted Dec 4 about 8:32 PM CST / 2026-12-05 02:32 UTC; no cadets or branches named — add none; Scout: collab with `@7bde_rotc` as collab handle only, not in the caption; Scout: **148** likes at scan time, point-in-time count) and FB (Dec 5, 7:11 AM CST; caption truncated, permalink not captured — do not reconstruct); MSIV four-years reel IG (Dec 6; 2:29 reel; no one named; spelling **Hilltppper** as posted; the line “commissioning in the spring of 2027” is **that post’s wording**, not an independently confirmed commissioning date) and FB (Dec 6, 8:57 AM CST; caption truncated, permalink not captured — do not reconstruct). Scout “Why” is not a KB fact. Scout: IG grid behind a login wall; posts were reached through public post pages; FB captions truncated; full text from IG. Compiled [[wku-rotc-social-2026-12-07]]. Updated [[hilltopper-battalion]]; forward link from [[wku-rotc-social-2026-11-30]].

## [2026-12-14] ingest | Social Scout pack (land nav pizza reel)

Filed one keeper under `raw/social/` from the 2026-12-07 → 2026-12-14 window: land nav pizza reel IG (Dec 7, 2026, 11:15 AM CT; caption verbatim including emoji, hashtags as posted, and tagged handles `@wku` `@7bde_rotc` — tagged handles only, do not expand; no named cadets — add none; distinct from Fall FTX land nav captions). Scout: about **496** likes at scan time (point-in-time). Facebook: Scout listed a Monday, December 7, 2026, 11:15 AM (Bowling Green) item; reel URL `https://www.facebook.com/reel/2380016949489025/` seen on the page but **not opened** — **unconfirmed** as this Instagram post; do not reconstruct a Facebook caption; do not assert it is the same post. Scout “Why” is not a KB fact. Hashtags as posted, not program slogans. Scout: IG public grid showed nothing from Dec 8–14 (stories not checked); FB login wall hid later posts (not a confirmed zero). Week **may be incomplete**. Compiled [[wku-rotc-social-2026-12-14]]. Updated [[hilltopper-battalion]]; forward link from [[wku-rotc-social-2026-12-07]].
