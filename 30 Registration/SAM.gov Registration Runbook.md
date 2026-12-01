---
tags: [registration, sam, runbook]
entity: Agency Interregnum
status: not started
---
# SAM.gov Registration Runbook

Registration is free. Ignore any firm that charges for it. Plan 2 to 6 weeks end to end; longer if entity validation fails.

## Phase 0: gather inputs (1 evening)
- [ ] Legal business name, exactly as on IRS records (CP-575 letter or 147C letter)
- [ ] Physical address, exactly as on IRS and state records; no P.O. box
- [ ] EIN (TIN). A sole proprietor without an EIN may use an SSN, but an EIN is recommended
- [ ] State of formation and formation date (articles of organization or incorporation)
- [ ] Bank routing and account number for electronic payment
- [ ] Fiscal year end date
- [ ] Points of contact: Electronic Business POC and Government Business POC (name, email, phone); one person may fill both
- [ ] NAICS codes. Likely candidates: 541715 (R&D in physical, engineering, life sciences), 541712 if listed, 541690, 541990. Pick the ones that match the work
- [ ] Number of employees and average annual revenue (for size determination)

## Phase 1: Login.gov (15 min)
1. Go to https://sam.gov, choose Sign In, then create a Login.gov account with your work email.
2. Set up two-factor authentication. Complete identity verification when prompted.

## Phase 2: UEI (same day)
1. SAM.gov → Workspace → Get Started → Register Entity.
2. Choose "All Awards" (needed for contracts and OTs; "Financial Assistance Only" will not do).
3. Enter legal name and address. SAM runs entity validation against public records.
4. On a match, SAM issues a Unique Entity ID (UEI) at once.
5. On a no-match, open a ticket with the Federal Service Desk (fsd.gov) and upload the IRS letter and formation documents. This is the usual source of delay.

## Phase 3: full registration (1 to 2 hours)
1. Core Data: business types, EIN, financial info, POCs, executive compensation questions.
2. Assertions: NAICS codes, size metrics.
3. Representations and Certifications: FAR and DFARS answers. Read each; answer truthfully.
4. Points of Contact.
5. Submit. Sign the notarized letter only if SAM asks for it (rare since 2018 rule change; follow the screen).

## Phase 4: processing (2 to 6 weeks)
- IRS validates the EIN and name (a few days).
- DLA assigns a CAGE code (U.S. entities).
- Status changes to "Active". Check under Entity Management.

## Phase 5: after Active
- [ ] Record UEI, CAGE, expiry date in this note
- [ ] Set a reminder 60 days before expiry; renew every 12 months
- [ ] Register in PIEE / WAWF (needed before a DoD award)
- [ ] Consider a CMMC Level 1 self-assessment (SPRS entry); required by the Stage A QBIT

## Record
| Field | Value |
| --- | --- |
| UEI | |
| CAGE | |
| Active date | |
| Expiry | |
