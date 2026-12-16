# TryHackMe AoC 2026 Day 2: Key Under the Mat

**Platform:** TryHackMe | **Event:** Advent of Cyber 2026, Day 2 | **Topic:** Password cracking, password managers, MFA

![Task 2: What Makes a Password Weak](images/01_weak_passwords_diagram.png)

## Overview

Day 2 is about password cracking. The theme is "key under the mat". The room says humans like to keep things simple, and that is a very wrong thing to do for your passwords.

A weak password is a password a bad guy can easily crack.

## Weak passwords

The room gives examples of bad passwords. A common password is like locking your door and leaving the key under the mat.

![Weak password examples](images/02_weak_passwords_table.png)

The table shows weak passwords, and even why those specific weak passwords are easy to crack. They're either simple patterns, or something related to who they actually are, like a name or a birth date.

### Three attack types

This shows 3 attack types for password cracking: brute force, dictionary attack, and credential stuffing. It also explains why each password would fail to each attack type.

![Attack types](images/03_attack_types.png)

The answers to the questions are found in the information above (actually maybe not the second one, it's a phrase I didn't see anywhere in the written material).

## Making passwords strong

The next section is about things to keep in mind when choosing passwords to make them strong:

- **Length:** you want the password to be long. The longer, the harder to crack.
- **Complexity:** you want to make them complex, adding special characters like `$#%^$%`.
- **Don't reuse:** you do not want to reuse passwords over many websites.

![Length, complexity, uniqueness](images/04_strong_password_diagram.png)

Then we take a simple password and make it stronger. The example is `dragon`. We can make it longer, but if every word in it is still in the dictionary it could be cracked with a dictionary attack.

![Making it longer](images/05_dragon_longer.png)

The next step shows adding complexity (special characters) to make it harder to crack.

![Adding complexity](images/06_dragon_complexity.png)

The answer to the question is in the material above.

## Task 4: Managing and Protecting Passwords

It says McSkidy's investigation showed that the elves were reusing the same weak passwords across everything. Reusing weak passwords is "the number-one real-world password mistake", and the fix for this is a **password manager**.

![Password manager benefits](images/07_password_manager_benefits.png)

A password manager is a secure place where all your passwords are stored. You can make sure you're not reusing passwords and that they're all long and complex, it lets you autofill if you want, and it can be stored in the cloud or offline locally.

### Multi-factor authentication (MFA)

![MFA](images/08_mfa.png)

Having a strong password is good, but what happens when it gets stolen? You can have the absolute best password ever created, but if it's leaked or stolen, the attacker gets access anyway. MFA helps with that. MFA makes it so you need more than just your password. You need your password, and a PIN, or an app, or a key, or a fingerprint. You can't log in without 2 or more.

## Task 5: Save Wareville Passwords

You play a game (PassSec) and get flags.

![PassSec games](images/09_passsec_games.png)

![Flag questions](images/10_flag_questions.png)

### Game 1: The Break-In

It says to think of a burglar checking if the door is unlocked or if the key is under the mat. Passwords have predictable traits too.

![The Break-In](images/11_break_in_intro.png)

![The attacker's checklist](images/12_attacker_checklist.png)

So the list attackers go through is:

1. Try all the famous passwords first.
2. Then try every word in the dictionary.
3. Then they try another big habit, a name + a year, like their first name and the year they were born.
4. Then they try 1337 speak, substituting numbers for letters.
5. Then they try brute force, attempting every combination.

Someone might think a password is good enough because they swapped a couple of letters with special characters, but this isn't good enough. It's very predictable.

![Do symbol swaps fool the checklist?](images/13_swap_question.png)

![Swap result](images/14_swap_result.png)

![Length and randomness](images/15_length_and_randomness.png)

Then you do a quiz of 20 passwords, seeing if you can guess which would be cracked.

### Game 2: The Stalker's Notebook

This game is about using someone's public profile on social media to create a custom wordlist to run. You're supposed to look at every post and see what you can use from it, and try to come up with a password.

![Elf Maya's public profile](images/16_maya_profile.png)

Every time you click on another post, the "attacker's guess list" gets bigger. This shows how you can specifically use the information off social media to create a guess list as an attacker.

Clicking the "tigers game tonight" post added `Tigers94` and others to the guess list.

![Tigers post](images/17_tigers_post.png)

The post about Bristol added Bristol to the list. It's also not just using that one word, it adds it with numbers and special characters too.

![Bristol post](images/18_bristol_post.png)

It mentions what I said earlier, that just because she swapped out an O for a 0 it'd be okay, and it wasn't.

![The swap didn't help](images/19_maya_match.png)

On this one, you look at the social media posts and try passwords. The first one I missed, but I got this one. The other 3 posts seem too recent, or not something you would center your life on. It doesn't seem like something too personal. One post mentioned being married, and another mentioned Milo, so I figured Milo could be who they're married to, and 2019 would mean a lot to her.

![Guessing from the posts](images/20_priya_guess.png)

### Game 3: The Spare Key

This says Elf Sam reuses his passwords, and his pizza app (PizzaGo) got hacked and the breach leaked all the usernames and passwords.

![PizzaGo leak](images/21_pizzago_leak.png)

PizzaGo's leak, just like other leaks, is sometimes just plaintext passwords and usernames/emails in a text file. Attackers share and trade stolen credentials. We're going to see if we can log in somewhere else with that leaked set of creds.

![Leaked credentials get shared and traded](images/22_leak_shared.png)

First we log in to his MailBox.

![MailBox](images/23_mailbox.png)

Then the NorthBank app.

![NorthBank login](images/24_northbank_login.png)

It doesn't work on NorthBank. Elf Sam used a different password for this app.

![NorthBank failed](images/25_northbank_failed.png)

It works at Snapgram, and the password fails at ShopMart, so Elf Sam used a different password there.

![Snapgram](images/26_snapgram.png)

Me going through the 4 different apps and attempting to log in with the same password over and over like that is called **credential stuffing**. It worked on half of the apps.

![Credential stuffing result](images/27_credential_stuffing.png)

The email was one of the ones we were able to log in to, and that's the worst one, because you could "Reset Password" on the other 3 apps since you have access to the email.

### Dead end: MFA

When you continue, there's a surprise attempt. It says the password worked here, but it's asking for the code that got texted to Elf Sam.

![CloudDrive asks for a code](images/28_clouddrive_prompt.png)

It didn't work. I tried `123456`.

![Code rejected](images/29_code_rejected.png)

This shows where the code went and how that actually looks.

![The code on Elf Sam's phone](images/30_code_on_phone.png)

Having the exact stolen password wasn't good enough. MFA / 2-step verification worked here.

![MFA explained](images/31_mfa_explained.png)

![The bank and shop survived by luck](images/32_survived_by_luck.png)

### Fix: a password manager

> "A **password manager** is an app that **invents and stores** a different strong password for every site. You unlock it with **one** master password; it remembers all the rest. Let's set one up for Elf Sam." (from the room)

![Elf Sam's vault](images/33_vault.png)

![Every account has its own password](images/34_own_passwords.png)

We try to log in to all 4 apps again with the old reused password, and it does not work.

![Attack re-run: 0 of 4](images/35_attack_rerun.png)

## Takeaway

You don't want to reuse the same password for all your accounts, because that's 20 different possibilities where ONE password could get cracked. And when it does get cracked, it's not just ONE account getting hacked, it's all of them.

Personally, I believe in this 100%, and do use a password manager, and make passwords for everything I have to sign up for, and use actual physical keys.

![Room complete](images/36_room_complete.png)
