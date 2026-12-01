---
title: "Is Any AI Reading KiwiGPT? Part 2: I Scored One and a Half Out of Four"
date: 2026-12-01
description: "Eight days of real Cloudflare numbers, a scorecard against my own four predictions, and the discovery that the polite AI bots are the smallest part of the story."
tags:
  - AI
  - AEO
  - SEO
  - Cloudflare
---

In Part 1, I wrote down four predictions in public. This is the kind of thing one should do only after checking whether one is going to be wrong. I did not check.

Part 2 is the data, and also the damage.

## The numbers come with some small print

The window is eight days, 24 November to 1 December, New Zealand time. That is one more than the seven I promised. Think of it as a free extra day, like the bonus samosa at the counter.

In total Cloudflare counted **25,865 requests**. Requests, not visitors. One person opening one page also asks for the stylesheet, the icons and the favicon, so the number looks grander than it is.

I also went looking for the Crawlers tab I told you about last time, and I could not find it. I looked for it the way one looks for the other sock. So what follows comes from the plain traffic exports: top user agents, top paths, top IP addresses. Each list shows only the top 20, which means that if a bot is missing from a list, it may be sitting below the line, not necessarily absent.

And, as I said in Part 1, a user agent is just a name tag. Anybody can write anything on it.

## Most of my readers are wearing a mask, and not a very good one

Here is the thing I did not predict at all.

8,517 requests, a full third of everything, arrived with a user agent that says Windows and AppleWebKit and then simply stops. No browser name. Like a man who introduces himself as "Mister" and waits for you to fill in the rest.

Another 5,182 claim to be Chrome 131, on Windows, Linux, Mac and Android, all four. That is about one request in five. Chrome 131 is from 2024, and the same old version on four different operating systems is not how humans update their browsers. A further 1,236 requests sent no user agent whatsoever.

And one single IP address made 4,423 requests, which is 17 percent of the entire eight days. That is not a reader. That is a tenant.

So the first lesson is a bit humbling. It is not that the named AI bots are many, only that the unnamed ones are far more. The polite crowd, the bots that announce themselves, is the smaller crowd. Part 1 said the numbers would be a floor and not a ceiling. It turns out the floor is a very long way below the ceiling.

## The bots that do introduce themselves

Of the ones that signed the visitors' book properly, here is what I could see.

| Bot | Whose it is | Requests |
|---|---|---|
| meta-webindexer and meta-externalagent | Meta | 3,072 |
| Amazonbot | Amazon | 335 |
| PetalBot | Huawei | 234 |
| Bytespider | ByteDance | 233 |
| AhrefsBot | an SEO tool | 221 |
| Bingbot | Microsoft | 123 |
| Googlebot | Google | 56 |
| Applebot | Apple | 44 |

Meta alone came 3,072 times. Googlebot came 56 times. I did not know I was so popular at Meta. I suspect they are not here for my opinions on cricket.

Now the Anthropic and OpenAI side. In the 24-hour export I pulled from the last day, ClaudeBot (the training crawler) appeared 18 times and Claude-User (the live fetch) appeared 25 times. Neither made the top 20 across the full eight days. GPTBot, OAI-SearchBot, ChatGPT-User and PerplexityBot are also missing from the top 20. Missing from the top 20 is not the same as zero, so I will not claim it.

## The scorecard

Four predictions, and I would like to say I did well, but

| Prediction | Verdict | What happened |
|---|---|---|
| Training bots will be the biggest AI visitors, GPTBot and ClaudeBot together beating everyone else | **Wrong** | ClaudeBot managed 18 in a day. GPTBot is not even in the top 20. Meta, Amazon and ByteDance are all far ahead. |
| Live fetches will total fewer than five in the week | **Wrong** | Claude-User alone showed up 25 times in one day. |
| AI bots will outnumber my human readers | **Right** | The named AI crawlers I can see add up to well over 3,600 requests. Google Analytics found 131 active users. Requests and users are different things, but the gap is not subtle. |
| The most-read thing will be robots.txt or the RSS feed, not a post | **Half right** | Not a post, correct. But the homepage won with 977 requests, robots.txt came second with 714, and the RSS feed did not make the top 20. |

One and a half out of four. If I were a batsman, I would be dropped for the next match, though possibly given a pat on the back for effort.

About that second one. Some of those 25 Claude-User visits might be me, asking Claude about my own blog and then watching the logs like a man clapping at his own concert. I cannot rule that out. But I doubt all 25 were me. And that, honestly, is the most interesting line in the whole export. Claude-User only comes when a real person asks an AI a question and the AI decides my page is worth reading to answer it. That is the live-fetch clock from Part 1, ticking, with somebody waiting on the other end.

## How many humans, then?

Cloudflare cannot tell a person from a convincing bot, so for this I asked Google Analytics, which only counts browsers that actually run its script. Over the last seven days it showed **131 active users**. Ad blockers and privacy settings hide some people, so the true figure is a little higher, but it is nowhere near 25,865.

There is a second hint, and the two roughly agree. The address /cdn-cgi/rum is a tiny measuring script from Cloudflare itself, and real browsers run it while simple scrapers mostly do not. It was requested 275 times in the eight days, which is about what 131 people reading a couple of pages each would produce.

If my blog were a cricket ground, there would be 131 people in the stands and some 25,000 requests pacing the boundary rope in a Chrome 131 costume.

Part 1, the post about whether anyone reads me, was requested 59 times. I would like to say humans. See above.

## What I am taking from this

Do one thing, just look at your own numbers before believing anyone's claims about AI traffic, mine included. The industry statistics say AI companies read far more than they send back. My small corner agrees, only more so, and with a surprising cast of characters.

The practical points are simple. The polite bots are a minority, so robots.txt asks nicely of the ones who were going to behave anyway. The live-fetch bot exists, and it does come. And a quiet blog on a free plan can still learn a lot in eight days, if it is willing to be wrong in public.

A week before this, I could not prove a single reader. Now I know that 131 real humans came by, that Meta reads me thousands of times, that someone with an old Chrome and a lot of stamina reads me even more, and that at least once, a person somewhere asked an AI a question, and it came to my little site to find the answer. None of them has left a comment. They are, nonetheless, the most devoted readers I have ever had.

---

*Written for [KiwiGPT.co.nz](https://kiwigpt.co.nz) · Generated, Published and Tinkered with AI by a Kiwi*
