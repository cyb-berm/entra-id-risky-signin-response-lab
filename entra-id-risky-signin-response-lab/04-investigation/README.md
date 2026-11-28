# 04 – Investigation

Worked the event as ticket **HD-2001**.

**Sign-in logs** – the attacker's sign-in: application My Apps, status *Interrupted*, error **50074**, location Olbernhau, Sachsen, DE.

![Sign-in log basic info](screenshots/01-signin-log-basic-info.jpg)

**Conditional Access tab** – *Require multifactor authentication for all users* and *Risk Pilot – Sign-in risk* both applied; result **Failure** because MFA was never completed.

![Conditional Access results](screenshots/02-conditional-access-results.jpg)

**Identity Protection → Risky users** – the test user now flagged as at-risk.

![Risky users list](screenshots/03-risky-users-list.jpg)

**Risky user details** – risk level **High**; the risk history shows the user reported suspicious activity.

![Risky user details](screenshots/04-risky-user-details.jpg)

**Findings:** valid password used from an anonymizing network, MFA blocked access, no successful attacker sign-in. Account needs a secure credential reset.
