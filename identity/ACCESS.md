# Identity and access — target
Central identity authority for private control plane; implementation choice (Supabase Auth or dedicated IdP) remains pending. Institutional site is not an authentication authority. Products retain isolated databases, memberships and application-specific roles; shared identity does not imply shared access.
Use OIDC-compatible flows, audience-bound short-lived tokens, server-side membership checks, MFA for privileged operators, revocation and audit. Separate human, merchant, service and agent identities. Engine derives tenant from authenticated scope, not request fields. BFF holds service credentials server-side; no provider secrets in browser.
Roles proposed: viewer, operator, policy editor, approver, security admin; separation of duties for critical changes. Agents read/propose only unless explicitly scoped executor exists. No autonomous financial execution.
Acceptance: cross-tenant denial, wrong audience, revoked identity, expired token, privilege escalation, approval separation and audit.

## MVP candidate (20 December)
[Onboarding release](../delivery/MVP-ONBOARDING.md) adds a candidate server-side Supabase Auth adapter and product access requests; deployment exists but is disabled pending a dedicated identity project, SMTP, authorization and migration. The target OIDC/SSO, privileged MFA and complete lifecycle remain future gates. Do not equate MVP session with Engine access or central authorization.

## 20 December — MVP decision and deployment
Supabase Auth in the dedicated AtlasCore organization is the approved MVP identity authority; production BFFs are configured, signup disabled at BFF, real authentication pending email/config and a provisioned user. Shared non-financial app data can use logically segregated schemas while existing product DBs remain isolated. The first access request table is not an entitlement. See [onboarding evidence](../delivery/MVP-ONBOARDING.md).

## 20 December — Email OTP and invitation
Resend SMTP saved in dedicated Auth; native and BFF public signup remain off. Invite-only email codes, existing-account OTP and password login share the same verified identity; no automatically created user, no shared session cookie across domains and no automatic product membership. First real invitation and delivery/login verification are pending. [Evidence](../delivery/MVP-ONBOARDING.md).

## 20 December — First real invitation
Owner-authorized institutional user invited successfully; Auth record shows invited, not confirmed, not signed in, normal authenticated role. Mailbox delivery/first login remain pending. Branded PNG invite and OTP templates now saved in Supabase, with token placeholder and accessible text fallback; no public signup or financial access enabled. [Evidence](../delivery/MVP-ONBOARDING.md).

## 20 December — OTP incident and contract correction
The dedicated Auth project uses **eight-digit email OTPs (3600 seconds)**. Earlier UI and BFF accepted only six digits, causing invalid-code failures for invited users. Frontend and backend now enforce eight digits, default to email-code entry and keep password as an alternative. Existing-account OTP requests cannot create users; if the provider returns `signup_disabled` for the invited/unconfirmed path, call the supported signup-confirmation resend only, preserving a non-enumerating response and upstream rate limits. Confirm signup and recovery email templates now also use `{{ .Token }}`. Native and BFF signup remain disabled; no roles or financial privileges changed. DePiX and PagarPix production deployed; AtlasWallet source updated but Vercel Hobby deployment blocked. Actual first successful login is not yet evidenced. See the onboarding delivery record.
