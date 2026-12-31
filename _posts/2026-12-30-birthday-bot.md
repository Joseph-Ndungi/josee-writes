---
title: "Happy Birthday Beyonce"
date: 2026-12-30
categories: [Projects]
tags: [whatsapp, automation, nodejs, baileys, birthday]
description: "A small WhatsApp bot that says thank you for birthday wishes, so I can relax on my day."
image: "https://images.unsplash.com/photo-1611988615248-5d4f0b9ac31e?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D"
---

My birthday falls on New Year’s Day. It sounds glamorous: fireworks, countdowns, the whole world awake. The catch is that the whole world is busy celebrating something else. “Happy New Year” gets all the airtime, and “and happy birthday” squeezes in at the end, if it makes it at all.

This year, I want to relax. So, to those who'll remember to send a message without needing a reminder, you deserve a special thank you. 😂

So, like any reasonable person who could simply type “thank you”, I spent time writing code to do it for me.

The result is a small WhatsApp bot, built purely for fun. It listens for birthday wishes in English and Swahili, waits a little so it doesn’t look too eager, then replies once. If I get there first, it stays quiet. A plain “Happy New Year” gets nothing from it. It knows whose day it is.

It runs on Node.js and Baileys, right from my laptop, which now has one job: stay awake while I don’t.

The code is here if you want your own: [birthdaybot on GitHub](https://github.com/Joseph-Ndungi/birthdaybot)

## What else it could do

The same idea (listen, match, reply) could handle holiday greetings, answer “have you arrived?” while I’m on the road, send a polite note when I’m away, or remind me of other people’s birthdays. That last one might save a friendship or two.

## What I’d improve

* Move to the official WhatsApp Business Platform. Baileys is unofficial and carries a real risk of getting an account banned, which would be a memorable birthday present. The official route needs a business setup and a public webhook, but it’s the safer home for anything long term.
* Make replies more personal, using names and different messages for family, friends and colleagues. My mum should not get the same line as a group admin.
* Understand more ways of saying happy birthday, including Sheng and voice notes.
* Host it somewhere that doesn’t depend on my laptop staying awake.

## What’s next

This is one of many. I’ll be building lots of little projects to automate my small, small things. Not all of them will be serious, and that’s the fun of it.

To everyone who remembered: thank you. The bot may type the words, but I mean them.

Happy New Year!