# 05 – Remediation

Because the user was **High risk**, the user-risk policy kicked in at the next legitimate sign-in.

1. The user completed MFA, then was forced to **update their password**.

![Forced password change](screenshots/01-forced-password-change.jpg)

2. After the secure password change, Identity Protection automatically remediated the risk — **Risky users** shows no results.

![Risky users cleared](screenshots/02-risky-users-cleared.jpg)

**Result:** compromised password replaced, risk cleared, and no admin had to reset the password manually — self-remediation through policy. Ticket HD-2001 closed.
