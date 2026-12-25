# Who gets in

- [Asking for access](#asking-for-access)
- [People from outside](#people-from-outside)
- [Two jobs one person shouldn't hold](#two-jobs-one-person-shouldnt-hold)
- [Every three months](#every-three-months)

## Asking for access

1. The manager asks, and names the job. "She will enter vendor invoices," not "same as Maria."
2. The person who owns that part of the system says yes. For money, that is the finance controller.
3. The security analyst checks that it doesn't give one person two jobs they shouldn't hold.
4. The access goes on, and the request is saved with the date and both names.

We never copy another person's access. Maria has been here for nine years, and she has picked up a lot along the way.

## People from outside

Our Microsoft partner, the licensing company and the add-on vendors all need to get in at some point.

1. The contract is signed first.
2. They come in with their own name and their own work email. No shared accounts.
3. Someone on our team is responsible for them.
4. Every account has an end date: the end of the contract or 90 days, whichever comes first.
5. They start in a test system. Production is only for the days the job needs it.
6. The end date covers all of it: the ERP, the Teams channel, the shared files, and any Visual Studio license we gave them.
7. When the contract ends, the access ends that day.

If they need longer, we renew it. That takes two minutes, and somebody has to say yes again.

## Two jobs one person shouldn't hold

| One person shouldn't be able to do both | What could happen |
| --- | --- |
| **Change a vendor's bank account**<br>and pay that vendor | Our money goes to the wrong place, and nobody else sees it. |
| **Add a new vendor**<br>and approve its invoices | We pay a company that doesn't exist. |
| **Write a journal entry**<br>and approve it | The books say what one person wants them to say. |
| **Write the code**<br>and put it in production | A change goes live that nobody tested. |
| **Give access**<br>and check the access | Nobody is checking. |

The first one is what the auditors found. Since March 17, a second person approves every change to a vendor's bank account.

**When there is no other way.** Sometimes a team is too small to split a job. Then we write down why, put an end date on it, and someone else reads a list every month of what that person did.

**What Dynamics does for you, and what it doesn't.** F&O can hold these rules. It checks them when someone's role changes. For everyone already in, somebody has to run the check, one rule at a time. It also doesn't check people who get their roles through a group in Microsoft Entra ID. So the security analyst runs every rule every three months, and looks at the groups by hand.

## Every three months

| The list goes out | Signed by |
| --- | --- |
| **Tuesday, March 9** | March 16 |
| **Tuesday, June 8** | June 15 |
| **Tuesday, September 14** | September 21 |
| **Thursday, December 9** | December 16 |

Every date is after the books close, so managers have time to read it.

Each manager sees their own people and answers one question for each name: keep, change or remove. If there is no answer by the last day, we call. If there is still no answer, the access comes off until there is one.

The people who can change everything get their own list. Larkmoor has four, and the CFO signs that one.

## Where the rules come from

- [How F&O checks two jobs on one person](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/fin-ops/sysadmin/identify-resolve-conflicts-segregation-duties)
- [Finding guest accounts nobody uses](https://learn.microsoft.com/en-us/entra/identity/users/clean-up-stale-guest-accounts). The report needs an extra Microsoft license.

Back to [ERP access and audit](README.md).
