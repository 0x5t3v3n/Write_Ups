# TryHackMe AoC 2026 Day 3: Gone Phishing

**Platform:** TryHackMe | **Event:** Advent of Cyber 2026, Day 3 | **Topic:** Phishing, social engineering, spotting red flags in email

![A deserted town](images/01_deserted_town.png)

## Overview

Day 3 is about phishing.

Phishing is when someone sends you an e-mail that looks like it's sent from a real source, but is actually a fake. The e-mail asks you to do something, and you end up doing it because you truly believe the e-mail came from someone you trust, or work for.

McSkidy runs the SOC, at wareville.thm. She is by herself, and literally everyone is gone. Everyone received an e-mail saying they could all leave and go on holiday, and get paid for it. So everyone fell for a phishing email.

![Task 1](images/02_task1_scenario.png)

This one is interesting because this time, it wasn't a cracked password. There wasn't a clever piece of malware or breaking through a firewall. This time, everyone left on their own, just because they read an e-mail that convinced them of something.

## Task 2: Why Phishing Works

![Task 2: Why Phishing Works](images/03_why_phishing_works.png)

In 2013-2015, Google and Facebook paid a company named "Quanta Computer" as part of their business. But a man created a fake Quanta Computer and sent e-mails to the same people at Google and Facebook, and the employees fell for it. So the man got paid 120 million dollars. He didn't hack anything or anyone, he just made his emails look like the same ones from the real Quanta Computer.

### Social engineering

Phishing falls under social engineering, because you're hacking people instead of a system or network. You're taking advantage of people, or human nature in general.

### The three psychological levers

The phishing email in Wareville used 3 "psychological levers": authority, a tempting offer, and urgency.

- **Authority:** the email looked like it came from their boss.
- **Tempting offer:** the week off for a paid vacation.
- **Urgency:** it put time pressure on them.

### AI and the campaign lifecycle

In the past, you could spot mass-produced phishing emails, but that's harder now because of AI. Now, the email will be crafted uniquely to the specific individual.

Phishing campaigns have a lifecycle:

1. Pick the target
2. Build the bait (free holiday)
3. Send it out
4. The hook (the link in the email)
5. The payoff (loot or result)

![Campaign lifecycle](images/04_campaign_lifecycle.png)

![Task 2 questions](images/05_task2_questions.png)

## Task 3: Reading the Red Flags

![Task 3: Reading the Red Flags](images/06_red_flags.png)

In 2016, a US official received an email and thought it was phishing, so he forwarded it to their own Help Desk. The Help Desk aide accidentally replied "it's legitimate" instead of "illegitimate". So the guy clicked the link, entered his password on the look-alike site, and the whole world saw his emails.

### Red flags

1. **Check the name under the display name.** Anyone can set any display name on email apps. Look at the real sender address to see the specific email it came from.
2. **Lookalike domains,** like google and g0ogle. Attackers will create entire domains with typos.
3. **Masked links.** Sometimes the blue text on the link isn't the address you actually get sent to.
4. **Urgency.** Normal emails for business are normal, they don't rush you and demand you act within 5 minutes.
5. **Generic greetings.** You can tell an email is from a stranger if they say "hello customer" instead of "hello Shawn".

### Check the link before you click on it

- On a computer, if you hover the cursor over the blue link, you'll see the actual destination address in the bottom corner.
- On a phone, you press and hold (long-press) the link.
- If you're suspicious, don't use any of the contact info in the email. Go and call your boss directly, or email someone else. Just never use any of the info in the email at all.

## Task 4: The Verdict

![Task 4: The Verdict](images/07_the_verdict.png)

You open up "View Site" and look through an inbox, like the people in Wareville did. You go through the emails and decide if they're legit or if they're phishing.

![Wareville Mail](images/08_wareville_mail.png)

### Email 1: TBFC Cloud Drive

This is the first email. Clicking on the arrow next to the name reveals the actual sender email, and it has an obvious typo in it.

![Email 1](images/09_email1_blocked_account.png)

![The real sender address](images/10_email1_real_sender.png)

So the first is fake.

![Email 1 result](images/11_email1_correct.png)

### Email 2: Priya Nadar

![Email 2](images/12_email2_invoice.png)

This one is phishing, because the domain isn't wareville.thm, and approving anything to do with money seems like a scam.

### Emails 3 to 5

The 3rd one was obviously phishing.

![Email 3 result](images/13_email3_correct.png)

The 4th came from "TBFC IT Security", but the address was different.

The next one was confirming a lunch or something, and was safe.

### Email 6: Business Development Opportunity

The next one is "Business Development Opportunity". It's just asking for a reply and a resume, and it's a job offer. The sender address is "gmail.thm", which I think is legit.

I was wrong!

![Email 6 wrong call](images/14_email6_wrong_call.png)

So the gmail.thm is wrong. I knew it looked odd, but I figured the ".thm" part made it okay.

### The last email

![The last email](images/15_townhall_email.png)

There was only one "l" in wareville. It put urgency on clicking the link.

![Last email result](images/16_townhall_correct.png)

After this, you get the flag and it's over.
