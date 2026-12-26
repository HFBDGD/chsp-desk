# chsp-desk
Personal CHSP provider discovery and research tool


## Personal research pilot (v0.6)

Static browser-only provider discovery and printable shortlists for Whitehorse, Manningham, Maroondah, Knox, Yarra Ranges, Boroondara, Yarra and Stonnington. Services: personal care, Meals on Wheels, domestic assistance, in-home respite, community transport, social support and allied health. No patient-identifying information, analytics, provider endorsements or live availability claims. Searches and selections remain in memory. Do not use patient details, referral codes or case notes.

`providers.json` is the centrally maintained seed; `index.html` loads it on opening. Sources are linked for manual verification. The records are independently authored research summaries and basic contact facts, not a copy of the My Aged Care directory. No automated MAC access. Confirm funding, catchment, availability and contact details directly; records are incomplete and the pilot is not approved for clinical deployment. Public data reuse review is limited; verify source permissions before scaling. No hospital or government endorsement.

## Hosting

In repository Settings → Pages, select Deploy from a branch → `main` → `/ (root)` → Save. Expected URL: https://hfbdgd.github.io/chsp-desk/. No GitHub sign-in needed to view the public site after deployment.


## v0.2

Compact expandable results. Service records retain separate funding and catchment evidence; CHSP service evidence does not confirm current local allocation or capacity. Regional candidates are labelled. Unconfirmed funding candidates require opt-in. No automated maintenance yet. No PAC. Tabs show selected/eligible counts.


## v0.3 — 15 December 2026

Scope: six municipalities identified in Eastern Health's Community Participation Plan 2025–26, p.15 (https://www.easternhealth.org.au/wp-content/uploads/2025/02/Community_Participation_Plan_2025-26.pdf#page=15): Boroondara, Knox, Manningham, Maroondah, Whitehorse, Yarra Ranges. These are directory research boundaries, not a hospital endorsement or exhaustive discharge catchment. `publishedAreas` stores area-specific local evidence (which may be historical or partial); `areas` also includes regional candidates. Current address, service funding and capacity always require confirmation. No new service categories, no patient data. Some hospital programs have different catchments. Council-funded Knox transport is intentionally not included as CHSP. No automated MAC access or live vacancy feeds.


## v0.4 — postcode lookup and print cleanup

Postcode is the primary location input. Static, manually compiled approximate postcode-to-council lookup from G-NAF-derived NearFinder council pages (checked 15 December 2026). No address entry, external lookup requests, persistent storage or paid service. Single candidates are selected automatically; known cross-council postcodes require a council choice, including known out-of-scope overlaps. Unmapped postcodes return no match, with a manual browse option and a link to https://www.vic.gov.au/know-your-council. This is not a comprehensive address-level boundary dataset; verify addresses near boundaries and use manual override if needed. Provider data unchanged. Print title is neutral, prepared date appears once; browser-generated headers/footers must be disabled in print settings for no title/URL/date from the browser. Full print redesign deferred.

### Postcode source attribution

Incorporates or developed using G-NAF © Geoscape Australia licensed by the Commonwealth of Australia under the Open Geo-coded National Address File (G-NAF) End User Licence Agreement. Local government areas: Australian Bureau of Statistics (ASGS Edition 3), CC BY 4.0. Lookup manually compiled from these public council pages; not official address verification:
- https://postcodes.nearfinderau.com/vic/council/whitehorse
- https://postcodes.nearfinderau.com/vic/council/manningham
- https://postcodes.nearfinderau.com/vic/council/maroondah
- https://postcodes.nearfinderau.com/vic/council/knox
- https://postcodes.nearfinderau.com/vic/council/yarra-ranges
- https://postcodes.nearfinderau.com/vic/council/boroondara
- https://postcodes.nearfinderau.com/vic/council/monash
- https://postcodes.nearfinderau.com/vic/council/nillumbik
- https://postcodes.nearfinderau.com/vic/council/stonnington
- https://postcodes.nearfinderau.com/vic/council/cardinia
- https://postcodes.nearfinderau.com/vic/council/casey
- https://postcodes.nearfinderau.com/vic/council/murrindindi
- https://postcodes.nearfinderau.com/vic/council/mansfield


## v0.5 — Modern Resource Directory handout

Patient-facing A4 portrait handouts use the user-supplied independent design standard: Lato, deep blue #003D68, restrained yellow #FFCD32, white background, 22pt title, 14pt section headings, 12pt body, 17pt phone numbers, 14mm margins, two-column provider entries (contact and service information), up to two provider groups per page where they fit. Long entries and the contact guide may need extra pages rather than shrinking the text. Source-linked website domains, clickable telephone/email links and selectable text. One prepared date at the end. No hospital branding or implied endorsement. Browser print settings: A4, normal scale, headers/footers off, backgrounds on. Lato is self-hosted from https://github.com/google/fonts/tree/main/ofl/lato under SIL OFL 1.1, with license included. Arial fallback if blocked. Provider data and postcode workflow unchanged. Physical printing and browser pagination require further testing; verify provider contact and service details before distribution.

## v0.6 — 27 December 2026 — Richmond and inner east

Added Yarra and Stonnington as limited adjacent research areas (not an Eastern Health catchment or endorsement). Richmond/Burnley/Cremorne postcode 3121 maps to Yarra. Added postcode lookup for nearby areas; uncertain or shared postcodes require a council selection, and City of Melbourne/Darebin/Merri-bek/Glen Eira/Port Phillip and other out-of-scope areas do not yield assumed local results. Boundary lookup remains approximate. Sources: https://postcodes.nearfinderau.com/vic/council/yarra and https://postcodes.nearfinderau.com/vic/council/stonnington; https://www.yarracity.vic.gov.au/residents/living-yarra and https://www.stonnington.vic.gov.au/About/About-Stonnington; Australia Post postcode finder https://auspost.com.au/postcode/3121. Existing attribution above applies.

Added Chinese (any dialect), prioritised published language indications when a preferred language is selected, and added social support and allied health as initial categories. A general Chinese-speaking or cultural focus is not the same as published Cantonese or Mandarin capability; availability of a worker or group is never assumed. Some indications are provider-level or relate to another funding program; record details identify this. No live availability. Yarra Council retained community meals, transport and social support; its home-care client transfer to Mercy Health is documented in its 2024–25 annual report. Active Community Group's VIC CHSP domestic and transport listings and provider language declaration are separate from Richmond-specific coverage; ADEC advertises Mandarin for Support at Home/NDIS, not specifically CHSP. CCSSC identifies different CHSP offerings by region; its Northern Metro listing is allied health, not the domestic or respite services published for Southern/Western Metro. Moon Delight is a supplier advertising Support at Home via the approved provider or private purchase, not confirmed CHSP. Unconfirmed options remain opt-in. New categories contain starter records only, not a full audit of existing councils.
