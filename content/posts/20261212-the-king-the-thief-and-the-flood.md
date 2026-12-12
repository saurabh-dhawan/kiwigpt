---
title: "The King, the Thief, and the Flood Nobody Invited"
date: 2026-12-12
description: "Two days at an architecture offsite with no Teams pings, a security session built around a king, his jewels, a gatekeeper with a blindspot and a thief, and the quiz I failed afterwards on the one idea I thought I already knew."
tags:
  - Cybersecurity
  - Architecture
  - Learning
  - Strategy
---

Most of my learning happens in two-hour slots carved out of a busy workday. You know the type. The presenter is on slide four, you are on slide four also, but half your brain is replying to a Teams message, a quarter is reading an email that says "quick one", and the last quarter is wondering if you left the oven on. It is not learning, it is juggling with a whiteboard in the background.

This week was different. Our architecture team went to an offsite. Two full days, dedicated, nobody dragging us back. And one of those sessions was on security: [NIST CSF](https://www.nist.gov/cyberframework), the CIA triad, STRIDE threat modelling, and a game about a king.

I came back with a mental model I was quite proud of. Then I quizzed myself on it, and the quiz humbled me.

## The king game is the whole of security in one room

There is a king. The king has jewels. A gatekeeper guards them, and the gatekeeper has a blindspot. And there is a thief. Then you sit down and work out how the thief gets to the jewels, and what the king can do about it.

It sounds like a bedtime story. But unlike most bedtime stories, everybody stayed awake, and it holds the entire vocabulary:

| In the game | In security |
|---|---|
| The jewels | The asset |
| The gatekeeper | The control |
| The blindspot | The vulnerability |
| The thief | The threat |
| Thief finds blindspot, jewels gone | The risk |

Risk is just how likely the thief is to find the blindspot, multiplied by what the jewels are worth. Everything else in the field is detail on top of that sentence.

## Three frameworks, one kingdom

The CIA triad is what the king cares about. Nobody sees the jewels who should not, nobody swaps them for glass, and they are actually there on coronation day.

NIST CSF is what the kingdom does about it: Identify, Protect, Detect, Respond, Recover. Version 2.0 added Govern, which wraps around the other five. Govern is where the king decides how much risk he can live with, and who gets the blame when the jewels go missing. Somebody always gets the blame. Better to decide it in advance.

STRIDE is how things go wrong. And the part that clicked for me only afterwards is that each STRIDE letter attacks one specific property:

| STRIDE threat | Property it attacks |
|---|---|
| Spoofing | Authentication |
| Tampering | Integrity |
| Repudiation | Non-repudiation |
| Information disclosure | Confidentiality |
| Denial of service | Availability |
| Elevation of privilege | Authorisation |

Only three of the six land neatly on CIA. The other three are about identity and accountability. So the triad is necessary, but it is not the whole kingdom.

## Then I failed the quiz on the easy part

Back home, I asked Claude to quiz me with scenarios. Ransomware encrypting a database? Availability. A replayed login token? Spoofing. Board setting risk appetite? Govern. Four out of four, chest out, tea in hand. I was already mentally drafting the LinkedIn post.

Then this one. A bug in a rating engine quietly miscalculates premiums for three weeks. No attacker involved. Is this a CIA issue?

I said no. Security needs an attacker, no?

Wrong. It is Integrity. The data is incorrect, and the thing that made it incorrect had no right to. Whether that thing was a bad release or a hoodie-wearing villain makes no difference to the data.

Fine, one slip. Next round, a storm floods the data centre and the claims system is down for two days. I said, confidently, "Not security, that is business continuity."

Wrong again. Same mistake, different costume. Availability, with an environmental threat source.

Same ball, same shot, same edge to slip. Any cricket coach will tell you that is not bad luck, that is technique. And Claude was polite about it. Too polite. It said there was "a fair point" on my side, which is exactly what the umpire's face says right before the finger goes up.

## The thief is only one of four threats

NIST groups threat sources into four kinds. Adversarial, the thief. Accidental, the servant who files the jewel inventory wrong. Structural, the vault lock that quietly rusts. Environmental, the storm that floods the treasury.

The king loses jewels in all four cases. If your model says "security equals attacker", you are guarding one door out of four and feeling very safe about it. The storm does not need a password. It does not even knock.

I did push back in the quiz. Plenty of organisations run resilience and security in separate teams. Fair. But that is a decision about who does the work, not about what the triad covers. When a rating engine bug belongs to nobody's risk register because "it was not an attack", that is how blindspots get built. Not by the gatekeeper. By the org chart.

## The king's real mistake was trusting one man at one gate

Replay the game with all four threats in mind and the king's design looks worse and worse.

He has one gatekeeper. One blink and the jewels are gone. So you add layers, and then you go further and stop letting people through just because they are already inside the castle walls. That replayed token question was this exact problem. The thief was wearing a farmer's face, and the gate only checked the face.

He has built locks but no alarms. Every gatekeeper sleeps eventually, so the question is not whether the thief gets past, but how quickly anyone notices.

He insures the jewels. Smart, but the insurance does not stop the thief. It only means the king cries less afterwards. I got that one instantly in the quiz, for reasons my day job would appreciate.

And he has never asked how long he can go without the jewels, or how much of the inventory he can afford to lose. Put numbers on those two questions and the flood argument ends by itself. Business continuity and security turn out to be sitting at the same table, arguing over the same spreadsheet.

## Play the game before the castle is built

For an architect, this is the lesson that pays the rent. Draw the data flow, mark every place where a request crosses from one world into another, and run the six STRIDE letters across those crossings. Most of the juicy threats live there. Thirty minutes, one diagram, written into the decision record. Do one thing, just try it on your next design.

A pen test after go-live tells you the thief got in. A threat model at design time tells you where he will try. One of these is cheaper, and it is not the one with the incident report.

## A blindspot found on a quiet Saturday

Honestly, the biggest gift of those two days was not NIST or STRIDE. It was finding a blindspot in my own head, at home, with nothing on the line but my pride (and my pride has survived worse, it has watched me bat). That is the best place to find one. Better a king who finds his blindspot on a quiet Saturday than one who finds it on a Monday morning, standing in front of an empty vault.

---

*Written for [KiwiGPT.co.nz](https://kiwigpt.co.nz) · Generated, Published and Tinkered with AI by a Kiwi*
