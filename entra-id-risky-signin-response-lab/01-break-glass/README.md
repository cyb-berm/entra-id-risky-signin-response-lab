# 01 – Break-Glass Account & MFA Baseline

Before turning on any risk policy, I created an emergency access (break-glass) account so a bad policy can't lock every admin out of the tenant.

**Steps**
1. Created a cloud-only `breakglass` account with a long random password and assigned **Global Administrator** (Active, not Eligible).
2. Disabled Security Defaults (required to use Conditional Access).
3. Created **Require multifactor authentication for all users** — All users, with the break-glass account excluded.

![Break-glass account with Global Administrator](screenshots/01-breakglass-global-admin.jpg)

![MFA-for-all policy with break-glass excluded](screenshots/02-mfa-all-users-breakglass-excluded.jpg)

**Why it matters:** Microsoft recommends at least one excluded emergency account. Every policy in this lab excludes it.
