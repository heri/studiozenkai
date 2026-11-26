+++
date = "2026-07-21T09:00:00-04:00"
title = "Arthur Knows the Wifi Password"
tags = ['software', 'elixir', 'phoenix', 'AI', 'airbnb', 'entrepreneurship']
+++

11pm, on my phone, in bed. A guest wants the wifi password. Again. I've hosted [my own chalet](https://studiozenkai.com/post/airbnb-vacation-home/) for six years, and somewhere in year two I noticed something obvious in hindsight: guests almost never ask anything new.

<!--more-->

What's the wifi password. What time is check-in. Are pets allowed. How do I start the BBQ. The answer to nearly every message is already sitting somewhere: in the listing description, in the Q&A section, or in a reply I typed out for a different guest months ago. I was manually re-answering the same few questions, forever, at 11pm, on my phone, in bed.

So I built something to answer them. It lives in [CastorOS](https://castoros.app), the platform I've been building to run the boring parts of an Airbnb: door codes, thermostats, guest messages.

I named him Arthur, because "the digital butler" needed a name and Arthur felt right. Guests type a question into a chat bubble on the property page. Arthur answers from the property's own description, house rules and amenity guides, and from nothing else. If he doesn't know, or the topic is sensitive (an emergency, a complaint, anything about money), he stops and hands the conversation to me, with the full transcript.

An AI assistant that hallucinates a check-out time is worse than no assistant at all.

CastorOS is written in [Elixir](https://elixir-lang.org) on Phoenix, my first time off Ruby and JavaScript. When I reply to a guest, their screen updates on its own. No polling, no JavaScript framework.

![Arthur's chat window open on the L'Etoile Rouge chalet page. A guest asks "Is there wildlife?" and Arthur answers in English from the chalet's own description.](/images/arthur001.png "A guest's question, answered from the chalet's own page.")

## What kept me up

**Context caching.** Every guest question means re-sending the property's full corpus (description, house rules, every amenity guide) to the LLM. Do that on every message and you pay full price, every time, for the same paragraphs. Prompt caching fixes it: the corpus is cached once, and later questions only pay for the new tokens. It only works, though, if the system prompt is byte-for-byte identical across calls for the same property. One stray dynamic value (a timestamp, a random ID) in the wrong place silently busts the cache and you're back to paying full price without realizing it.

**Deciding what a message is asking for.** Not every message is a corpus question. Some are booking inquiries ("how much for next weekend?"). Some aren't guests yet, just someone poking around before booking. So two separate decisions run under the hood: a `get_visitor_intent` classifier for "is this person trying to book, or just browsing" (an anonymous visitor gets a few free questions before Arthur hands off), and a `get_booking_intent` check for "is this message about price or availability."

For price, I didn't use the LLM at all. A keyword list ("how much," "combien coûte," "availability," "nightly rate") and some date math. Free. Fast. And it can't make up a number. A guest who asks about price gets the real one, from the rate table.

**What happens after launch.** The failures that matter aren't the ones you catch in testing. They're 429 rate limits and 503s from the LLM provider at 9pm on a Saturday, when your dashboard isn't open. So my admin view has a small "Arthur health" panel: call volume, error rate over the last 24 hours, whether context caching is healthy.

**Escalation.** Certain topics (safety, money, anything emotionally loaded) skip the AI entirely and go straight to me, and the guest is told plainly that a human is now looking at it. A guest forgives "let me get my host." A guess, not so much.

![The host's view of an escalated conversation. A visitor asks in French about August availability and bringing a dog; Arthur passes the question on, and the host answers with the open dates.](/images/arthur002.png "A booking question Arthur didn't try to answer.")

A couple of weeks ago I did a live demo for a friend, no script, just "here, ask it something." He typed: *"What time is checkout?"*

I stress-tested harder in that half-second than in any QA I'd done. Would it escalate on something that trivial? Would it hedge? Would it just... not answer?

Two seconds later: *"Checkout is before 11am."*

Short. Correct. No caveat, no "let me check with the host." Pulled straight from the chalet's own page.

![Arthur answering an anonymous visitor's "What time is checkout": "Le départ est avant 11h00."](/images/arthur003.png "Two seconds later, the answer.")

Then I thought about what it took to get that answer back in two seconds. The price comes from a rate table. Money, safety and complaints never reach the model. When the model goes down, a dashboard tells me, not a guest. Most of what makes Arthur safe isn't Arthur.

---

There's [more coming](https://castoros.app): the booking flow, the payment side, and a few things I'm still deciding whether I'm brave enough to publish. For now: go enjoy your weekend. If a guest needs the wifi password, Arthur's got it.
