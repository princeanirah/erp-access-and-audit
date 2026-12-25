# A bad day

- [Getting data back](#getting-data-back)
- [The first day of a cyber attack](#the-first-day-of-a-cyber-attack)
- [Before we switch it back on](#before-we-switch-it-back-on)
- [We practice](#we-practice)

## Getting data back

| What happened | What we do |
| --- | --- |
| **Someone deleted or loaded the wrong thing** | We restore a copy from before it happened into a sandbox. We take only what is missing and put it back. Everyone keeps working. |
| **The whole system is wrong** | We take production back to the minute before. It can take hours, and everything typed since is lost. The CFO says yes first. |
| **A test system is broken** | We restore it, or make a fresh copy. |

**How far back can we go?** Microsoft keeps 28 days for production and 7 days for a sandbox.

**The catch.** A copy or a restore starts the count over. The day after we refresh UAT, UAT has one day to go back to, not seven.

## The first day of a cyber attack

Dynamics runs in Microsoft's cloud. So our own servers can be locked while the ERP still works. For the ERP, the bigger danger is a stolen sign-in.

| When | What we do |
| --- | --- |
| **First 15 minutes**<br>Cut it off | Take the computers off the network, but leave them on. What is in their memory is evidence. |
| **First hour**<br>Pick up the phone | No email, because they may be reading it. The CIO takes charge. The insurance company and the security company get the first calls. |
| **The same hour**<br>Close the ERP's doors | Stop the connections to the bank, the retailers and the vendors. Sign everyone out, and lock any account that looks stolen. |
| **That morning**<br>Keep shipping | We pick on paper, the same way as any other outage. |
| **That afternoon**<br>Tell people | The CEO and the lawyers decide what we say to retailers, the bank and our own people. We report it to the FBI. |
| **That evening**<br>Write it down | One page: what we saw, what we did, and at what time. |

Paying a ransom is for the CEO, the lawyers and the insurance company to decide. It isn't an IT decision.

## Before we switch it back on

1. Only clean computers come back.
2. Everyone gets a new password, and a second step to sign in.
3. Every connection gets a new key.
4. We look at who was given access in the last 30 days, and which vendor bank accounts changed.
5. Finance checks the last payment run, line by line.
6. The bank connection opens last.

## We practice

- **May 11.** We restore a copy of production into a sandbox and time it. The time goes in the [audit folder](the-audit-folder.md).
- **October 26.** Two hours around a table. Someone reads out a bad day, and each person says what they would do first. The list of phone numbers is printed, because the one on the server won't open.

## Where the rules come from

- [Taking a database back to an earlier time](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/database/database-point-in-time-restore)
- [The ransomware guide from CISA](https://www.cisa.gov/stopransomware/ransomware-guide), the U.S. government's cyber security agency

Back to [ERP access and audit](README.md).
