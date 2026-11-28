# Entra ID Risky Sign-In Response Lab

Hands-on lab in Microsoft Entra ID (P2 trial) where I simulated a credential-compromise attack against a test user, watched Conditional Access and Identity Protection respond, investigated the event like a help desk / SOC analyst, and remediated the account.

📺 **Full walkthrough video (13 min):** [Watch on LinkedIn]([LINKEDIN_POST_URL_HERE](https://lnkd.in/p/ev2AJZqc)

> All tenant domains, email addresses, object/request/correlation IDs, IP addresses and saved-password prompts are blurred in the video and screenshots.

---

## Scenario

A user's password has been stolen. The attacker signs in from an anonymizing network (Tor exit node in Germany). The goal: prove the tenant **detects** the risky sign-in, **blocks** the attacker, **flags** the user, and **forces** a secure recovery — without locking out the admins.

## Lab Structure

| Folder | What it covers |
|---|---|
| [01-break-glass](01-break-glass/) | Emergency access account + MFA-for-all baseline policy |
| [02-risk-policies](02-risk-policies/) | Sign-in risk and user risk Conditional Access policies |
| [03-simulated-attack](03-simulated-attack/) | Tor sign-in with the "stolen" password, MFA prompt denied |
| [04-investigation](04-investigation/) | Sign-in logs, Conditional Access results, Risky users |
| [05-remediation](05-remediation/) | Forced secure password change, risk cleared |

## Policies Built

| Policy | Assignment | Condition | Grant / Session | State |
|---|---|---|---|---|
| Require MFA for all users | All users, **break-glass excluded** | Any sign-in | Require MFA | On |
| Risk Pilot – Sign-in risk | Pilot users, break-glass excluded | Sign-in risk: High, Medium | Require MFA + sign-in frequency (every time) | On |
| Risk Pilot – User risk | Pilot users, break-glass excluded | User risk: High | Require password change (+ MFA) | On |

## Incident Ticket — HD-2001

| Stage | Details |
|---|---|
| **Request** | Test user reports an unexpected MFA prompt they did not start. |
| **Verification** | Confirmed the user's identity and that they were not signing in at that time. |
| **Investigation** | Sign-in logs showed a sign-in from Olbernhau, Sachsen, DE (Tor) — status *Interrupted*, error **50074** (strong authentication required). Conditional Access tab showed the MFA policies applied and the result **Failure** (MFA not completed). The user denied the prompt and reported it as suspicious → Identity Protection raised the user to **High risk**. |
| **Action** | User-risk policy required a secure password change at next sign-in. User completed MFA and reset the password. |
| **Result** | Attacker never got past MFA. User's risk state cleared from *Risky users* — no admin password reset needed. |

## Key Log Codes Seen

| Code | Meaning |
|---|---|
| 0 | Success |
| 50074 | Strong authentication (MFA) required — attacker stopped here |
| 50126 | Invalid username or password |
| 50055 | Password expired / must be changed |

## Challenges & Fixes

- **Security Defaults blocked Conditional Access.** CA policies can't be enabled while Security Defaults is on. I disabled it and replaced it with an explicit *Require MFA for all users* policy so the tenant was never left without MFA.
- **Avoiding a lockout.** Created a break-glass Global Admin first and excluded it from every policy before turning anything on.
- **Detection delay.** Identity Protection risk does not always appear instantly; the user-reported suspicious activity gave a reliable, immediate risk signal for the demo.
- **Redacting the recording.** The raw screen recording exposed my tenant domain, personal email, IPs and IDs. I redacted it frame-by-frame with OCR-driven blurring and verified the output with a second OCR pass.

## Skills Demonstrated

Conditional Access design · Identity Protection (sign-in risk, user risk) · break-glass / emergency access · MFA with number matching · sign-in log analysis · Entra error codes · incident ticket documentation · self-service risk remediation

## Related Labs

- [entra-id-identity-administration](https://github.com/cyb-berm/entra-id-identity-administration)
- [entra-id-helpdesk-identity-lifecycle-lab](https://github.com/cyb-berm/entra-id-helpdesk-identity-lifecycle-lab)

---
*Lab built in a personal Microsoft Entra ID P2 trial tenant. Studying for SC-300 (Identity and Access Administrator).*
