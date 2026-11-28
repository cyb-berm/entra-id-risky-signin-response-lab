# Entra ID Risky Sign-In Response Lab

Hands-on lab in Microsoft Entra ID (P2 trial) where I simulated a credential-compromise attack against a test user, watched Conditional Access and Identity Protection respond, investigated the event like a help desk / SOC analyst, and remediated the account.

**[Read the full lab write-up with screenshots](entra-id-risky-signin-response-lab/README.md)**

## Scenario

A user's password has been stolen and the attacker signs in from an anonymizing network (a Tor exit node in Germany). The goal was to prove the tenant detects the risky sign-in, blocks the attacker, flags the user, and forces a secure recovery, without locking out the admins.

## What I did

- Created a break-glass emergency access account and an MFA-for-all baseline policy
- Built sign-in risk and user risk Conditional Access policies
- Simulated the attack: a Tor sign-in with the "stolen" password, with the MFA prompt denied
- Investigated with sign-in logs, Conditional Access results, and Risky users (error 50074: the attacker stopped at MFA)
- Remediated with a forced secure password change, and the risk state cleared
- Documented everything as incident ticket HD-2001

## Skills demonstrated

Conditional Access design, Identity Protection (sign-in risk, user risk), break-glass / emergency access, MFA, sign-in log analysis, Entra error codes, incident ticket documentation, self-service risk remediation

Built in a personal Microsoft Entra ID P2 trial tenant. Studying for SC-300 (Identity and Access Administrator).

All tenant domains, email addresses, IDs, and IP addresses are blurred in the screenshots and video.

Related labs: entra-id-identity-administration, entra-id-helpdesk-identity-lifecycle-lab
