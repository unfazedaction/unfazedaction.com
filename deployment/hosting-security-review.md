# Hosting security candidate — UA-WEB-010-008

Baseline: 56f4565f4e69cf96c4072056c7f2eaff31b17798. Reference only; not an active firebase.json. No deployment authorized.

## Static dependency audit
Reviewed all 47 deployed HTML, JS and CSS files (50 public files minus 3 binary media assets and app-ads.txt = 46; inventory count to be reconciled against tree). Firebase modular SDK 13.4.0 uses www.gstatic.com; Auth and Firestore require runtime Google API connections. Homepage and Specialist pages use inline styles; legacy thoughtforge/index.html uses inline redirect JavaScript preserving query/hash. Local hero media and image assets require self. No external CSS URLs identified. Static inspection cannot establish all runtime SDK endpoints.

## Candidate
Keep original 26 ignore patterns and public directory. CSP report-only, no external reporting endpoint. Inline legacy redirect intentionally produces a report until externalized or hash-allowed; do not enforce CSP yet. Inline styles retained for compatibility; tighten in future. Candidate includes X-Frame-Options DENY, nosniff, strict-origin-when-cross-origin and denied camera/microphone/geolocation. Auth iframe origins for staging and production are provisional; scope to target at deployment. HSTS deliberately omitted from this initial staging candidate: default Firebase subdomains have platform-managed HSTS; custom domain certificate readiness must be confirmed before production HSTS (proposed max-age=86400, no includeSubDomains or preload). No COOP/COEP changes.

## Gates
Before staging deployment: explicit authorization, separate staging workspace, correct staging project and configuration, exact ignore list, preserve existing staging data. Test headers on actual HTTP responses, report-only console violations across public pages, Auth sign-in/out and refresh, Member Area, Firestore reads and staging-only writes, legacy redirect including query/hash, media and layouts. No production credentials or data in staging. Resolve legitimate CSP violations and retest before enforcement. Verify framing and MIME behavior. Production deployment requires separate authorization, confirmed WWW HTTPS, environment-specific CSP origins, rollback version and targeted post-deploy checks. No DNS, Auth, Firestore, App Check or billing changes. Existing security findings remain open.
