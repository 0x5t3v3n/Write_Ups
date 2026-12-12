# TryHackMe AoC 2026 Day 1: Who's Home?

**Room:** `useraccounts-aoc2026` | **Date:** 12/12/2026 | **Tools:** Local Users and Groups, Event Viewer

![Room intro](images/01_room_intro.png)

## Overview

This room covers operating systems and user accounts. Using **Local Users and Groups** and **Event Viewer**, the goal is to review accounts, account creations, and logins, spot the suspicious account, and disable it.

No AttackBox or VM is needed. Click **View Site**, then **Power On**.

## Background

Hardware can't do anything on its own. The operating system is the software between me and the hardware. The workstation in this room (McSkidy's) runs **ElfOS**, which is pretty much Windows. ElfOS keeps a list of all the users that are supposed to be on it, so a user that isn't on that list is the suspicious account.

### User accounts

A user account is like an ID badge for a computer. The username says who you are, and the password makes sure it's really you logging in.

Everyone in Wareville is away on a fake holiday, but their users still have accounts on the workstation. So if any of those users are online, the account is being used by the bad guy.

### Account types

There are two types of accounts:

- **Standard users** can log in, use apps like a web browser, and manage their own files (for example, creating a text file of notes). They can't change the computer's hardware or settings, change things like access controls, or create or remove users.
- **Administrators** can do what standard users can't. They can use apps, install or remove apps, create new users, and change or disable them.

What decides the account type at creation is **groups**. Windows always puts accounts into groups: the `Users` group and the `Administrators` group.

### Built-in accounts

Windows comes with two built-in accounts, `Administrator` and `Guest`, which exist on every machine.

- `Administrator` is meant for setup and recovery.
- `Guest` is for occasional users.

Both are usually unused or disabled, so if you see them in use, it's suspicious. If an admin sees an account that's suspicious or malicious, they should disable it.

### The two tools

**Local Users and Groups** shows every account on the machine. Click **Users** to see the list. Right-click an account and choose **Properties** to see three tabs:

- **General:** the account details, plus an **Account is disabled** checkbox, which disables an account without fully deleting it.
- **Member Of:** which groups the account belongs to. For example, McSkidy's account is in the `Users` group, which is just a standard user.
- **Profile**

**Event Viewer** is basically the machine's diary. Windows records all important events as they happen, and each event has an Event ID. Here, go to **Event Viewer → Windows Logs → Security**. Two Event IDs matter for this room:

- **4720:** a user account was created
- **4624:** an account successfully logged in

With these two tools, you can find out which accounts have access to things, when an account was created, and the last time it logged in.

## Walkthrough

### Step 1: Who has access?

**Local Users and Groups → Users** shows all the accounts on the machine.

![Users list](images/02_users_list.png)

### Step 2: Who are the admins?

Open the **Groups** folder, then double-click **Administrators**.

![Groups folder](images/03_groups_folder.png)

Four users are in the Administrators group:

- Administrator
- betti_user
- McSkidy_Admin
- vihari

![Administrators members](images/04_administrators_members.png)

### Step 3: Who's new?

Open **Event Viewer**, click **Filter Current Log**, and enter `4720`. This filters the log to only show accounts being created. Click each event to see in the details who created which account.

First: `vihari` created the new account `buzz`.

![4720: vihari created buzz](images/05_4720_vihari_buzz.png)

Second: `Administrator` created `betti_user`.

![4720: Administrator created betti_user](images/06_4720_administrator_betti_user.png)

Third: `vihari` created `holly`.

![4720: vihari created holly](images/07_4720_vihari_holly.png)

So `vihari` made two accounts (`buzz` and `holly`), and `Administrator` made `betti_user`.

### Step 4: Who was active last night?

Click **Filter Current Log** again and change the Event ID to `4624`.

Wareville emptied at **18:00 on 30 Nov**, and McSkidy logged in at **08:00 on 1 Dec**, so any login between those times happened last night. The lab shows dates as day/month, so `01/12/2026` is 1 December 2026, not 12 January.

![4624 logins around the 18:00 cutoff](images/08_4624_logins.png)

| Time | Account | Logon |
|---|---|---|
| 30/11 09:58 | `vihari` | Local (before the town emptied) |
| 30/11 22:15 | `vihari` | Remote |
| 01/12 02:00 | `svc_backup` | Service |
| 01/12 03:12 | `betti_user` | Remote |
| 01/12 08:00 | `McSkidy_Admin` | Local |

### Step 5: Check the alibis

Every account noted in steps 3 and 4 is a suspect. Open the **Notice Board** and **Mail** on the desktop and look for a good reason for each suspect to be there. If a suspect has a good reason, they're innocent. The one with no explanation at all is the unwanted guest.

![Notice board](images/09_notice_board.png)

- The notice board welcomes the new intern, Buzz.
- The notice board says backups run every night at 2am, which explains the `svc_backup` login.

![Mail about Vihari](images/10_mail_vihari_remote.png)

- This message says Vihari will be logging in remotely over the holidays, so Vihari's logins are legit.

![Mail from Holly](images/11_mail_holly_away.png)

- Holly's message says there should be absolutely no logins for her until 2 Jan.

Based on all the info, the suspicious account is **`betti_user`**. `svc_backup` and `vihari` have legit reasons to have logged in between 30/11 and 01/12, and nothing on the notice board or in the emails gives a reason for `betti_user` to have logged in.

### Step 6: Lock them out

Because McSkidy is an admin, she has the power to disable accounts. Back in **Local Users and Groups**, double-click the suspicious account. On the **General** tab, tick **Account is disabled** and click **Apply**.

![Disabling betti_user](images/12_disable_betti_user.png)

It was `betti_user`. Clicking Apply gives the flag (redacted).
