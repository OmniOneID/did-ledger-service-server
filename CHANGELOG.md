# Changelog

## [Released] (v3.0.0)

### 🚀 New Features
- Ledger Service Server
    - API key authentication of Agent API calls (`X-API-Key`) with role-based access (`TAS`, `ISSUER`, `READ`)
    - DID Document and VC status change history
    - API logs, audit logs, and server configuration
- LSS Admin Console
    - DID Document, VC Metadata, VC Schema, ZKP Credential Schema, and ZKP Credential Definition lookup
    - API key issuance, activation, deactivation, and renewal
    - Admin accounts, password policy, API logs, audit logs, and server configuration

### 🔧 Changes
- Server version 3.0.0 (`did-ledger-service-server-3.0.0.jar`)
- Uses `did-common-sdk-server` 3.0.0 instead of local utilities
- Versioned DID lookup reads `versionId` from the DID key URL
- Added the Admin Console operation guide and the table definition document
- Admin Console APIs require a signed-in admin with access and refresh tokens. The sign-in state is shared across browser tabs
- Only ROOT admins can register, change, or delete admin accounts
- Logout revokes the session and is recorded in the audit log. Deletion audit logs record the admin login ID
- Added GitHub Actions workflows for CI, release builds, and PR assignment

### 🐛 Bug Fixes
- Expired API keys are rejected
- Changing the admin password policy requires authentication
- Session tokens are cleared on logout and login failure
- Added the missing Admin Console `index.html`
- The Admin Console returns to the sign-in page after repeated unauthorized responses
- Admin Console
    - Sign-in fields are validated with English messages, the sign-in controls stay inside the login card, and the unused forgot-password link is removed
    - Password policy settings reject decimal values
    - Non-ROOT admins cannot open the admin registration page
    - Lists keep a fixed row height, center cells vertically, and show '-' for empty cells, empty dates, and empty arrays
    - API key expiry dates use the list's date-time format
    - Audit log Target Type and DID change Reason are chosen from fixed values
    - Read-only fields show no text cursor or focus highlight

## v2.0.1 (2026-04-14)

### 🐛 Bug Fixes
    - Ledger Service Server
        - Fixed an issue where the existing `did` and `role` values were not preserved during DID Document update
        - Resolved a not-null constraint violation on the `did` column during DID Document version update
        - Fixed a 500 error in the DID Document update flow (`propose-update-diddoc` → `request-update-diddoc`)

## v2.0.0 (2025-06-12)

### 🚀 New Features
    - Ledger Service Server
        - DID Document creation, registration, and status changes
        - VC Meta creation and VC status changes
        - VC Schema registration and management
        - ZKP Credential Schema and ZKP Credential Definition registration and management