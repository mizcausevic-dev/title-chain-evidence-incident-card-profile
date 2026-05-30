# Changelog

All notable changes to the Title Chain + Real-Estate Decision Incident Card Profile.

## [0.1] — 2026-05-29

### Added

- Initial draft profile (`profile.json`).
- Five-grade transaction-impact severity scale (asymptomatic → fair-lending-or-redlining-implicating).
- CFPB UDAAP category enum (unfair / deceptive / abusive / mortgage-servicing-fees-disclosure).
- ECOA Reg B incident category enum — 5 categories per 12 CFR Part 1002.
- Fair Housing Act incident category enum — 4 categories per 42 USC §3604 + HUD enforcement.
- RESPA Section 8 incident category enum — 3 categories per 12 USC §2607.
- Title-chain integrity category enum — 4 categories per ALTA + state title insurance regulation.
- `real_estate_extensions` field spec with conditional taxonomy requirements (CFPB UDAAP branch, ECOA branch, Fair Housing branch, RESPA Section 8 branch, title-chain branch).
- `affected_transactions` sub-object with loan-type + state + protected-class impact counts.
- `adverse_action_notice` sub-object capturing issuance + correction lifecycle.
- `state_reporting_obligations[]` array for per-state regulator notifications.
- `federal_reporting_path` sub-object capturing CFPB / DOJ / HUD / FTC / Treasury OFAC referral pathway.
- Audit-stream emission conventions.
- Canonical example: Pacific Coast Mortgage's vendor-side fair-lending incident affecting 89 self-employed Latino applicants in San Bernardino County tract group; triggers CFPB UDAAP + ECOA + Fair Housing + CA DFPI state-reporting; federal referral pathway documented but declined pending VendorR's v5.3 remediation.
- Standing public-language guardrail embedded in `profile.json.language_guardrail`.

### Not yet

- 50-state real-estate-commission + state-mortgage-lender breach-notification statute mapping (planned via `state-real-estate-ai-disclosure-tracker` sibling repo).
- Commercial real-estate-specific extensions (current scope is residential mortgage + MLS + title).
- Foreign-buyer / FIRPTA-related extensions (Phase 2).
- Spanish + multi-language adverse-action-notice template references (Phase 2).
- Worked example for a `title-defect-not-flagged` incident (Phase 2 — current example covers ECOA / Fair Housing / UDAAP branches only).
