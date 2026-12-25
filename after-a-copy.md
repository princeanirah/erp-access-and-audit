# After a copy

Three times a year, UAT becomes a fresh copy of production: January 14, June 8 and July 27.

For a few hours, UAT holds real customers, real emails and real vendor connections. If we open it too soon, a test order could go to a real retailer.

- [Before the copy](#before-the-copy)
- [After the copy, in this order](#after-the-copy-in-this-order)
- [What doesn't come across](#what-doesnt-come-across)
- [Who is the environment admin?](#who-is-the-environment-admin)

## Before the copy

1. Tell the testers. Everything they built in UAT will be gone.
2. Write down the settings only UAT has: test addresses, test keys and printers.
3. Check that UAT and production are on the same version.
4. Copy F&O and CE on the same day, so they still match.

## After the copy, in this order

| Step | Why |
| --- | --- |
| **1. Keep everyone out** | F&O switches off everyone except the admin. CE starts locked too. Leave it that way for now. |
| **2. Emails and jobs off** | Scheduled jobs arrive on hold. We turn on only the ones we are testing. |
| **3. Connect F&O and CE again** | The copy removes dual-write, so we set the maps up again. |
| **4. Put the vendor keys back** | Test keys, never the production ones. |
| **5. Hide what is private** | Bank accounts and personal details are changed before anyone looks. |
| **6. Change the picture on the dashboard** | So nobody thinks UAT is production. |
| **7. Send one order through** | From the order to the invoice. If it works, the rest usually does. |
| **8. Let people in** | Only the testers, and always last. |

The ERP administrator does steps 1 to 7. The security analyst does step 8.

Every extra environment is one more copy of real data to protect. That is one more reason we go from seven to four by March 26.

## What doesn't come across

- Email addresses, the mail server and the print settings
- Passwords and keys that are stored encrypted
- Attached files
- Change tracking, and the addresses that business events go to

It isn't broken. It is on Microsoft's list.

## Who is the environment admin?

After a copy, only one account can sign in to F&O: the environment admin. If that belongs to someone who left, the whole team waits.

- It should be an account the company owns, not one person's.
- Keep at least three system administrators, so there is always someone who can fix it.
- **In Lifecycle Services:** Maintain, then Update environment admin. The system goes down while it changes.
- **The newer way, still in preview:** turn on unified admin user management. Then open the user in F&O and pick Make Environment Admin. They have to be a system administrator already, and that role now comes from the Power Platform admin center.

Either way, Microsoft says to do it during planned downtime. We check the name before every copy.

## Where the rules come from

- [What happens when you refresh a database](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/database/database-refresh)
- [Copying a CE environment](https://learn.microsoft.com/en-us/power-platform/admin/copy-environment)
- [Changing the environment admin in Lifecycle Services](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/lifecycle-services/update-environment-admin)
- [Changing it the newer way](https://learn.microsoft.com/en-us/power-platform/admin/unified-experience/unified-admin-user-management)

Back to [ERP access and audit](README.md).
