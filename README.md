# chsp-desk
Personal CHSP provider discovery and research tool


## Personal research pilot (v0.3)

Static browser-only provider discovery and printable shortlists for Whitehorse, Manningham and Maroondah. Services: personal care, Meals on Wheels, domestic assistance, in-home respite and community transport. No patient-identifying information, analytics, provider endorsements or live availability claims. Searches and selections remain in memory. Do not use patient details, referral codes or case notes.

`providers.json` is the centrally maintained seed; `index.html` loads it on opening. Sources are linked for manual verification. The records are independently authored research summaries and basic contact facts, not a copy of the My Aged Care directory. No automated MAC access. Confirm funding, catchment, availability and contact details directly; records are incomplete and the pilot is not approved for clinical deployment. Public data reuse review is limited; verify source permissions before scaling. No hospital or government endorsement.

## Hosting

In repository Settings → Pages, select Deploy from a branch → `main` → `/ (root)` → Save. Expected URL: https://hfbdgd.github.io/chsp-desk/. No GitHub sign-in needed to view the public site after deployment.


## v0.2

Compact expandable results. Service records retain separate funding and catchment evidence; CHSP service evidence does not confirm current local allocation or capacity. Regional candidates are labelled. Unconfirmed funding candidates require opt-in. No automated maintenance yet. No PAC. Tabs show selected/eligible counts.


## v0.3 — 15 December 2026

Scope: six municipalities identified in Eastern Health's Community Participation Plan 2025–26, p.15 (https://www.easternhealth.org.au/wp-content/uploads/2025/02/Community_Participation_Plan_2025-26.pdf#page=15): Boroondara, Knox, Manningham, Maroondah, Whitehorse, Yarra Ranges. These are directory research boundaries, not a hospital endorsement or exhaustive discharge catchment. `publishedAreas` stores area-specific local evidence (which may be historical or partial); `areas` also includes regional candidates. Current address, service funding and capacity always require confirmation. No new service categories, no patient data. Some hospital programs have different catchments. Council-funded Knox transport is intentionally not included as CHSP. No automated MAC access or live vacancy feeds.
