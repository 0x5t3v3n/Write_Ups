# Day 14 - The Pickpocket

![What malware is and common myths](images/01.png)

The term "malware" is short for "malicious software". Malware is the same thing as any other program on your computer.

## Common Myths

We're shown 4 common incorrect things people say or think about malware.

- **"I'd know if my computer was infected."** Usually not. The most successful malware is designed to stay hidden and keep your computer working normally, so you have no reason to suspect anything.
- **"It only happens if you visit dodgy websites."** Ordinary, trustworthy-looking downloads, email attachments, and even ads on normal websites can carry it.
- **"Antivirus means I'm completely safe."** Antivirus is genuinely helpful and worth having, but it's a safety net, not a force field. New malware is created faster than any single tool can catch all of it. Your habits matter just as much.
- **"It's only a problem for big companies."** Everyday people are targeted constantly, precisely because their passwords, bank logins, and accounts are valuable and often less protected.

## Types of Malware

| Type | In plain English | Everyday analogy |
| --- | --- | --- |
| **Virus** | Hides inside a file or program and spreads when you run it | A cold that spreads when people share things |
| **Worm** | Spreads by itself across a network, no clicking needed | A weed that spreads on its own |
| **Trojan** | Pretends to be something safe so you'll open it | A gift box with something nasty inside |
| **Ransomware** | Locks your files and demands payment to unlock them | A burglar who changes your locks and charges you for the key |
| **Spyware / info stealer** | Quietly watches and steals your data | A pickpocket going through your pockets unnoticed |
| **Adware** | Buries you in ads and tracks what you do | Junk mail that never stops |

## How the Info Stealer Gets In

![There's no such thing as free software](images/02.png)

We're going to see HOW the info stealer got on everyone's machines. My guess is that it was the phishing email, but I might be wrong, we'll see.

Info stealers don't actually act without being run first.

- **Free software and cracked games.** People get tricked into downloading something because it seems like a "deal", because you're getting something "for free".
- **Fake downloads or fake download sites.** People get tricked into downloading something that looks real but isn't.
- **Ads and search results.** Attackers can even pay money to have malicious download links in search results.
- **Email attachments and links.** Just like the phishing email had a link, and had "urgency" to get you to click it.

![How an info stealer works, step by step](images/03.png)

So, you download the malware, and it runs on your PC. The malware then steals your saved passwords off your internet browser. The stolen data goes through the internet to the attacker, and then the attacker can log into your accounts.

## Nothing Is Free

![The mindset to take away](images/04.png)

What to learn from this is that everything has a cost. Nothing is free. So when you somehow end up with a free game or free software, there's still a cost. If the cost isn't your money, then it's you and your data. If you got the software for free, then your info is the cost.

No one does stuff for free. If the "devs" of the "free" software made software, they did it for money. If the money isn't coming from your bank account, then it comes from you and your data.

## Browser Saved Passwords

![Why your browser's saved passwords are a jackpot](images/05.png)

Whenever you save your password in the browser's password manager, you can autofill or auto-login to websites and apps. It doesn't do any checks, because for all the browser knows, it's you trying to log in to something. It just sees that you are logged into your computer and logged into your account on the browser, so it will autofill the passwords for you.

Once the attacker is logged in as you on the browser, the passwords will autofill for them too.

## Good Habits

![The habits that shut it down](images/06.png)

### 1. Use a password manager

![Use a password manager instead of your browser](images/07.png)

If all your passwords are in the password manager, then even if the info stealer gives the attacker the password manager file, the attacker still needs a way to unlock it to get to the passwords. That's different from the browser, which just gives them up.

Password managers also make it easy to have a unique password for every site and app. That way, if one of your passwords leaks, only that one account is compromised, instead of every app or site you use that password on. So make one password per site or app.

### 2. Use 2FA/MFA

![Turn on MFA](images/08.png)

This is needing more than one thing for authentication: a password and a code, or a password and a YubiKey.

One way attackers can bypass that is to steal your "session", where you're already logged in.

### 3. Be careful what you download

![Be careful what you download](images/09.png)

Just be careful what you download, because it could be malware.

> Get software from the maker's own website or an official app store. Skip the "free" cracked versions entirely; that's the front door for info stealers. If a download appeared in an ad, a random link, or an unexpected email, treat it as guilty until proven innocent.

## Watching an Info Stealer Work

![Task 4: Catch it in the act](images/10.png)

Now we're going to see an info stealer work. In this room's VM, you open the terminal and go to `~/recovered-tool`.

![The recovered-tool folder](images/11.png)

We're going to run `peek-passwords.sh`. The command is:

```bash
./peek-passwords.sh
```

![Passwords dumped from the browser](images/12.png)

The bash script dumped all the usernames and passwords that it could find in the browser. This shows how easy, fast, and quiet it is for the attackers.

## Trying the Password Vault

Now we're going to try and get Van Freezy's bank login, which is in a password manager instead of a browser.

![Running the stealer against the vault](images/13.png)

This shows trying to run the same info stealer script against the vault. The vault is locked with a password that isn't on this machine, so it couldn't get in.

## What I Learned

![What you just learned](images/14.png)

- Malware is software.
- Info stealers steal your data, especially passwords from browsers.
- Malware often looks like real software.
- The people who used password managers, used multi-factor authentication, and didn't download malware were the ones who weren't robbed.

![Silver League](images/15.png)
