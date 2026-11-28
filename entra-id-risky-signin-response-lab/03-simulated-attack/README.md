# 03 – Simulated Attack

Acting as the attacker, I signed in to My Apps as the test user from **Tor Browser** using the "stolen" password.

1. Password accepted — the attacker has valid credentials.

![Tor sign-in password entry](screenshots/01-tor-signin-password-entry.jpg)

2. Conditional Access demanded MFA. The real user received an **Authenticator number-matching** prompt they didn't start.

![MFA number match prompt](screenshots/02-mfa-number-match-prompt.jpg)

3. The user denied the prompt and reported it as suspicious. The attacker's session ended with **Request denied**.

![Request denied](screenshots/03-request-denied.jpg)

**Takeaway:** a correct password alone wasn't enough. MFA plus an alert user stopped the attack.
