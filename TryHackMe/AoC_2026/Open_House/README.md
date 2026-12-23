# Advent of Cyber 2026, Day 5: Open House (OSINT)

![Room intro explaining OSINT](images/00.png)

OSINT means open source intelligence. It's intelligence that's public and free. For example, looking up a company's website and seeing a list of employees, or interacting with the website to see demos or how the company operates. Facebook, LinkedIn, GitHub, etc., to my understanding, are OSINT.

## The Wareville Gazette

I'm directed to open Firefox on the AttackBox and go to the IP. This is the town's newspaper.

![Opening the site in Firefox from the terminal](images/01.png)

![The Wareville Gazette front page](images/02.png)

On the landing page we can already see some information. There are sections about specific work, and the top story says everyone is off on holiday, from the emails. We can also see specific people named.

![Bylines and contact details on the front page](images/03.png)

### Our Team

This is the Our Team page. Here we can see specific employees, their jobs, and their email addresses. We also see the newsdesk phone number.

![Our Team page with names, roles and emails](images/04.png)

### Harbour, Town Council and Notices

This is Harbour.

![Harbour page](images/05.png)

This is Town Council.

![Town Council page](images/06.png)

And this is Notices. It doesn't look like this one gives specific names on the entries.

![Notices page](images/07.png)

We're told to look more closely at the Our Team page. As shown above, it gives the names, job roles, and emails of the team members.

![Room text about the staff page](images/08.png)

## robots.txt

We are then told to go to the robots.txt page. A lot of websites have one. This is a page that normally indexes the pages of the website, and/or has other pages or information that the site's owner doesn't really want to show up in search engine results, like Yahoo! or Google. However, it still exists and is still public. Anyone can go to it.

I have made it a habit to always check for a robots.txt page, because sometimes you can find a page or information that's not readily available otherwise. Above, I checked every link on the front page and showed all the information that's available. Nowhere in any of the pages I went to was there a link or access to the robots.txt page.

![Room text about robots.txt](images/09.png)

![robots.txt showing Disallow: /archive/](images/10.png)

Here we can see `Allow: /` and `Disallow: /archive/`. We're told to go to it.

![Contributor Archive page](images/11.png)

![Link to the Annual Report 2025 PDF](images/12.png)

Here we find a link for "Annual Report 2025 (PDF)".

## Metadata

![Room text about metadata and exiftool](images/13.png)

![Annual Report PDF, top of page](images/14.png)

![Annual Report PDF, bottom of page](images/15.png)

We are told about metadata. Metadata is information about a file that most people don't even know exists.

For example, if you own an iPhone and take a picture, the picture will have metadata: the time and date it was taken, the device it was taken on, sometimes even the GPS coordinates where it was taken, and the username of the picture taker.

A text file or document also always has metadata: the software used to create the file, the time and date, etc.

I save the PDF onto the machine locally. Then I can look at the metadata in a terminal using `exiftool`.

![Saving the PDF to Downloads](images/16.png)

From Firefox, the PDF was saved to the Downloads folder. I move into the Downloads directory using `cd`, then run `exiftool` on the PDF file.

```bash
cd Downloads
exiftool WarevilleGazetteAnnualReport2025.pdf
```

![exiftool output showing the Author field](images/17.png)

We're told to look at `Author`. It isn't a name, it's a username: `jfrostwood`.

## How attackers use this

![Room text next to the exiftool output](images/18.png)

![Four public sources combining into one profile](images/19.png)

Now the room describes how bad actors can take information found with OSINT and use it maliciously. The whole concept of this room is that phishing emails were made and sent out with the intention of clearing out the whole town, sending everyone away on "holiday".

For a phishing email to be convincing and feel genuine, bad actors have to make it feel personal. They have to make it truly feel like it's coming from your boss, a coworker, or a friend. So they need the information to do this, and OSINT is a means of getting it.

If a bad actor has one target, for example `jfrostwood` from the room, they can start there. Going through the Wareville Gazette website, then robots.txt → archive → PDF → exiftool, they can identify jfrostwood:

- The staff page had names, job titles and emails.
- robots.txt pointed to the `/archive/` folder, which had the PDF.
- The PDF gave Jamie Frostwood's username.

![Jamie Frostwood on the Our Team page](images/20.png)

With that you can use tools like Sherlock or WhatsMyName, or just manually look up that person, that username, that email, and see where else on the internet you can find them. With all this information combined, they have enough to create a convincing, real-feeling phishing email.

The answers to the 3 questions are all given as you complete the steps above.

## What the town gave away

![Task 3, What the Town Gave Away](images/21.png)

This final piece explains that, in a certain sense, nobody did anything truly wrong. The newspaper website didn't do anything particularly wrong OPSEC-wise. Yes, the PDF should've been scrubbed of metadata, but besides that everything is normal. Giving the names and emails of the team members is normal. If Jamie writes entries, posts or sections of the website, it is normal to give contact info in case someone wants to talk to him about it.

Jamie shouldn't use the exact same username over and over again. You shouldn't use the same username for your email, your work login and your gamer tag. It's best security practice to create an individual one for each thing.

The room is basically trying to teach people to be extremely careful about what you put onto the internet. Every time you create an account with a username, that username is there forever. Every time you post your name, picture, and email, those 3 things will always be things that identify you specifically.

Metadata is a thing, and it turns something that seems harmless and "not giving away too much information, it's just a selfie" into something that can pinpoint you.

Attackers can use OSINT to gather as much information as possible on a target. With this abundance of information, they can do things like craft personalized phishing emails.
