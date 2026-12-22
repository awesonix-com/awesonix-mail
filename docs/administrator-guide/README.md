# Administrator Guide

| **Last updated** | 2026-12-21 |
| **Scope** | Users, registration and invitations, account recovery and deletion, mailboxes, storage, retention, rule history and rule limits, diagnostics, security, portable settings, and contacts capacity |

This guide is for the administrator of a home or small-office installation of Awesonix Mail. You do not need to be an IT expert. Each section starts with a task, such as adding a user or pausing a mailbox.

To install Awesonix Mail and create the first administrator, follow the [installation guide](../installation/README.md). For backups, upgrades, and monitoring, read the [operations guide](../operations/README.md).

## Contents

- [Where to find the administrator pages](#where-to-find-the-administrator-pages)
- [Manage users](#manage-users)
- [Let people join](#let-people-join)
- [Help a user who is locked out](#help-a-user-who-is-locked-out)
- [Approve phone access](#approve-phone-access)
- [Manage mailboxes](#manage-mailboxes)
- [Manage storage and search](#manage-storage-and-search)
- [Set remote retention](#set-remote-retention)
- [Keep rule history and limit rules](#keep-rule-history-and-limit-rules)
- [Use diagnostics](#use-diagnostics)
- [Protect and recover data](#protect-and-recover-data)
- [Upgrade to version 0.117 and go back](#upgrade-to-version-0117-and-go-back)
- [Security](#security)
- [Move settings to another installation](#move-settings-to-another-installation)
- [Contacts capacity and recovery](#contacts-capacity-and-recovery)

## Where to find the administrator pages

| Page | Use it to |
|---|---|
| **Administration** | Add and manage users, and see all mailboxes of the installation. |
| **Settings > Administration** | Set the rules for synchronisation, storage, and retention. |
| **Settings > Diagnostics** | Check the health of synchronisation, search, and notifications. |

Only administrators see the **Administration** and **Diagnostics** pages. The server APIs enforce the same rule.

Dates and times on these pages use your own date and clock preferences under **Settings > General**. Times use the local time zone of your browser. A feature can show a different time zone only if it has its own time-zone setting.

## Manage users

Awesonix Mail has its own local user accounts. These accounts are independent of the email providers.

### The founding administrator

The setup wizard at `/setup` creates the first administrator. You can stop the wizard and continue it later. While setup is unfinished, you can review the administrator details.

When you finish setup, the wizard creates exactly one initial administrator. Then the setup pages close permanently. For the wizard steps, see [Run the setup wizard](../installation/4-setup-wizard.md).

This first account is the **founding administrator**. It has these protections:

- Nobody can demote, suspend, or delete the founding administrator.
- The founding administrator cannot delete their own account.
- No other administrator can reset its password or authenticator.

These rules prevent another person from removing or taking over the administration of the installation. For a lost password or authenticator, see [Recover the founding administrator](#recover-the-founding-administrator).

You manage all other users on the **Administration** page. To let people join without your help, see [Let people join](#let-people-join).

### Find a user

The user directory on the **Administration** page has a search field. You can filter the directory by role or by status. The directory shows users in pages of limited size.

- Expand a user to see the mailboxes that the user owns.
- Look at the user list to see if a user has an authenticator enabled.

### Add a user

1. Open **Administration > Users > Add user**.
2. Enter the details of the new account.
3. If the user must manage the installation, give the user administrator rights.
4. Enter a temporary password.
5. Create the account.

The user must change the temporary password after the first sign-in.

The email address of the account matters for meetings. A meeting organiser on this server can let guests edit a meeting with **Modify event**. A user can edit only when the organiser invited this account email address.

### Change the role of a user

1. Open the action menu of the user.
2. Choose **Promote to administrator** or **Demote to user**.

You cannot change the role of the founding administrator.

### Suspend, activate, or delete a user

A user account has one of these states:

| State | Effect |
|---|---|
| **Active** | The user has normal access. |
| **Suspended** | The user cannot sign in. Awesonix Mail keeps the data of the user. |
| **Waiting for approval** | A person signed up by themselves. The account cannot sign in until you approve it. See [Approve or reject a waiting account](#approve-or-reject-a-waiting-account). |
| **Deletion pending** | The owner asked to delete the account. The data stays for 7 days. The web list shows this state as **Suspended**. The phone app shows **Deletion pending**. |
| **Being deleted** | The purge runs. The account is removed within minutes. |

To suspend a user, choose **Suspend user** in the user table. To give access again, choose **Activate user**.

A suspension takes effect at once. It ends these things for the user:

- the open browser sessions;
- the paired phones, and the open pairing codes;
- the calendar and contact device passwords;
- the public note links.

Activating the user does not bring these back. The user must pair the phones again, create new device passwords, and share the notes again. Mail synchronisation of a suspended account keeps running.

You cannot activate an account that is in the state **Deletion pending**. The server answers: "The owner switched this account off. Only the owner can switch it on again." Only the owner can reactivate it, within 7 days. You can still delete it at once.

> **Warning:** Deleting a user permanently removes the user and all associated data. This data includes mailboxes, sessions, and history.

To delete a user:

1. Choose **Delete user** in the user table.
2. Confirm the deletion.

The deletion starts at once, and it does not wait 7 days. The server suspends the account, ends every access, and starts the purge. The account shows as suspended for a few minutes. Then it is gone. See [What the purge removes](#what-the-purge-removes).

The same delete action rejects an account that waits for approval. It deletes that account at once.

Rules that protect the administration:

- The server always keeps at least one usable administrator. You cannot suspend, demote, or delete the last one. The server answers "This is the last administrator. Make another account an administrator first."
- Other administrators cannot suspend, demote, or delete the founding administrator.
- The founding administrator cannot delete their own account.
- You cannot delete your own account in **Administration**. The server answers that you must use **Settings > Account**. An administrator who is not the founder and not the last administrator can delete their own account there. The owner then confirms with the password and the authenticator, and the data stays for 7 days.

If two administrators suspend, demote or delete each other at the same moment, the server still keeps one usable administrator.

#### What the purge removes

A purge starts when an administrator deletes an account. It also starts 7 days after an owner asked to delete their own account. The server looks for due purges two minutes after it starts, then every hour, and every 5 minutes while a purge is open. A purge can start up to an hour after the 7 days end.

The purge removes every stored item of the account:

- the database records of the account, including settings, rules, tasks, notes, contacts and calendars;
- the mail content that the server stored for the account;
- note attachments, contact photos and the avatar;
- the search entries of the account.

The purge cannot remove these:

- Mail at your mail providers. The purge removes the mailboxes from the server only.
- Phone copies of a phone that never connects to the server again.
- Your own backups of the server. They follow your backup cycle. If you restore a backup, the account comes back, and you must delete it again.
- The bounded debug log, until it rotates.

An object that another account still uses stays. The purge ends only when no mailbox, no mail object, no search change and no user record is left. A purge that stops resumes at the step that did not end.

The audit log keeps the account as a random purge identifier. It keeps no user ID and no digest of the username. A finished purge writes the entry `account_purged`.

The purge of an administrator waits while no other usable administrator exists. Nothing is deleted in that time. The server tries again every 5 minutes.

## Let people join

By default, only administrators create accounts. You can also let people join in these ways:

- You give a person an **invitation code**.
- You send an **email invitation**.
- People **sign up by themselves**. You can approve each new account first.

All three ways are off until you switch them on. Switch them on only after you read the next two sections.

> **Warning:** The default terms of use and privacy policy are templates. No lawyer has reviewed them. Review them, or replace them with your own texts, before you open invitations or self sign-up. See [Review the terms of use and the privacy policy](#review-the-terms-of-use-and-the-privacy-policy).

The **Administration** page holds four panels for this work: **System email**, **Who can get an account**, **Invitations**, and **Terms of use and privacy**. The panels are in that order.

A person who joins gets a normal account. The person chooses a username and a password. An account that you create yourself does not use these steps. It needs no approval and no acceptance of the terms.

### Review the terms of use and the privacy policy

The sign-up page and the invitation page show the terms of use and the privacy policy. A person must tick a box to accept both texts before the account exists. Awesonix Mail stores the accepted version with the account.

The server ships a default text for each document. The texts are in British English. They are templates and not legal advice. No lawyer has reviewed them. Each text starts with a notice to you, the operator.

> **Warning:** Review the default texts before you open sign-up. Add your name and contact details. Check that every statement is true for your server, or replace the text with your own.

The privacy policy has one statement that you must check yourself. It says that the server is not directed to children under 13. Awesonix wrote that line as an assumption. Change it if it is not true for your server.

To replace a text:

1. Open **Administration** and find the **Terms of use and privacy** panel.
2. Edit the text box of the terms of use or of the privacy policy. Use plain text. An empty line starts a new paragraph. Tags and links show as you type them. A text can have up to 100,000 characters.
3. Choose **Save as new version**.

A save adds a new version with the date of today. The earlier versions stay. People who already have an account keep the version that they accepted, and Awesonix Mail does not ask them again. New sign-ups see the new version at once.

**Use the default text** adds the shipped text again as a new version. If you save the same text twice, nothing changes.

A new release can ship a newer default text. The server then stores it, but only for a text that you did not replace. It never overwrites a text that you wrote.

### Set up the system email

Some features need the server to send email. These are email invitations, the email check of a sign-up, the password reset link, and notices about security changes. The **System email** panel sets the sender for this mail.

> **Note:** Without a working sender, the server does not offer email invitations, the email check, or the reset link. Self sign-up then works only with approval.

1. Open **Administration** and find the **System email** panel.
2. For **Sender**, choose **One of my mailboxes**, or choose **SMTP details**.
   - With **One of my mailboxes**, pick one of your own mailboxes. The server uses its outgoing mail settings.
   - With **SMTP details**, enter the SMTP server and the port. Choose the connection security: **TLS from the start** or **STARTTLS**. Then enter the user name, the password, the sender address, and the sender name.
3. For **Server address**, enter the address that people use to reach this server, for example `https://mail.example.com`. Use `http` or `https`, a host name, and an optional port. Do not add a path. Links in system mail point to this address.
4. Choose **Save system email**.
5. Choose **Send test message**. The message goes to your own address unless you enter another one.
6. Open the link in the test message. Be signed in as an administrator when you open it. The link proves that people can reach the server at this address. It works for 30 minutes.

The server stores the SMTP password sealed, like other mail secrets. No page and no route shows it again. Leave the field empty to keep the stored password.

If you change the server address, you must prove it again.

The panel shows the state of the sender:

| State | Meaning |
|---|---|
| No sender is set | Nothing is configured. |
| A sender is set. The server address is not proven yet | Send a test message and open its link. |
| The sender works | The server sends system mail. |
| The sender is failing | Send a test message to check it. |
| The chosen mailbox is not available | The mailbox was removed or suspended, or its owner cannot sign in. Choose another sender. |

How the state changes:

- A failed test message marks the sender as failing.
- Three failed sends in a row mark it as failing too. A refused login counts as three at once. A connection that cannot be made, or a refused sender address, counts as one.
- A refused recipient address or a refused message never counts. A visitor chooses the recipient, so a visitor cannot break your sender.
- One good send ends the failure.

Every change of the state gives an alert to the administrators. See [Alerts](#alerts).

The panel also shows the last failure type, and the mail that the server sent in this hour for each class of mail.

#### Limits on system mail

The server limits system mail, so that nobody can use it to flood a mailbox. Each class has its own limits. A limit that is used up gives the message "Too many system emails were sent" with a retry time.

| Class | For each recipient, each hour | For each recipient domain, each hour | Whole class, each hour | Whole class, each day |
|---|---|---|---|---|
| Administrator mail (test messages, email invitations) | 10 | 50 | 60 | 300 |
| Visitor mail (sign-up check, password reset link) | 3 | 20 | 100 | 600 |
| Security notices | 6 | none | 120 | 600 |

For a visitor, the server does not show a limit that is used up. It gives the normal answer and sends no mail. This way, the answer never tells a visitor which addresses have an account.

> **Note:** Mail from a home server can land in a spam folder. The test message shows you how your provider treats it. Send one to an address at another provider.

Mail to a person who has no account yet uses the source language of the server, which is British English. Mail to the owner of an account uses the language of that account.

### Choose who can get an account

The **Who can get an account** panel has three switches and a limit.

| Setting | Effect |
|---|---|
| **Invitations** | Administrators can create invitation codes and email invitations. Invited people create their own accounts. |
| **Self sign-up** | Anyone who can reach the server can ask for an account on the page `/sign-up`. |
| **Self sign-ups need approval** | An administrator approves each new account before it can sign in. This switch is on by default. |
| **Maximum number of users** | Stops self sign-up when this number of accounts exist. Enter a whole number from 1 to 100000, or leave the field empty for no maximum. |

Rules for the settings:

- You can switch off approval only when a working system email sender exists. Without a sender, the page refuses to save, and it tells you to set one up first.
- If the sender stops working later, new sign-ups wait for approval for now. The page shows a notice. Your saved switches do not change. When the sender works again, the switches apply again.
- The maximum counts every account, including accounts that wait for approval and suspended accounts. It stops only self sign-up. You can still create accounts, and people can still use invitations.

The sign-in page has no link to the sign-up page. Give people the address of the page, for example `https://mail.example.com/sign-up`.

#### After an update from an older version

Older versions stored a registration mode, but they did not enforce it. The update maps the old mode to the switches:

| Old mode | Invitations | Self sign-up |
|---|---|---|
| Disabled | off | off |
| Invitation | on | off |
| Approval | off | off, with a notice |
| Public | off | off, with a notice |

The approval switch is on in every case. The update never switches self sign-up on. For the old modes **Approval** and **Public**, the panel shows a notice. Switch self sign-up on yourself if you want it. Choose **Dismiss notice** to remove the notice.

### Invite a person with a code

1. Switch on **Invitations**.
2. In the **Invitations** panel, set **How to deliver** to **Show a code**.
3. Set **Valid for** to 1 day, 7 days, or 30 days. The default is 30 days.
4. Choose **Create code**.
5. Give the person the code, the link, or the QR code.

The server shows the code only once. Copy it, or share the link or the QR code before you close the dialog. The server keeps only a hash of the code.

A code makes one account. The person opens the link, or opens the page `/invitation` and types the code. Then the person enters an email address, a username and a password, and accepts the terms. The account is active at once.

Sometimes the email address already belongs to an account. With a working sender, the server then mails an "address in use" notice to that address and creates nothing. Without a sender, the page tells the person that the address is in use.

The invitation list shows each invitation with its state:

| State | Meaning |
|---|---|
| Open | The code can still be used. |
| Used | A person made an account. The list shows who. |
| Expired | The validity ended. |
| Revoked | You revoked the code. |
| Closed after wrong entries | Ten rejected entries closed the code. |

To revoke an open code, choose **Revoke** in the list. A revoked code stops working at once. Use the **Show** filter to show one state. The list holds the 200 newest invitations.

A wrong, expired, used, or revoked code always gets the same answer. The page does not say which of these it is. After ten rejected entries under one valid code, the server closes that code. Create a new one in this case.

### Invite a person by email

An email invitation needs a working system email sender.

1. Switch on **Invitations**.
2. In the **Invitations** panel, set **How to deliver** to **Send by email**.
3. Enter the email address of the person, and set **Valid for**.
4. Choose **Send invitation**.

The server mails the same link that a code invitation has. Mail goes in the source language of the server. Opening the link proves that the person owns the address. The address becomes the contact email of the new account, and the person cannot change it. The person chooses the username and the password and accepts the terms.

The list shows the delivery state: **Email waiting**, **Email sent**, or **Email not sent**. **Email sent** means that the mail server accepted the message. It does not prove that the message arrived. To send the mail again, choose **Send again**. This creates a new code, so the old link stops working. The expiry date does not move.

The server refuses an address that already belongs to an account. If a mail budget is used up, no invitation is created.

### Let people sign up by themselves

1. Review the terms of use and the privacy policy. See [Review the terms of use and the privacy policy](#review-the-terms-of-use-and-the-privacy-policy).
2. Set up the system email if you can. See [Set up the system email](#set-up-the-system-email).
3. Switch on **Self sign-up**, and choose if new accounts need approval.
4. Give people the address of the sign-up page.

What a visitor sees depends on the sender:

**With a working sender**, the visitor enters an email address. The page gives the same answer for every address. If the address can be used, the server mails a link that works for 24 hours. The server sends the link three times at most. The link opens a form for the username, the password and the terms. If the address already belongs to an account, the owner gets an "address in use" mail and nothing else happens.

A request that nobody finishes keeps the address for 24 hours. The server then deletes it in an hourly clean-up, so the address is gone about 25 hours after the request at most. After a server stop, the clean-up runs within minutes of the next start.

With approval off, the new account is active at once. With approval on, it waits for you.

**Without a working sender**, the visitor enters the email address, the username and the password in one form. The server cannot check the address. The account always waits for approval.

Rules for all sign-ups:

- The username has 3 to 32 letters, digits, dots, hyphens or underscores. It starts with a letter or a digit.
- The password has 8 to 128 characters.
- The server refuses reserved names, such as `admin`, `root`, `postmaster`, `support` and `info`, and every name that starts with `demo`. This rule also applies to invitations. It does not apply to accounts that you create yourself.
- A taken username is refused with that reason.
- The server stops at the maximum number of users.
- Each sign-up goes into the audit log of the server.

### Approve or reject a waiting account

An account that waits for approval shows the state **Waiting for approval** in the user list. The overview shows how many accounts wait. You can also filter the list for these accounts.

- Choose **Approve** to let the person sign in at once.
- Choose **Reject** to delete the account. The audit log keeps only a digest of the username.

A waiting account has no mailboxes and no data yet, and it has no other actions. The phone app lists waiting accounts and offers **Approve** too. A phone cannot create accounts.

### Protection against abuse

Public pages are open to everyone, so the server limits them:

- **Proof of work.** A sign-up request needs a small calculation from the visitor's browser. It takes about three seconds on an entry-level phone. The server issues a signed challenge. The challenge works once, and it works for 5 minutes.
- **Limits.** Every public page limits requests for each client address and for each target address. The entry points that send mail, and the sign-up without a sender, also have a limit for the whole server. A used-up limit gives the answer "Too many requests".
- **No disclosure.** The pages for forgotten passwords, resets, resending a link and reactivation never tell a visitor if an account exists.
- **One address, few mails.** One email address gets at most three sign-up mails in one hour, whoever asks.
- **Wrong links.** A wrong or used link always gets the same answer. Ten rejected entries under one valid link close it.
- **Page protection.** Every page of the web app refuses to show inside another site. Pages that read a secret from the link also stop browsers from sending the link on, and from keeping a copy.

Per-address limits use the client address. They work well only when the server finds the real address of each visitor. See [Set the trusted proxies](#set-the-trusted-proxies).

### Alerts

Administrators get an alert in the notification centre in these cases:

- **Unusual activity at an entry point.** An entry point had many failures, dropped requests, or lockouts in the last hour. The alert shows the counts. The server writes at most one alert for each entry point and each hour.
- **A change of the sender state.** The sender is now working, failing, lost, not yet proven, or not set. Every change gives one alert.

A purge can wait because no other usable administrator exists. See [What the purge removes](#what-the-purge-removes). The server writes the audit entry `purge_waiting`. The alert that goes with it has no recipient in this case, because no other usable administrator exists.

## Help a user who is locked out

The user list shows if a user has an authenticator enabled. You can reset the password or the authenticator of a user.

A user who forgot the password does not need you. The sign-in page has a link for this. With a working system email sender, the user gets a reset link by email. A user with an authenticator can also use a recovery code. A reset by recovery code takes effect after 24 hours, and the owner can cancel it. See the [user guide](../user-guide/README.md#reset-a-forgotten-password).

If you reset the password of a user, a waiting reset by recovery code stops.

These rules apply to both resets:

- You must confirm each reset explicitly.
- Awesonix Mail keeps an audit record of each reset, with sensitive details removed.
- You cannot see old passwords, authenticator seeds, authenticator codes, or recovery codes.
- You cannot reset your own password or authenticator with these controls.
- You cannot reset the founding administrator.

### Reset a password

> **Warning:** Awesonix Mail shows the temporary password only once. Copy it before you close the dialog.

1. Open the action menu of the user.
2. Choose **Reset password** and confirm.
3. Copy the temporary password and give it to the user in a safe way.

Awesonix Mail creates a strong, random temporary password. It also signs the user out of all browsers. The user must change the password at the next sign-in.

### Reset an authenticator

1. Open the action menu of the user.
2. Choose **Reset authenticator** and confirm.

This reset deletes the encrypted TOTP seed and the stored digests of the recovery codes. It also deletes pending sign-in challenges and signs the user out of all browsers. The user can then set up an authenticator again. The [user guide](../user-guide/README.md) explains how.

### Recover the founding administrator

No administrator can reset the founding administrator from the browser. If the founding administrator loses the password, or the authenticator and all recovery codes, run the recovery command on the server.

> **Warning:** The recovery command gives full access to the founding administrator account. Anyone with shell access to the container host can run it. Protect this access.

1. Open a terminal on the host that runs the Awesonix Mail container. On Synology, connect with SSH.
2. Find the name of the container with `docker ps`. This guide uses `awesonix-mail`.
3. Run the command:

   ```sh
   docker exec awesonix-mail awesonix-mail recover-founder --yes
   ```

   If the authenticator and all recovery codes are also lost, add `--reset-authenticator`.
4. Copy the temporary password from the output. The command shows it only once.
5. Sign in with the username of the founding administrator and the temporary password. Awesonix Mail then asks for a new password.
6. If you reset the authenticator, set up a new one. The [user guide](../user-guide/README.md) explains how.

The command signs out all sessions of the founding administrator. It also clears the failed sign-in attempts for the username and the email address. It writes an entry to the security audit, and the founding administrator gets a security notification. Without `--yes`, the command only explains what it would do and changes nothing.

Keep the password and the recovery codes in a password manager. Consider a second administrator account for daily administration.

## Approve phone access

The owner of an account approves a phone from **Settings > Account > Device access**. The owner must be signed in. Do not give an account password or a provider password to pair a phone. For the pairing steps, see [Connect your phone](../installation/6-phone.md).

The owner chooses one of these access profiles when creating the pairing code:

| Access profile | What the phone can do |
|---|---|
| **Full mobile access** | Use Mail, Contacts, Calendar, Tasks, account, and notification features. Each feature is controlled by its own capability. |
| **Read-only mobile access** | Use the same features, but without permission to make changes. |

Administrator diagnostics on the phone are a separate option. This option is off by default. It works only if the owner is an administrator and the phone has **Full mobile access**.

To pair a phone:

1. Open **Settings > Account > Device access**.
2. Choose the access profile and, if needed, the administration option.
3. Check the server address for the phone.
4. Select **Create pairing code**.
5. Scan the QR code or type the code in the app. The code works once and only for a short time.

If you revoke a phone, the phone cannot reach the server again. After the phone reconnects, the app deletes its protected data.

## Manage mailboxes

### View all mailboxes

**Administration > Mailboxes** lists every mailbox in the installation. You can search by mailbox or by owner. You can filter by state: attention, healthy, synchronising, or paused.

Each row shows this information:

- The owner of the mailbox
- The synchronisation health
- The latest activity
- The number of local messages
- The safety mode
- The incoming server endpoint
- The download mode

The **Administration** page gives you health and pause controls for the whole installation. It does not give routine access to the credentials or mail of other users.

### Pause or resume a mailbox

- Choose **Pause sync** to stop automatic monitoring and sending. The pause stays in effect after a restart. Awesonix Mail keeps the local history.
- Choose **Resume sync** to start monitoring and sending again.

### What the owner of a mailbox manages

The owner manages these items under **Settings > Account > Mailboxes**:

- Credentials
- Provider endpoints
- Folder mappings
- Connection tests
- Removal of the connection

Removing a connection needs confirmation. It does not change the mail at the provider. Awesonix Mail keeps the local history that it downloaded.

### Add a mailbox with a provider preset

When you add a mailbox, you can choose from 19 preset providers. A preset fills in the host, port, TLS mode, and credential type. Manual setup is always available.

Some providers require an app password. The provider list tells you how to get one. For the full steps, see [Connect your mailbox](../installation/5-mailbox.md).

### Choose the safety mode

| Safety mode | Effect |
|---|---|
| **Mirror-only** | The default for new mailboxes. The backend allows read-only access. No flags, moves, deletions, or sends are possible. |
| **Interactive** | Full read and write access to the provider. |

> **Warning:** Interactive mode can change the mail at the provider.

A mirror-only mailbox cannot send meeting invitations or answers. Awesonix Mail also does not move meeting mail out of its Sent folder or Inbox.

An interactive mailbox can return to mirror-only. The switch stops new changes at once; changes already started finish. Blocked changes wait and continue when the mailbox is interactive again. A message that was already delivered is never sent twice.

To make a mailbox interactive:

1. The owner of the mailbox reads the warning about changes at the provider.
2. The owner changes the mailbox to **Interactive**.

Awesonix Mail records this change in the audit log.

### Check the health of a mailbox

Active mailboxes synchronise automatically over IMAP. Each pass downloads a limited batch, with the newest messages first.

**Mailbox health** shows the current state. It also shows the number of messages that are stored locally. If a mailbox is suspended, no more automatic passes run. Messages that are already imported stay in local storage.

### Fix a stalled mailbox

Open **Sync actions** and choose one of these actions:

| Action | Use it to |
|---|---|
| **Request observation** | Queue a fresh check of the mailbox. |
| **Reconnect** | Replace a provider session that is stalled. |

These actions add synchronisation work for the owner of the mailbox. They do not bypass these safety rules:

- A suspended mailbox
- An authentication failure
- The wait time between retries
- The safety rules of the provider

### Set the attachment limit

The attachment limit is the total size of all attachments in one draft.

1. Set `AWESONIX_MAIL_ATTACHMENT_LIMIT_MIB` to a value from 1 through 100.
2. Start the Awesonix Mail core. The core reads the value only at startup.

The default is 20 MiB. Users see the active limit in the compose workspace.

### Mail that disappears at the provider

Awesonix Mail has no setting for administrators or users to change this behaviour.

- If reconciliation confirms that a message is gone at the provider, Awesonix Mail removes it at once. This includes the message, its conversation, and its search data.
- Content that no message uses any more is removed after a fixed 24-hour safety window. A final reference check runs first.
- To keep mail independent of the provider, users must create their own local folders.

## Manage storage and search

### Where Awesonix Mail stores mail

Awesonix Mail stores the raw RFC 5322/MIME objects under `AWESONIX_MAIL_CONTENT_PATH`. Each object is content-addressed. In the Docker image, the default path is `/srv/mail/objects`.

Synchronisation works like this:

- Each mailbox progresses independently.
- Checkpoints survive a restart.
- Awesonix Mail refreshes the remote flags in rotating windows of limited size.
- After a provider failure, Awesonix Mail waits longer before each retry.
- If the UIDVALIDITY of a folder changes, Awesonix Mail creates a new active generation of the folder. It does not show the old generations.

### Quarantine of damaged content

Awesonix Mail counts repeated failures for the same local message. When the count reaches the limit, it quarantines that content. Other synchronisation work continues.

These problems do not count towards the limit and do not reset it:

- Connectivity problems
- An unavailable provider
- Throttling by the provider
- Authentication or authorisation failures
- Cancellation
- Cursor recovery

Awesonix Mail quarantines raw content at once if its identity or size is wrong. It never deletes the last known-good local message before it validates a replacement.

To change the limit:

1. Open **Settings > Administration > Synchronisation > Tuning**.
2. Set **Content failures before quarantine** to a value from 2 through 20. The default is 5.

### Rebuild the search index

The search index is stored in `/srv/mail/search` by default. The index is disposable, because Awesonix Mail can rebuild it. A rebuild uses the metadata and body content in MariaDB. A rebuild runs at startup or when you start it in the browser.

If the index is corrupt, Awesonix Mail quarantines it and replaces it automatically. The raw mail and the database stay the source of truth.

**Settings > Diagnostics > Search index** shows the header and cached-body coverage of each mailbox. You can rebuild the index for one mailbox at a time:

- The rebuild continues safely after a restart.
- The current index stays active while the rebuild runs.
- A rebuild never clears another mailbox.

### Set cache quotas

**Settings > Administration > Storage** shows the physical storage capacity. It also lets you manage the cache of each user.

One default quota applies to each user. It limits the total cached remote content of all mailboxes of that user. A value of zero means unlimited.

You can give one user a different quota. This exception records these details:

- A reason, which is required
- The approving administrator
- The creation time
- An optional review date

To remove the exception, return the user to the global default.

The user table shows the cached bytes, the message count, and the effective quota of each user. It also shows the utilisation and a breakdown for each mailbox.

### Clean the cache of a user

Choose **Clean user cache** to create reviewed cleanup jobs for the mailboxes of that user. The jobs remove only eligible content.

- The preview and the progress show counts and the bytes that the cleanup can free. They do not show message content.
- Cleanup keeps the headers, the flags, the folder placement, and the remote mail.
- Cleanup deletes a content-addressed object only after its last reference is gone.

### Notes usage and limits

The user table on **Settings > Administration > Storage** has a **Notes** column. It shows the note storage of each user against the storage limit, and the number of notes of that user. The summary above the table shows the total note storage and the total number of notes of the installation.

Note usage counts the stored attachments and the document bytes of each note. Awesonix Mail charges the usage to the owner of the page. When a writer adds a note or an image to a shared page, the usage counts for the page owner, not for the writer. Merge bases and share links do not count.

The **Notes limits** card on the same page sets the limits:

- The storage per user. The default is 100 MiB. The range is 10 MiB to 100 GiB.
- The number of notes per user. The default is 10,000. The range is 100 to 1,000,000.
- The size of one attachment. The default is 20 MiB. The range is 1 MiB to 200 MiB.

A lower limit never deletes content. When a user reaches a limit, Awesonix Mail refuses the next write and shows the limit to the user. A user over a limit can still read and delete notes. Two administrators cannot overwrite each other: the card refuses a save when the limits changed since the page loaded. Reload and try again.

Private notes count with their encrypted size. Their bodies and images are encrypted with the installation key, so a database backup without `/srv/secrets` cannot show them. The administration pages show usage numbers only, never note content.

The settings export of a user carries at most 256 MiB of images in total. A user with more note and contact images than that cannot export settings until some images are removed.

Choose **Recount usage** on the card when the usage looks wrong, for example after a restore. Awesonix Mail recounts the usage of every user from the stored notes and attachments and reports how many users it corrected.

## Set remote retention

Remote retention moves old messages to Bin at the provider. **Settings > Administration > Retention** has one global period for current and future mailboxes.

The period options are 3, 5, 10, 11, 15, or 20 calendar years, or **Never**. New installations start with **Never**.

> **Warning:** Awesonix Mail enforces any period other than **Never** automatically. When you save such a period, the affected mailboxes become due at once.

### Set the global period

1. Open **Settings > Administration > Retention**.
2. Choose and save the global period.

**Preview run** is optional. It shows the counts of eligible, exempt, and blocked messages. You can start a run immediately from the preview.

A change to the global period does these things:

- It updates every mailbox that uses the global period.
- It keeps the mailbox exceptions.
- It cancels the active runs of the affected mailboxes between messages.

After that, the worker checks each enabled mailbox about once a day. It moves eligible messages to Bin. To stop enforcement, choose **Never**.

### Set an exception for one mailbox

A mailbox exception requires a reason. It records the approving administrator and the creation time. It can also have a review date. The exception stays when the global period changes later.

When you save a finite period for an exception, the mailbox becomes due at once. Choose **Never** to stop enforcement for that mailbox. To remove the exception, choose **Use global**.

### Which messages a run moves

- Awesonix Mail uses the received date and the current state of each message.
- Unread and flagged messages are exempt. A later run checks them again if their state changes.
- Mirror-only mailboxes are blocked.
- Mailboxes without a mapped Bin folder are blocked.

### How a run works

- A run moves messages in a fixed order, with the oldest first.
- A run limits its speed and stores each move durably.
- A run uses the same Bin operation as other moves. It never deletes messages permanently.
- A run continues after a restart.
- You can cancel a run between messages.
- A run keeps its progress and audit records, with sensitive details removed.

Each provider must be qualified separately before you use retention against real accounts. If retention does not progress, see the [troubleshooting guide](../troubleshooting/README.md).

## Keep rule history and limit rules

Versions 0.118.0 to 0.119.1 change how the server handles mail rules. This section tells you what to do before the upgrade, what the server removes, how to check it, and what limits apply.

Users find the matching screens in the [user guide](../user-guide/README.md#sort-mail-with-rules). The release notes in `CHANGELOG.md`, next to the `docs` folder of the release, hold the full detail of each version.

### Before you upgrade

1. Make a database backup. Follow the [operations guide](../operations/README.md). Version 0.119.1 deletes old rule history permanently. A restore of the backup is the only way to get it back.
2. Update the server, the web app and the phone app together. The rule list and the phone configuration changed their version, and an older phone app refuses them. Before version 1.0.0 the product keeps no compatibility layer for older apps.
3. Start the new version. It applies the migrations 206 to 209 when it starts.

| Migration | Version | What it adds | What the down step loses |
|---|---|---|---|
| 206 `apply_jobs` | 0.118.0 | The tables for the background jobs that apply a rule to the inbox. | Every stored job, its progress, counts and receipts, and the list of mails that wait for a body. Mail that a job moved stays where it is. |
| 207 `rule_activity` | 0.119.0 | The last-matched date of each rule, and the table that tracks one-time maintenance. | The last-matched dates and the progress of the one-time job. The job runs again at the next start of an upgraded server. |
| 208 `arrival_prune_index` | 0.119.1 | One index that makes the removal of old records fast. | Nothing. Rows that the removal deleted do not come back. |
| 209 `arrival_limits` | 0.119.1 | Two counters for the retry limit and the body wait limit. | The two counters. A mail that waits or retries starts counting again. |

None of the down steps changes a rule, a mail or the rule history that is left.

To go back to version 0.117.0, choose one of two ways:

- Restore the backup.
- Run `migrate down-one` once for each migration, from 209 down to 206. The command is the one in [Go back to version 0.116](#go-back-to-version-0116). The schema of 0.117.0 is 205.

Pre-1.0 versions do not support a database downgrade. Nobody has rehearsed these steps on a real server.

After the update, the first start of version 0.119.0 or later runs a one-time background job that fills the last-matched date of each rule from the stored history. It runs in small batches and continues after a restart. Nothing is removed until this job has finished.

### What the server removes

The server keeps rule history for 7 days. The users see 7 days. The server removes data older than 8 days, so the eighth day is a margin that nobody sees.

| Removed when older than 8 days | Kept |
|---|---|
| Every history row of a rule, whatever its outcome. | Failed, pending, claimed and quarantined incoming-mail records. |
| Completed incoming-mail records, with their action receipts. | Records that are still needed to find a mail again after a restart. |
| Finished, superseded and stopped apply jobs, with their receipts and waiting rows. | Open apply jobs, the rules, and the last-matched date of every rule. |
| The copy of the rule list inside a completed incoming-mail record. The first run clears the copies that exist already. | The receipts of explicit runs of a rule. |

The server does the work once an hour. It works in small batches with a short pause after each batch, so the mail work does not slow down. The first run starts 2 minutes after the server starts.

**The first runs remove all the old history that exists before the update. They take many minutes when the history is large.** On a test installation with about 15,000 old history rows, the first run took about 6 seconds. The removal is permanent.

A mail is never handled twice because its record was removed. The server skips every mail below the stored position of its folder.

An explicit **Run now** decides from the rules and the mail, not from the history. A mail that still matches and sits in the inbox therefore moves again.

### Check the removal

Each run writes two log lines, one before it deletes and one after. Read them with `docker logs awesonix-mail`.

```text
retention-dry-run history=<n> arrivals=<n> effects=<n> jobs=<n> receipts=<n>
retention-removed history=<n> arrivals=<n> effects=<n> jobs=<n> receipts=<n>
```

Compare the two lines of one run by hand. Each number in `retention-removed` must equal the same number in `retention-dry-run`. The first line says what the run plans to delete, and the second line says what it deleted.

If the first line says `retention: waiting for the rule activity backfill`, the one-time job of 0.119.0 has not finished. The server removes nothing yet. It tries again in an hour.

The same counts and the cut-off are stored in the row `history-retention` of the table `local_mail_maintenance_markers`, in the column `progress`. Read the row with:

```sh
docker exec -it <mariadb-container> mariadb -u root -p awesonix_mail -e "SELECT marker_key, state, progress, updated_at FROM local_mail_maintenance_markers;"
```

The state of `history-retention` is `running` while a run is open and `done` after it.

If you stop or restart the server during a run, the run is cancelled and the state stays `running` until the next run. A statement that was already running on the database still finishes. A count that you read right after a stop can therefore lag by one batch.

The next run writes a new `retention-dry-run` line for the rest only. To check a cancelled run, add the `retention-removed` counts of the runs together. Compare the sum with the first dry run.

### Limits of the rule engine

These limits keep one rule or one mail from blocking the others. Each one writes a log line with identifiers and counts only, never an address, a subject or a body.

| Situation | What the server does | Log line |
|---|---|---|
| A rule action keeps failing. | It tries 10 times, after 5, 10, 20, 40, 80, 160, 320, 640 and 900 seconds. The tenth failure records `failed` with `retry-limit` in the rule history, and the engine goes on with the next rule. | `rule-limit-reached arrival=<id> rule=<id> position=<n> reason=retry-limit attempts=<n> account=<id>` |
| The body of a mail does not download. | After 24 hours the rule that needs the body records `failed` with `body-wait-limit`. Later rules that need the body fail at once. Rules that need no body run as usual. | `rule-limit-reached ... reason=body-wait-limit ...`, once for each mail |
| Another worker takes over a mail while the engine works on it. | The engine holds a mail for 60 seconds and extends the hold. When it loses the mail, it stops. | `rule-claim-lost arrival=<id> position=<n> account=<id>` |
| An owner has more than 1000 rules. | The engine uses the first 1000 rules by position and never fails on the count. | `rule-count-over-limit owner=<id> count=<n>`, once for each owner and process |

The web and the phone history show these outcomes, for example "The action kept failing, so the rule gave up after 10 tries."

A rule whose conditions did not hold for a mail leaves no history row any more. A rule that acts, is skipped, is blocked or fails still does. On the test machine, the engine sorts a mail through 200 enabled rules in well under a second.

### The limit of 1000 rules

Every way to create a rule refuses rule 1001. This covers the web editor and its duplicate, the filter offer, **Create rule** from a mail, the phone app and a settings restore. Switched-off rules count, and deleted rules do not. Users see "You can have at most 1000 rules. Delete a rule before adding another."

A settings restore that would give a user more than 1000 rules is refused as a whole. It writes nothing.

Data from earlier versions can hold more than 1000 rules. Nothing fails in that case. Ask the owner to delete rules until the count is below the limit. Look for the log line `rule-count-over-limit` to find the owner.

### Mirror-only mailboxes and blocked rules

A mirror-only mailbox may read mail but never moves it. A rule can match a mail in such a mailbox and still not act. The Rules page shows that rule as blocked, with a lock and "Blocked: mailbox is read-only", and not as failing. The rule history says "The mailbox is read-only, so the rule could not act." This is expected on an installation where Awesonix Mail runs next to another mail client on the same accounts. To let rules act, switch the mailbox to interactive mode. See [Choose the safety mode](#choose-the-safety-mode).

History rows from before 0.119.1 do not carry the reason. The Rules page still counts them as blocked. It says "Blocked: mailbox is read-only" for them only when every mailbox of the owner is mirror-only. Otherwise it says "Blocked: the mailbox does not allow this action".

## Use diagnostics

### The Overview page

**Settings > Diagnostics > Overview** shows the state of the whole installation. The summary shows these items:

- The database schema
- The worker leadership
- Ready and delayed mailboxes
- Durable operations
- Content acquisition
- Wake pressure

Below the summary is a mailbox directory with a search field. Mailboxes that need attention come first. Each mailbox shows its owner, its state, and its progress. The directory also shows pending and uncertain work, and the time of the latest state.

### Read mailbox progress

Mailbox progress has three separate readings:

| Reading | Meaning |
|---|---|
| **Convergence** | Shows if the current synchronisation generation is complete. The generation is a watermark, not a counter of messages. |
| **Historical folders** | Shows the completed membership scans against the current folders that Awesonix Mail found. |
| **Cached messages** | Shows the current messages that are available locally against the current provider observations. |

Messages that are gone at the provider are not part of the count of discovered messages. Messages that are marked as deleted are also not part of it.

**Pending content** can go up and down during a healthy first synchronisation. Each new page of historical messages creates another batch to download.

### Recover a stalled mailbox

Each mailbox has administrator-only **Recovery actions**:

- **Request observation** asks for a durable new check of the mailbox.
- **Reconnect** replaces the provider session.

Both actions record the owner of the mailbox. Both actions pass the same ownership and suspension checks as the recovery actions of the owner. Your administrator rights do not bypass the safety rules of synchronisation.

To rebuild the search index, use the **Search index** page. Offline restore and offline index recovery are operator commands. They are not routine browser actions.

### How uncertain operations recover

Sometimes Awesonix Mail does not know if a message operation completed. It then checks the source and the destination before it does anything else. It does not repeat the change at the provider. This recovery runs without your help.

- These checks get a longer time limit at the provider than a new interactive command.
- After a temporary failure, the check is retried durably.
- If convergence is already pending, **Request observation** joins the pending work. It does not add to the backlog.
- If the provider session itself is stalled, use **Reconnect**.

### The Search index page

**Settings > Diagnostics > Search index** shows all mailboxes of the installation. The summary shows the header coverage and the cached-body coverage separately.

The mailbox directory has a search field and shows mailboxes in pages. For each mailbox, it shows the owner, any incomplete index, any active rebuild, and the latest update.

- By default, the page shows incomplete or rebuilding mailboxes first.
- You can switch the view to all, rebuilding, or complete mailboxes.
- Rebuild and cancel work on one mailbox at a time.
- Recent activity shows the owner of each mailbox.

### Test notification delivery

The **Notification delivery test** card is on **Settings > Diagnostics > Overview**. It sends a test item to you only, through the real notification queue. It then shows the counts for each channel and state.

Use this test before you change the configuration. It shows if a provider is disabled or missing, or if the queue is under pressure. The test never shows the items, endpoints, tokens, or provider responses of other users.

### Diagnostic APIs

The browser uses the administrator-only `GET /api/admin/sync/diagnostics` contract. The `GET /api/sync/diagnostics` contract is limited to the data of the owner. It is for personal use and for diagnostic tools.

Neither contract exposes any of these items:

- Provider credentials
- Message subjects, senders, recipients, bodies, or attachments
- Raw provider errors
- Storage paths or content keys

## Protect and recover data

Database backup and restore belong to the MariaDB service, which you manage separately. Coordinate each database recovery generation with the matching `/srv/secrets` and `/srv/mail` data. Check it with the [operations guide](../operations/README.md). Note images live next to the contact photos on the content mount, and private notes open only with the installation key. Restore the database, the content mount, and the key together.

> **Warning:** Do not delete an orphaned content object only because the live database does not refer to it. It can belong to retained deletion history or to a recovery lineage.

The content-integrity diagnostics separate damaged objects that are in use from orphaned objects. Before you propose to delete anything, do these steps:

1. Find out where the orphaned object came from.
2. Make a verified recovery copy.

Cadence findings do not include work that provider failures block. If warnings repeat, do not delete queue rows or restart again and again. Instead, check these items:

- The reported work kind
- The due state
- The authentication and retry state
- The redacted logs

## Upgrade to version 0.117 and go back

Version 0.117.0 adds registration, invitations, password reset by email, and account deletion. Read this section before you upgrade a server that other people can reach.

### Upgrade

1. Make a database backup. Follow the [operations guide](../operations/README.md).
2. Start the new version. It applies the migrations 196 to 205 when it starts.
3. Open **Administration**. Check the registration switches. Self sign-up is off after the update. See [After an update from an older version](#after-an-update-from-an-older-version).
4. Set up the system email, enter the server address, and send a test message. See [Set up the system email](#set-up-the-system-email).
5. Review or replace the default terms of use and privacy policy before you open sign-up. See [Review the terms of use and the privacy policy](#review-the-terms-of-use-and-the-privacy-policy).
6. Check `AWESONIX_MAIL_TRUSTED_PROXIES`. See [Set the trusted proxies](#set-the-trusted-proxies).
7. Update the phone apps. Older apps keep working. They show the new account states as suspended, and they treat a stopped account as an unpaired phone.

The older route that accepted invitations is removed. The new invitation page replaces it.

### Go back to version 0.116

The default way back is to restore the backup that you made before the upgrade. Follow [Restore your data](../operations/README.md#restore-your-data). You lose all data that was written after the backup. An older image alone does not start, because the schema is newer.

> **Warning:** Do not run the down steps against the only copy of your data. Pre-1.0 versions do not support a database downgrade. Nobody has rehearsed the down steps on a real server.

The other way is to run `migrate down-one` from the new image once for each migration, from 205 down to 195. Schema 195 is what 0.116.x expects. Make a dump of the current database first. The [operations guide](../operations/README.md) describes the command for an earlier version. Each down step drops what its migration added:

| Migration | What the down step loses |
|---|---|
| 205 | The preset hints of the AI connections. |
| 204 | The purge records, the object keys of a running purge, and the purge IDs in the audit log. |
| 203 | The time of every delete request, and the reasons that phones show. |
| 202 | Waiting password resets, and the password version. |
| 201 | Every terms text that an administrator wrote, and every record of an accepted version. |
| 200 | The counters of the last hour. |
| 199 | The account holds, the open sign-up requests, and the mail tokens. |
| 198 | The code invitations. |
| 197 | The system email sender, the address proof, and the mail counters. |
| 196 | The finer switch state, the user maximum, and the notice. The old `mode` column stays, so the older version reads the projection of your switches. |

What the older version does with the data:

- An account that waited for approval, was deleted by its owner, or was in a purge stays **Suspended**. The older version refuses its sign-in, its second-factor step, and every password check. Revoked phones and credentials stay revoked.
- Do not activate such an account in the older version. Nothing purges an account that its owner deleted, because the deletion date is gone. Leave it suspended, or restore the backup.
- The older version refuses the invitations that you revoked, that the server closed, and that expired.
- The older version accepts an open email invitation without your switches. It also ignores the user maximum and the new username rules for that invitation.
- The older version does not know that an account waits for deletion. Mail synchronisation and AI briefings of such an account can run again. Nobody can read the results.
- Exports from 0.117 carry new sections. An older importer ignores them.

If you go back and later go forward again, the server corrects accounts that an administrator activated in the older version before public pages open. Due purges then run. The 7 days do not pause. A password reset by recovery code that became due while the server was off gets a new 24 hours and a new notice.

## Security

| Area | Protection |
|---|---|
| Session cookies | The cookies are HttpOnly and SameSite=Lax, with Path=/api. The browser storage holds no session data. |
| CSRF protection | Requests that change state need a token header that matches a readable cookie. |
| Sign-in throttling | Awesonix Mail allows 5 failed attempts per identifier in each 15-minute window. It also throttles by IP address. |
| Public pages | The sign-up, invitation, password reset and reactivation pages limit requests for each client address and for each target. Sign-up needs a work proof from the browser. No answer shows if an account exists. See [Protection against abuse](#protection-against-abuse). |
| Client address | Sign-in throttling, audit records, the second-factor check, and the limits of public note links use one client address rule. Behind a trusted reverse proxy, Awesonix Mail uses the rightmost `X-Forwarded-For` entry that is not a trusted proxy. |
| Provider credentials | Awesonix Mail encrypts them at rest with AES-256-GCM. The master key is at `AWESONIX_MAIL_MASTER_KEY_PATH`. |
| Message display | Awesonix Mail sanitises the HTML and shows it in an isolated, sandboxed frame. Remote images are blocked by default. |

Each user manages their own lists of trusted senders and trusted domains under **Settings > Account > Privacy**.

### Set the trusted proxies

`AWESONIX_MAIL_TRUSTED_PROXIES` names the reverse proxies whose `X-Forwarded-For` entries count. The value is a comma-separated list of IP addresses or CIDR networks.

1. Keep the value empty for the default: loopback, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`, `169.254.0.0/16`, and `fe80::/10`.
2. To trust only your proxy, set its address or network, for example `172.18.0.0/16`.
3. To trust no proxy, set `none`.
4. Start the Awesonix Mail core. The core reads the value only at startup. An invalid value stops the startup with an error.

With the default, a device in a private network can choose the address that Awesonix Mail counts for it. Narrow the value if you do not trust every device in your private networks.

Version 0.117.0 uses this address for the limits of the public sign-up, invitation, password reset and reactivation pages. Set the value to match your set-up:

- If a reverse proxy is in front of the server, set the value to the address or network of that proxy only.
- If no reverse proxy is in front of the server, set the value to `none`.
- Do not keep the default when people reach the container through Docker port mapping without a proxy. Every visitor then comes from the address of the Docker gateway, and the default trusts that address.

With a wrong value, the limits per address mean little. All visitors can share one address entry. A visitor can also send a forged `X-Forwarded-For` header, so that new visitors must wait. A visitor who already has an entry keeps working. A valid invitation code, sign-up link or reset link is never refused for this reason. The [deployment guide](../deployment/README.md#client-address-behind-a-proxy) describes the rule in full.

Administrators have no routine access to provider secrets or message content. This guide will describe such access only after an explicit, audited product policy is approved.

## Move settings to another installation

Each user can export and import their own settings under **Settings > Account > Security**. The export is an encrypted bundle.

To export or import settings:

1. Open **Settings > Account > Security**.
2. Confirm your current password.
3. Enter a separate backup passphrase of at least 12 characters.
4. Start the export or the import.

Both actions also use the session and CSRF protection.

### What the bundle includes

- Mailboxes and their credentials
- Identities and rules
- Interface, navigation, and notification preferences
- Tasks and boards
- Note sections, pages, notes, images, and the private-notes lock time; private notes are decrypted for the export and encrypted again on import
- AI provider settings (including each connection's context window and answer limit) and AI mailbox settings
- Vigil behaviour, briefing policies, and explicit memories
- Calendar and contact configuration
- Local-only mail, and active drafts with their attachments
- The avatar of the user and the photos of contacts that the user owns
- Portable defaults of the founding administrator

### What the bundle excludes

- Login hashes, TOTP data, and recovery material
- Sessions and audits
- DAV and companion credentials
- Notification endpoints
- The notes PIN, unlock sessions, page members, and public note links
- Installation keys
- Database and service configuration
- Downloaded provider mail and provider projections
- UI and Vigil state that is local to a device
- Generated briefings
- AI conversations, history, jobs, and suggestions
- Operational maintenance state

The architecture documentation has the authoritative list of included and excluded items.

### How import works

- Import changes the owner of the data to the destination user.
- Import encrypts the secrets again for the destination installation. You can repeat an import safely.
- Import is transactional and only merges. It adds or updates the sections in the bundle. Other sections stay unchanged.
- If an identifier collides, the import fails and changes nothing.
- Mail and AI provider credentials are decrypted only inside the trusted application process. The destination vault encrypts them again at once.
- A bundle declares its required features. An older version cannot silently drop a newer AI section.
- Settings that depend on folders keep the remote folder names. They link again after the folders of the destination synchronise.

Import suspends every imported mailbox, whatever its state at export. Before the owner or an administrator resumes provider access, check these items:

- The configuration
- The AI settings
- The provider endpoints
- The folder mappings
- The destinations of filters

If an import is rejected, see the [troubleshooting guide](../troubleshooting/README.md).

## Contacts capacity and recovery

### Contact photos

Contact photos are stored by content address under `/srv/mail/contact-photos`. This folder is inside the mail storage volume. The full recovery workflow covers this volume.

- Upload accepts only JPEG or PNG files of limited size.
- Awesonix Mail stores each photo as a PNG without metadata.
- If storage is full, the photo operation fails. The current photo of the contact stays unchanged.
- Photos that no contact uses are removed only after a safety interval and a final reference check.

### Contact search

Contact search uses a MariaDB index that Awesonix Mail can rebuild. Users can rebuild the index for their own contacts from Contacts maintenance. The status of the rebuild job stays available after a restart.

Normal database tables hold the authoritative data:

- Address books and contacts
- Labels and source references
- Merge redirects
- Calendar links

### Tested capacity

Awesonix Mail was tested with 25,000 contacts, 100 calendars, and 100,000 events on a disposable installation. This is a tested capacity point, not a promise of unlimited size. Before you go beyond it, monitor these items on your own hardware:

- Database latency
- Free storage
- Rebuild duration
