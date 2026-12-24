# Advent of Cyber 2026, Day 6: hLLM Alone (Large Language Models)

This room is about learning about Large Language Models.

![Room intro about the phishing campaign](images/01_room_intro.png)

McSkidy and I are looking at the emails that were sent. They tricked everyone into believing they were on holiday, and caused them all to leave.

Hundreds of emails were sent, but every single one was perfectly personalized to the employee. No one human could've done that. A machine did. More specifically, a Large Language Model (LLM).

## How LLMs generate text

![How LLMs generate text](images/02_how_llms_generate_text.png)

LLMs generate text by predicting the next likely word. The room uses the example of the autocomplete on your phone. If you type "I love", the phone would suggest "you" as the next word. Because the LLM was trained on a million sentences, and those sentences had "I love you", the LLM knows that "you" is a very likely next word in the sentence.

### Next-Token Prediction

![Next-token prediction](images/03_next_token_prediction.png)

The actual technical term for this is Next-Token Prediction. We can think of a word as a token. It's not perfectly 1 to 1, but close.

The LLM reads what's already typed, and then makes an educated guess of the next token/word. With that new word/token added to the sentence, it reads the whole new sentence and makes another guess. Read the sentence, add a token, read the whole new sentence, add another token, etc.

### The transformer

![The transformer and attention](images/04_transformer.png)

The overall design of a model is called its architecture. LLMs are built on the architecture called "the transformer". The transformer doesn't read text word by word, left to right. It reads the entire thing all at once. Using a mechanism called "attention", it is continuously analyzing every word in relation to each other. This is how the model can be consistent, and know who was talked about a few sentences ago.

## ELF

![Switching to ELF](images/05_using_elf.png)

We're going to switch to ELF, Everyday Language Friend. This is an LLM on the transformer architecture. All the big name AIs are built on LLMs.

![Room prompt for ELF](images/06_elf_prompt.png)

We send ELF the prompt to write a short out-of-office message.

![ELF writing an out-of-office message](images/07_elf_response.png)

It responds with the message. The message looks and sounds like something a real person would've typed. That's next-token prediction at work.

### Hallucination

There's a built-in issue with this, called hallucination. Because the LLM was built by studying millions of sentences, it will always make a message that sounds like a real message. But it doesn't have access to the internet, and it's not able to look things up live, in real time. So it will do what it's designed to do and make predictions based off of the sentences it was built on, sometimes using words and things from that data.

## Email analysis with AIDE

![Meet AIDE](images/08_meet_aide.png)

![Phishing email sample](images/09_phishing_email_sample.png)

We're going to have the LLM look at the phishing email.

![Practice steps for email analysis](images/10_practice_steps.png)

![AIDE analysing the phishing email](images/11_aide_email_analysis.png)

I followed the steps and copy/pasted the entire email. AIDE responds by pointing out the sender issue, the typosquatting:

> The sender claims to be from "townhall@warevile.thm", but the real Wareville domain is "wareville.thm" with two 'l's. The attacker removed one 'l' to make it appear genuine at a glance.

It also points out the link, and then how urgency is a known phishing tactic.

## Security research

![LLM for security research](images/12_security_research.png)

Now we're going to use the LLM for security research.

![AIDE describing Wareville Harbour](images/13_aide_wareville_harbour.png)

We ask what Wareville Harbour is.

![AIDE listing the critical systems](images/14_aide_critical_systems.png)

We ask what the critical systems are. It shows the 3 critical systems:

- **Booking website:** it's public facing, so it could be hacked.
- **Cargo tracking system:** it could get hacked and reroute cargo, or something bad like this.
- **Lighthouse sensor:** it says this one probably has the highest risk of being hacked.

![AIDE explaining how each service could be attacked](images/15_aide_attack_methods.png)

Finally, we ask how attackers can exploit each of these services.

- **Booking website:** it could be exploited with SQL injection, inserting malicious code into login fields to bypass the staff login page.
- **Cargo tracking system:** attackers could tamper with the delivery addresses and shipment records.
- **Lighthouse system:** someone could access it and change or misconfigure it, giving wrong coordinates.

### Multi-stage prompting

Asking in 3 prompts like this is called "multi-stage prompting". Instead of making one big, long prompt, you space it out into smaller prompts, and each response builds on the previous ones. This reminds me of how, because it's trained on a million sentences, it can pick the next word in the sentence.

I can agree with this, because over time, as I've used certain LLMs, they actually do respond, think and act more and more personalized to my specific style or the things I'm talking about.

## How AIDE works

![How AIDE works](images/16_how_aide_works.png)

![Wrapping up](images/17_wrapping_up.png)

This explains how the LLM even knows about types of attacks and exploits. LLMs can be trained on documents, and can also be linked to other services. Again, I agree with this, because I can have my model linked to my notes app, and then the model thinks and acts in a way that clearly shows it's using knowledge from the notes app.

## Questions

![Task questions](images/18_task_questions.png)

The answers are found above. The third question has you interact further with the LLM.
