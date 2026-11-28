# 02 – Risk-Based Conditional Access Policies

Two pilot policies, scoped to test users and excluding break-glass.

**Policy A – Risk Pilot: Sign-in risk**
- Condition: sign-in risk **High** and **Medium**
- Grant: require MFA · Session: sign-in frequency every time

![Sign-in risk policy](screenshots/01-signin-risk-policy-require-mfa.jpg)

**Policy B – Risk Pilot: User risk**
- Condition: user risk **High**
- Grant: require password change (with MFA)

![User risk policy](screenshots/02-user-risk-policy-require-password-change.jpg)

Both policies switched **On** after confirming the break-glass exclusion:

![Policies enabled](screenshots/03-risk-pilot-policies-enabled.jpg)

**Sign-in risk vs. user risk:** sign-in risk scores a single attempt (is *this* sign-in suspicious?); user risk scores the account (is this identity likely compromised?).
