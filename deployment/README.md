# Unfazed Action - Firebase Hosting Deployment Template

## Purpose

Preserve the verified Firebase Hosting deployment exclusions
for future authorized UA website deployments.

## Verification

Milestone: UA-WEB-010-003-C
Verification date: November 29, 2026
Exclusion patterns: 26
Synthetic deployment tests: 27/27 PASS
Restricted test files accessible: 0
Expected allowed files deployed: 1

## Deployment restrictions

This file is a reference template, not an active deployment
configuration.

The public directory refers to the prepared Firebase
deployment workspace, not the current GitHub repository root.

Do not deploy directly from this template.

Environment-specific Firebase configuration must be
prepared and verified separately.

Production deployment requires explicit owner authorization.

Never store credentials, private keys, database backups,
or other sensitive resources inside the public directory.

Firebase Hosting exclusions do not protect GitHub Pages.

Before merging deployment resources into the production
branch, verify that GitHub Pages will not publish them.

## Data preservation

Existing Firebase Authentication accounts, Firestore records,
Second Brain data, collection paths, and security rules
must remain unchanged unless separately authorized.

Retain the existing GitHub Pages configuration and CNAME
until production migration is explicitly authorized.
