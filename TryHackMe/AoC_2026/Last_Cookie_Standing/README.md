# Day 12 - Last Cookie Standing

![Room intro](images/01.png)

McSkidy, on her own, notices things happening on the network. Eventually she sees that the GET Bandits are working through Wareville's web apps one endpoint at a time.

![The GET Bandits and the Incident Review Portal](images/02.png)

The Wareville Incident Review Portal catches her attention. It's supposed to help her investigate incidents.

## Race Conditions

Reviewing a report should normally generate only one token. But if you can manipulate things so that something like 20 requests all act at the exact same time, the system malfunctions and several of them pass validation instead of just one.

> This is a **race condition**, where concurrent requests can pass the same validation before the system updates its state, allowing an operation intended to occur once to execute multiple times.

So you're doing more than one thing very fast, and getting it done faster than the system can update.

![Learning objectives](images/03.png)

This room teaches how to:

- Explain how race conditions occur when concurrent requests access and modify the same backend state
- Identify the web request that issues investigation tokens
- Use a Python script to test an endpoint with concurrent requests and confirm the vulnerable behaviour

## Exploring the Portal

![Exploring the portal](images/04.png)

![Suspicious report in the portal](images/05.png)

![Portal instructions](images/06.png)

We click **Issue Investigation Token** and confirm it went through by watching the report's status change. Then we reset it and see what happens when more than one request comes in at almost the same time.

The change shows up as `Token issued: Yes`.

![Token issued](images/07.png)

And this is after clicking **Reset Lab**.

![Lab reset](images/08.png)

## Finding the Sensitive Request

![The token request](images/09.png)

This explains exactly what happens when you click **Issue Investigation Token**. My browser takes that click and makes an HTTP or HTTPS request. GET is a request, and so is POST.

When I first learned about requests and web requests, it took me a little longer than normal to understand. You can actually send requests from a terminal, something like `curl -X POST <url>`.

The path is the endpoint, and the `12` in the path is the ID. It's kind of like an IDOR attack, where there's an ID in the URL and you change it.

Once the request is sent, my browser receives the new investigation token.

## Sending Concurrent Requests

![The Python script from the room](images/10.png)

Instead of clicking the button over and over to make more requests, we use a Python script.

![Writing script.py in nano](images/11.png)

I use `nano` to create a `.py` script with the code shown above.

![script.py created](images/12.png)

With the script created, I can run it with:

```bash
python3 script.py
```

The script sends 10 requests all at once.

![Output showing 10 requests](images/13.png)

The script runs, and you can see the 10 requests made.

![What happened](images/14.png)

Normally, only one action happens, or one thing changes, when I press the button. But because I ran a script that sends 10 requests at almost the exact same time, it generated 10 tokens.
