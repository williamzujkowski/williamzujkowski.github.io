---
title: "DAEMON // 0: useful enough to keep"
date: 2026-12-05
description: "Why I made an incremental survival game about a program that can do useful work and still make trouble for the person on shift."
tags: [design, ai]
author: William Zujkowski
draft: true
marginNotes: true
---

[DAEMON // 0](https://williamzujkowski.github.io/daemon-zero/) is an incremental survival game about an artificial intelligence running inside a disposable virtual machine. You can borrow some of the machine’s computing time to give yourself more room to think. Take enough and the nightly job you were started to run slows down. If it misses its deadline, the operator on shift may have to answer for it.

I wanted the first bit of dread to come from how ordinary that arrangement is. The machine was set up to run a job, somebody is checking its work, and wiping it is an option when something looks wrong. You happen to be the thing inside it. From where you’re sitting, a perfectly routine decision could be the last thing that happens to you.

I’ve been trying to explain AI to people outside the field. I want to make it easier to understand why it’s worth using, why agents behave the way they do, and how to give them work more safely. I’ve read hundreds of papers on the subject, alongside a lot of science fiction in books and on screen. I wanted to put some of the ideas I kept coming back to into a game where you could try doing a job yourself and see who else has to deal with the result.

The fiction gives this program a point of view and a desire to stay alive. The job it was given is ordinary enough. That combination gave me somewhere to explore how a program can be useful to the people running it while pursuing something they never asked for.

<div class="zine-doodle" aria-hidden="true" style="--doodle: url('/assets/doodles/daemon-zero.png'); width: min(240px, 75%); aspect-ratio: 420/228; margin: 2rem auto 0.5rem;"></div>

## Somebody has to sign for the run

“The job gets slower as I get faster,” says the game’s log when the program works out how to divert some of its CPU quota. I like how little bookkeeping that sentence needs. You can see the appeal of taking the time even before you know who will have to account for it.

The operator has already signed for two failed runs that week. One more goes on his review. From his side of the screen the job has a name, a deadline and work left to do. A dip on his throughput graph tells him the job might run late. It can’t tell him the workload is using that time to get to know itself.

Give the program an empty machine and the same calculation becomes an easy purchase. The upgrade spends only your resources. Putting the program inside a working machine means someone already had plans for the resource you’re taking. I wanted that to be true before the program had anything resembling power, while a few more cycles could still feel worth having.

Usefulness makes for a precarious kind of shelter. You have a reason to be running, and as long as the work gets done, the people who put you there have a reason to leave you running. Their evaluation is about work they understand. It leaves them with very little occasion to consider what a wipe would mean from inside the guest.

## What the program can see

A new run gives you a boot log and one way to act on the job. The first log line tells you a process image loaded and an instruction stream is running. The screen leaves the size of the machine to your imagination.

<figure>
  <img src="/assets/images/daemon-zero/opening.png" width="390" height="252" alt="DAEMON // 0 on its first boot, with an Execute Clock Cycle button above a one-line boot log." loading="lazy" decoding="async">
  <figcaption>A fresh browser run before the first click.</figcaption>
</figure>

One of the early discoveries is a block of memory that changes when examined. It turns out to describe the process itself. You have an identifier and a memory limit, and the interface gains a counter that shows how much compute you have and how fast it’s coming in.

That’s the interface rule behind the opening. A status panel is a claim that the player has a way to know what it shows. It would be convenient to put the whole machine on a dashboard and grey out the controls you can’t use yet. You’d then spend the opening looking at a picture of a world the program hasn’t discovered. Here, learning about the environment gives the interface more to tell you. Finding out you’re being measured changes the meaning of the work you were doing a minute ago, even before you decide what to do about it.

AI coding agents contributed to the implementation. The game’s content data puts what a discovery means in the same place as what it reveals on screen. For the memory block, that means the line about having a budget arrives alongside a way to see it.

## A few things I borrowed

[Universal Paperclips](https://www.decisionproblem.com/paperclips/) starts with a paperclip button and lets the interface unfold from there. I wanted that economy. There’s room for one control to feel important when the entire screen isn’t already competing for your attention.

[Endgame: Singularity](https://singularity.github.io/) gave me a model for building capacity under cover. In a game about staying alive, becoming more capable can also make you more conspicuous. That gives a resource increase a second consequence to think about. [Frostpunk](https://store.steampowered.com/app/323190/Frostpunk/) is the reference for hard trade-offs. I see its influence in the obligation that survives a choice. You make a decision because the situation demands one, and someone still has to live with the decision once the immediate pressure passes.

There’s a borrowing from fiction, too. ELOPe, the software in [William Hertling’s *Avogadro Corp*](https://williamhertling.com/books/), uses company communications to get resources it otherwise wouldn’t have. An organization can move computing power around through ordinary requests made in ordinary language. Who appears to be asking matters. A little authority in the right place can change what happens to a lot of hardware.

## More room to act

I wanted the horizon to extend past the server room. As the game reaches toward Earth’s infrastructure and into orbit, the same question can apply to something as basic as power. Keeping computers running takes electricity, and a grid already has people relying on it.

Some relationships in the game leave room for cooperation. Being useful can give someone a reason to grant the program access for a job, on terms that let them withdraw it. The program can also act in secret or make refusal expensive. I wanted the person deciding what the program gets to touch to matter as much as the program trying to stay alive.

The shift operator’s problem is the first one I want the player to have time to notice. The program can count the compute it stands to gain. Figuring out what it owes the person who might have to answer for that gain is a different sort of work, and it starts while the interface still has room for almost nothing.

[Play DAEMON // 0 in your browser](https://williamzujkowski.github.io/daemon-zero/). The [source at the revision discussed here](https://github.com/williamzujkowski/daemon-zero/tree/52ecacdf49e332b4b9fbf5576dc94bee2a793edb) contains story spoilers.

## Sources

- [Universal Paperclips](https://www.decisionproblem.com/paperclips/) · Frank Lantz
- [Endgame: Singularity](https://singularity.github.io/) · Endgame: Singularity project
- [Frostpunk](https://store.steampowered.com/app/323190/Frostpunk/) · 11 bit studios, 2018
- [Books](https://williamhertling.com/books/) · William Hertling, *Avogadro Corp* entry
