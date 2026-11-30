# UA-WEB-010 — Final acceptance record

Date: 2026-11-30. Owner accepted 001–008 individually; 009 closure pending review and protected-main reconciliation. This is an evidence summary, not a new security certification.

| Milestone | Accepted evidence |
| --- | --- |
| 001 Environment preparation | Isolated staging and production workspaces/projects established. |
| 002 Staging validation | Member Area 7/7, Second Brain 12/12, isolation 11/11, production protection 9/9. Staging project and synthetic records retained. |
| 003 Production file cleanup | Five obsolete files removed; legacy redirect and active Second Brain assets retained. 26 exclusions, 27/27 synthetic publication checks; staging 55/55 functionality. |
| 004 Production readiness | Protected main ruleset 28405062; exact source rollback simulation 9/9. |
| 005 Controlled cleanup release | PR #21 merged at 56f4565f4e69cf96c4072056c7f2eaff31b17798, tree 5c83d8dce033489ac69621fe1413339d03a9dd47. Pages deployment successful; retained 141/141 acceptance checks across six groups. |
| 006 Firebase Hosting preparation | 50/50 approved public file blob hashes, production Hosting-only deploy, 10/10 smoke checks. |
| 007 Domain migration | Root A 199.36.158.100, www CNAME unfazed-action.web.app; both HTTPS and canonical redirect user-confirmed. 7/7 functional and 27/27 resource checks (19 restricted 404, eight required 200). DNS export retained. |
| 008 Hosting security | 46 source files reviewed; 51 staging files preserved; 26 exclusions retained; five initial staging headers; 8/8 report-only and 8/8 enforced compatibility; production 50/50 source integrity, six live headers, 7/7 browser checks. No observed CSP or JS errors, existing Second Brain records preserved. |

Evidence combines user-provided CLI output and browser confirmations, GitHub connector inspection and previously accepted results. These are scoped checks, not exhaustive penetration testing. No new testing is claimed here. No database snapshot was created or required by the Hosting-only change.

## Open backend security findings — not closed by Hosting headers

- UA-SEC-001: expired grants; local candidate correction, production deployment pending.
- UA-SEC-002: inactive members; local candidate correction, production deployment pending.
- UA-SEC-003: paid family entitlement enforcement; UA Core.
- UA-SEC-004: managed child privacy; UA Core.
- UA-SEC-005: founder metadata privacy; UA Core/Admin Security Foundation.
- UA-SEC-006: unverified invitations; local candidate correction, production deployment pending.

Production rules unchanged by this workstream. Candidate rules require Android/client compatibility, staging regression and separate authorized release. App Check registration/enforcement, privileged RBAC/MFA, protected audit logging and other Core/Admin controls remain separate; no commercial launch security certification. Earlier baseline evidence included monitoring-only App Check and no registered apps; re-evaluate in Core rather than claim current settings were freshly verified.

## Deferred operational improvements

- Reassess HSTS duration and subdomain coverage after stable HTTPS; no preload without separate decision.
- Tighten inline style CSP and review Firebase SDK/network dependencies when changed.
- Establish repeatable automated deployment with protected environments, least-privilege credentials, immutable action pins and required CI gates; no automatic production deployment added here.
- Retain staging and synthetic data, local backups and GitHub Pages contingency; verify contingency before use, and separately decide eventual Pages retirement/stale mirror exposure. No DNS or backend changes in 009.
- Keep canonical deployment template synchronized with live headers and verify excluded paths after publication changes.

## Closure gate

Reconcile documentation and canonical template into protected main through an authorized PR. Verify diff is deployment-only and publication exclusions remain intact. No Firebase redeployment required for reference-only reconciliation. After merge, record commit and owner acceptance of 009; hand off to Master Roadmap with deferred items open. Public source baseline and live Hosting release remain unchanged by documentation reconciliation.
