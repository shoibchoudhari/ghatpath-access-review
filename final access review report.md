# Q3 2026–27 User Access Review
## Ghatpath Coach Lines Pvt Ltd (fictional)

**Prepared by:** Mohammed Shoib Choudhari  
**Report date:** 26 December 2026  
**Review date:** 30 November 2026  
**Review scope:** Directory, Booking Console, Finance System, and VPN  
**Policy basis:** `policy/ACCESS-POLICY.md`, version 1.3

---

## 1. Executive summary

A quarterly access review was performed using the HR employee roster, contractor register, four system account exports, VPN session records, the role matrix, the service-account register, and the segregation-of-duties (SoD) rules.

The review identified **48 findings: 3 Critical, 22 High, 12 Medium, and 11 Low**. The most urgent issue is activity after a person's permitted access end date. Three post-exit activity findings were identified across the Directory, Booking Console, and VPN. These must be escalated immediately as potential security incidents.

Other issues include enabled accounts for leavers and expired contractors, excessive permissions, dormant accounts, unmatched accounts, unregistered non-person accounts, an orphaned service-account owner, and SoD conflicts.

**Immediate management action:** escalate the three post-exit activity cases to the security lead, disable all accounts belonging to the affected people, preserve relevant logs, and investigate before contacting the former employees.

## 2. Findings by type and system

| Finding type | Directory | Booking Console | Finance | VPN | Booking + Finance | Total |
|---|---:|---:|---:|---:|---:|---:|
| `LEAVER_ENABLED` | 2 | 3 | 1 | 3 | 0 | 9 |
| `POST_EXIT_ACTIVITY` | 1 | 1 | 0 | 1 | 0 | 3 |
| `CONTRACTOR_EXPIRED` | 1 | 1 | 0 | 1 | 0 | 3 |
| `EXCESS_ROLE` | 0 | 4 | 3 | 1 | 0 | 8 |
| `DORMANT` | 6 | 2 | 1 | 2 | 0 | 11 |
| `UNMATCHED_ACCOUNT` | 1 | 1 | 1 | 1 | 0 | 4 |
| `UNREGISTERED_SERVICE` | 1 | 1 | 1 | 0 | 0 | 3 |
| `ORPHANED_OWNER` | 1 | 0 | 0 | 0 | 0 | 1 |
| `SOD_CONFLICT` | 0 | 2 | 2 | 0 | 2 | 6 |
| **Total** | **13** | **15** | **9** | **9** | **2** | **48** |

### Severity summary

| Severity | Count |
|---|---:|
| Critical | 3 |
| High | 22 |
| Medium | 12 |
| Low | 11 |
| **Total** | **48** |

Critical findings are all `POST_EXIT_ACTIVITY`. High findings comprise `LEAVER_ENABLED`, `CONTRACTOR_EXPIRED`, `UNMATCHED_ACCOUNT`, and `SOD_CONFLICT`. Medium findings comprise `EXCESS_ROLE`, `UNREGISTERED_SERVICE`, and `ORPHANED_OWNER`. Low findings are `DORMANT`.

## 3. Top three risks and recommended remediation

### Risk 1 — Activity after an employee's permitted end date

Three post-exit activity cases were identified:

- **Directory:** `aarti.deshpande` — associated with employee `GCL-0181`; directory activity was recorded on 21 November 2026 at 22:11 IST.
- **Booking Console:** `ashwini.ghorpade@ghatpath.example` — associated with employee `GCL-0138`; a login was recorded on 2 November 2026 at 10:12 IST.
- **VPN:** `aarti.deshpande` — associated with employee `GCL-0181`; a VPN session started on 21 November 2026 at 22:10 IST.

These dates are after the relevant employees' recorded last working days. The Directory and VPN observations relate to the same person but are separate system findings, as required by the policy.

**Why it matters:** Former staff access can expose passenger and booking information, operational systems, company communications, or remote-access services. The observed activity may be legitimate data-export timing or an actual unauthorized access event; the records alone do not establish intent or prove compromise.

**Required action:** escalate to the security lead immediately as a possible incident; disable all accounts belonging to each affected person; preserve identity, application, and VPN logs; investigate the activity and its source; do not contact the former employee until directed by the incident lead.

### Risk 2 — Excessive permissions and segregation-of-duties conflicts

The review identified eight `EXCESS_ROLE` findings and six `SOD_CONFLICT` findings.

The role review found permissions outside the person's permitted role in the approved matrix. The SoD review identified people holding both sides of one or more prohibited combinations on enabled accounts.

The policy's four SoD combinations cover:
- Creating and approving a payment.
- Maintaining supplier records and approving payments.
- Initiating and approving a refund.
- Approving a refund in the Booking Console and creating the corresponding payment in Finance.

**Why it matters:** In a coach operator, these conflicts could allow one person to create and approve payments, manipulate supplier details, or initiate and approve refunds without independent review.

**Required action:** remove excess roles within five working days. For each SoD conflict, remove one of the conflicting roles or document a signed exception with a compensating control. Prioritize payment and supplier-related permissions and review transaction logs for activity during the period of conflicting access.

### Risk 3 — Weak account lifecycle and ownership controls

The review found nine enabled accounts associated with leavers, three enabled accounts associated with expired contractors, four unmatched enabled person accounts, three unregistered or prohibited non-person accounts, and one registered non-person account whose owner is no longer valid.

**Why it matters:** Accounts without a current, verified owner or business need are difficult to monitor and can remain active after a person's relationship with the company ends.

**Required action:**
- Disable leaver accounts within one working day.
- Disable expired contractor accounts within one working day and notify the sponsor.
- Disable unmatched accounts within one working day unless a valid owner is found and recorded.
- Register non-person accounts with a responsible owner within five working days or disable them.
- Assign a new owner to the orphaned service account within five working days.
- Replace any shared Finance login with named user accounts.

## 4. Problems in the role matrix itself

The role matrix creates two inherent SoD risks:

1. **Finance Manager:** the matrix includes both `vendor_master` and `payment_approver`. A person with both permissions could create or modify a supplier and approve a payment to that supplier.
2. **Refunds Officer:** the matrix includes `refund_approver` in the Booking Console and `payment_creator` in Finance. A person with both permissions could approve a refund and create its associated payment.

These are design-level conflicts, not merely individual provisioning mistakes. The SoD rules correctly flag them even when both permissions are technically allowed by the role matrix.

**Recommended matrix changes:**
- Separate supplier maintenance from payment approval. Assign these duties to different roles or require an independently evidenced approval control.
- Separate Booking Console refund approval from Finance payment creation.
- Add automated provisioning checks that reject conflicting role combinations.
- If a business exception is unavoidable, require documented approval, a named risk owner, a time limit, and a compensating review performed by someone independent.

## 5. Data-quality issues and treatment

| Data issue | Example / source | Treatment |
|---|---|---|
| Mixed HR date formats | HR date fields contain `YYYY-MM-DD` and `DD-MM-YYYY` values | Parsed according to the source format; compared as calendar dates in IST. |
| Duplicate employee records | More than one row can exist for an `employee_id` in `hr/hr_roster.csv` | Used the row with the latest `join_date`, as required by policy. |
| Name formatting differences | `LASTNAME, Firstname`, mixed case, and extra spaces | Normalized case and whitespace and converted surname-first names before exact matching. |
| Legacy email domain | Booking Console may use `@ghatpathcoaches.example` | Treated as the same mailbox as `@ghatpath.example`, as specified by policy. |
| Different employee ID formats | Finance `user_code` omits the hyphen, e.g. `GCL0042` | Converted to the HR format `GCL-0042` for matching. |
| Different account status labels | Booking Console uses `Active`, `Locked`, and `Disabled` | Treated both `Active` and `Locked` as enabled; `Disabled` as not enabled. |
| Different timestamp zones | Directory, Finance, and VPN timestamps are UTC; Booking Console timestamps are IST | Converted timestamps to IST before comparing them with HR end dates and the review window. |
| VPN activity represented separately | VPN account inventory and VPN session history are separate files | Matched VPN usernames to Directory usernames and used the latest session start time for activity checks. |

Matching followed the exact sequence in policy section 6: Directory employee ID or permitted fallback; Booking Console email through the Directory identity or contractor email; Finance user code to employee ID; and VPN username to Directory username. No account was assigned to a person using initials, partial names, or guesswork.

**Methodology limitation:** the review summary retained the final unmatched-account count (four), but did not retain a reproducible count of successful matches broken down by each matching method. Those per-method totals should be generated from the final account-to-person reconciliation worksheet rather than estimated.

## 6. Method and repeatability

The review was performed as follows:

1. Read the access-review policy and extracted the review date, enabled-status definitions, matching order, date rules, severity levels, precedence rules, and required actions.
2. Selected the current HR record for each employee ID by latest `join_date`; retained contractor records and their access end dates.
3. Matched enabled person accounts to HR identities using the policy's prescribed identifiers and exact-match rules.
4. Checked enabled accounts for leaver and expired-contractor status. Where applicable, checked for post-exit activity as a separate Critical finding.
5. Compared enabled person-account roles in Booking Console, Finance, and VPN with the current job title or contractor role in the role matrix.
6. Checked activity against the 90-day threshold beginning 1 September 2026 00:00 IST. For never-used accounts, applied the 31 October 2026 creation-date threshold specified in policy.
7. Checked enabled non-person accounts against `policy/service_accounts_register.csv`, including owner validity and the prohibition on shared Finance logins.
8. Applied each SoD rule to roles held by the same person on enabled accounts, including conflicts that the role matrix itself permits.
9. Recorded one finding per applicable rule and account/person, applying policy precedence and the required action wording.

**Tools and evidence:** source CSV exports and policy files in this repository; spreadsheet/CSV review and date normalization; and the supplied Python utility `tools/check_findings.py` for structural validation of the final findings file.

**Reproduction:** run the checker from the repository root after creating `findings.csv`:

```bash
python tools/check_findings.py findings.csv
```

The checker validates the CSV's structure, allowed codes, severities, account references, person IDs, and duplicates. It explicitly does **not** determine whether findings are substantively correct or complete. A successful checker run must therefore be accompanied by a manual evidence and policy review.

## 7. Limitations

This is a point-in-time review of the supplied exports taken at 09:00 IST on 30 November 2026. It does not independently establish whether an account was actually used by its named owner or whether a recorded event represents malicious activity.

The supplied data does not establish:
- Password strength, password reuse, or secure password storage.
- Whether multi-factor authentication is enabled or enforced.
- Whether application sessions, API keys, refresh tokens, or access tokens are securely issued, stored, rotated, and revoked.
- Whether privileged actions are monitored in real time.
- Whether the exports contain every relevant historical event.
- Whether each account's business owner has approved the access.
- Whether remediation actions have since been completed.

For the next review, request MFA and conditional-access configuration, privileged-access logs, authentication and token audit trails, current manager approvals, service-account credential rotation evidence, and remediation evidence for prior findings.

## 8. Conclusion

The review identified material weaknesses in joiner-mover-leaver controls, role assignment, service-account governance, and segregation of duties. The three post-exit activity findings require immediate incident-led investigation. High-severity findings should be remediated promptly, followed by role cleanup, service-account ownership corrections, and dormant-account decisions.

Management should maintain a quarterly access-review cycle, require evidence of manager approval, enforce role-based provisioning and SoD checks, and track each finding to closure with an accountable owner and completion date.

**Overall assessment: Improvement required.** Immediate attention is required for post-exit activity, followed by leaver and contractor account removal, financial SoD remediation, and ownership of unmatched or non-person accounts.

---

**End of report**
