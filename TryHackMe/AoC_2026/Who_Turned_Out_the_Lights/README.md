# Day 15: Wireshark (Who Turned Out the Lights)

![Screenshot 0](images/00.png)

In this room we look at a .pcap (packet capture) file in Wireshark. The goals:

- Define a packet and see what a packet capture contains
- Read the capture in Wireshark
- Use filters in Wireshark
- Spot the attacker's signature across many packets

![Screenshot 1](images/01.png)

![Screenshot 2](images/02.png)

## Network Traffic and Packets

Network traffic is computers sending each other messages.

When one computer sends data to another, the data is broken into little chunks called packets. An entire web page or video isn't sent at once; everything gets broken up into packets.

Every command or piece of data has to actually make its way from the attacker to the victim's machine, which means a packet had to come from the attacker to the victim. Knowing this, we can see exactly what happened.

> This matters for our investigation because it means an attacker cannot send a command without it showing up as one or more packets. If the GET Bandits told the Power Grid to switch off, that instruction physically had to travel across the network as a packet, and that packet is sitting in McSkidy's capture right now.

![Screenshot 3](images/03.png)

## IP Addresses

A network is 2 or more devices connected to each other.

Every device has an IP address, which can be compared to a postal address. When a packet travels, it has a "to" IP address and a "from" IP address: the destination IP and source IP.

If we know the power grid's IP, we can filter in Wireshark to see all network traffic for that address.

![Screenshot 4](images/04.png)

## Protocols

Computers talk to each other with predetermined languages called protocols. There are many of them.

- **HTTP** (Hypertext Transfer Protocol) is usually web stuff, like HTTP requests and responses.
- **DNS** (Domain Name System) turns domain names into IP addresses. A browser doesn't request a video from youtube.com, it sends the request to YouTube's IP address, and DNS is what lets your browser know that address. It's "the internet's phone book".

Every packet in a pcap file in Wireshark is tagged with the protocol it uses.

![Screenshot 5](images/05.png)

## Packet Captures

A packet capture (PCAP) file holds all the packets that went through a network. Whether it covers 1 hour or 24 hours, it shows the packets that went through during that time. It's raw data with nothing changed or edited, comparable to CCTV footage, showing exactly what happened from beginning to end.

![Screenshot 6](images/06.png)

## Wireshark

Wireshark is a free tool that lets you read packet captures. It has 3 sections:

- **Packet list:** one row per packet
- **Packet details** (bottom-left): everything Wireshark knows about the selected packet
- **Packet bytes** (bottom-right): the raw data behind the packet

In `/artefacts`, double-clicking `training.pcapng` opens that capture in Wireshark.

![Screenshot 7](images/07.png)

Clicking a row in the packet list changes the packet details in the bottom-left.

![Screenshot 8](images/08.png)

![Screenshot 9](images/09.png)

![Screenshot 10](images/10.png)

Every packet in the packet list has these columns:

| Column | What it tells us |
| --- | --- |
| No. | The packet's position in the capture |
| Time | When it was captured, relative to the start |
| Source | The IP address that sent the packet |
| Destination | The IP address the packet was sent to |
| Protocol | What language the packet is speaking, for example HTTP or DNS |
| Info | A short, human-readable summary of what the packet is doing |

![Screenshot 11](images/11.png)

## Display Filters

Next is the display filter bar. Click into it and type `http`.

![Screenshot 12](images/12.png)

The bar turning green means I hit enter on a valid filter. The packet list changes to show only HTTP traffic: the web requests and responses.

Other protocols can be filtered the same way.

![Screenshot 13](images/13.png)

## Follow HTTP Stream

Filtering to `http` shows all the HTTP packets, but they're still individual packets. We would have to link them manually to see "this request, then this response, then this".

Instead, we can click a packet, go to **Follow**, and click **HTTP Stream**. This shows the "conversation" the packet belongs to. The room has us do this on the first HTTP request in `training.pcapng`.

![Screenshot 14](images/14.png)

![Screenshot 15](images/15.png)

This shows the GET request and then the 200 OK response. It looks like a welcome page: "welcome to the wareville town portal".

![Screenshot 16](images/16.png)

## User-Agent

Every web request has a `User-Agent` line, which identifies the program that sent the request. In the example, it's Mozilla/5.0 on Windows 10 (Win64, x64) with AppleWebKit.

Attackers don't always bother imitating an exact browser. When looking at packets an attacker may have sent, this header is useful, because sometimes we can catch them by spotting a suspicious program.

![Screenshot 17](images/17.png)

## Authorization Header

Like the GET request and 200 OK response, there are also login requests and responses. Login details are sometimes sent in an `Authorization` header, the same way the program is sent in `User-Agent`.

To filter for `/login`, enter this and hit enter:

```
http.request.uri == "/login"
```

We now see 2 requests. One failed and one went through. Clicking the first:

![Screenshot 18](images/18.png)

![Screenshot 19](images/19.png)

The second one:

![Screenshot 20](images/20.png)

The second one has `Authorization`.

![Screenshot 21](images/21.png)

Clicking into `Authorization` shows `Credentials: townhall:gingerbread`.

![Screenshot 22](images/22.png)

Under Hypertext Transfer Protocol (HTTP), `Authorization` says `Basic xxxxxxxxxxx`. It looks like jumbled code, but it's base64.

Base64 can easily be turned back into plaintext. It isn't encryption, but it is one of the ways for text to travel somewhat safely in web headers. Converting between the two is very simple, with no password needed and nothing to crack. In my own experience, it's literally one terminal command away. Wireshark seemingly does this for us: we clicked into `Authorization` and saw the creds.

![Screenshot 23](images/23.png)

## Investigating the Blackout

Now we use everything above to look at the night the lights went out. Somewhere in McSkidy's file are the packets the GET Bandits sent to shut off the town, and where they were sent from.

Exit Wireshark, go back to the `artefacts` folder, and open `blackout.pcapng`.

![Screenshot 24](images/24.png)

The room says this file contains the exact messages the GET Bandits sent to switch off the town, and the trail leading back to wherever they send their instructions from. It has the same three panes, filter bar, and Follow Stream as the first one.

## The Attacker's User-Agent

The first question asks what User-Agent the attacker uses on their requests. Requests means HTTP, so I applied the `http` filter again.

![Screenshot 25](images/25.png)

With the HTTP filter on, I started looking for the answer.

![Screenshot 26](images/26.png)

Clicking a request packet and opening Hypertext Transfer Protocol at the bottom shows the User-Agent, but this one isn't the answer.

Checking a different packet, we see this:

![Screenshot 27](images/27.png)

## The Blackout Request

![Screenshot 28](images/28.png)

In the Hypertext Transfer Protocol section of the POST request that made the blackout, we can see they used `/admin/blackout`. In HTTP, I clicked `Authorization` and saw the credentials: `gridops:black0ut`.

![Screenshot 29](images/29.png)

![Screenshot 30](images/30.png)
