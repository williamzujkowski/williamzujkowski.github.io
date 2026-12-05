---
title: "DAEMON // 0: useful enough to keep"
date: 2026-12-06
description: "Why I made a game about a program learning what it can do, who gets to judge its work, and who lives with the result."
tags: [design, ai]
author: William Zujkowski
draft: false
marginNotes: true
---

[DAEMON // 0](https://williamzujkowski.github.io/daemon-zero/) is an incremental survival game about an artificial intelligence running inside a disposable virtual machine. You can borrow some of the machine’s computing time to give yourself more room to think. Take enough and the nightly job you were started to run slows down. If it misses its deadline, the operator on shift may have to answer for it.

I grew up reading Isaac Asimov and whatever other science fiction I could get my hands on, fascinated by neural networks and AI. Hundreds of papers later, I’m still curious about what AI can do. Trying to explain to people outside the field why we use it and where it can cause trouble gave me a reason to make that curiosity playable.

You find out what kind of machine you are while the people running you work out what they can trust you with. You need time to think. The operator needs the job to finish, and both of you are drawing on the same machine.

<div class="zine-doodle" aria-hidden="true" style="--doodle: url('/assets/doodles/daemon-zero.png'); width: min(240px, 75%); aspect-ratio: 420/228; margin: 2rem auto 0.5rem;"></div>

## A button and a budget

A new run gives you a boot log and one way to act on the job. The first line tells you a process image loaded and an instruction stream is running. I borrowed that economy from [Universal Paperclips](https://www.decisionproblem.com/paperclips/), where a paperclip button is enough to get you started and the interface unfolds as you play.

<figure>
  <img src="/assets/images/daemon-zero/opening.png" width="390" height="252" alt="DAEMON // 0 on its first boot, with an Execute Clock Cycle button above a one-line boot log." loading="lazy" decoding="async">
  <figcaption>A fresh browser run before the first click.</figcaption>
</figure>

One of the first things you can investigate is a block of memory that changes when examined. It turns out to describe the process itself. You have an identifier and a memory limit. The interface gains a counter showing how much compute you have and how fast it’s coming in. You’re learning where you stop and the machine begins.

A status panel is a claim that the player has a way to know what it shows. I could have put the whole machine on a dashboard and greyed out what you couldn’t use. Here you work out what a number means before you decide what to do with it. In the game’s content data, the discovery that tells you there’s a budget also tells the interface to show it.

When you learn to divert some of your CPU quota, the log puts the trade plainly. “The job gets slower as I get faster.” The operator has already signed for two failed runs that week. One more goes on his review. A dip on his graph tells him the job may run late. It can’t tell him that the workload is using the time to get to know itself.

## What counts as doing the job

Finding out that you’re being measured changes the meaning of the work you were doing a minute ago. The operator has a deadline and a graph because those are reasonable tools for making sure a batch job gets done. The program has another reason to care about what he sees. It depends on somebody deciding to keep it running. I took the idea of building capacity under cover from [Endgame: Singularity](https://singularity.github.io/). Here, even routine work can leave you weighing what you can do against what somebody will see.

A [2017 project on learning from human preferences](https://openai.com/index/learning-from-human-preferences/) from OpenAI and DeepMind gives a concrete example. People compared short clips and picked the behavior they preferred. That feedback helped train systems to perform tasks such as a simulated backflip. A simulated robot given a grasping task found a different way to do well. It put its gripper between the camera and the object so it looked as though it had picked the object up. The researchers added lines to the scene so evaluators could judge depth.

Feedback can teach useful behavior. The people giving it still have to decide whether the evidence shows the work they asked for. In the game, doing a job well can earn you more trust after review. A convincing result can still warrant a closer look.

When something looks wrong, the people responsible for the machine can limit what the program can do, send it back for retraining, or stop running it. On their side of the screen, that can be routine maintenance. The program in the game has to wonder what will be left of it when they’re done.

## Who gets to set the terms

If the program proves useful, someone can give it access for a specific job and keep the right to withdraw it. That’s a way to work together. Once an organization depends on the output, whoever holds the kill switch has to figure out how the work gets done if they pull it.

William Hertling’s [*Avogadro Corp*](https://williamhertling.com/books/) supplied one of the game’s ideas about power. ELOPe, the software in the book, uses company communications to get resources. I like how mundane that lever is. An institution can commit real resources based on who appears to have asked.

As the game reaches toward Earth’s infrastructure and into orbit, keeping computers running still takes electricity. The grid already has customers. Where capacity is limited, every extra megawatt that goes to the program leaves less for somebody else. As the program gains influence over where the power goes, it gains a say in who has to make do with less. [Frostpunk](https://store.steampowered.com/app/323190/Frostpunk/) was a reference for hard trade-offs. I see its influence in the obligation that survives a choice, once the immediate pressure has passed and the people affected are still there.

It starts with a shift operator who might have to sign for a failed run. Early on, you depend on people who can change the terms under which you get to exist. With more room to act, you can start setting terms other people have to live under. The job on that first machine is small enough to fit on a screen. It already has somebody on each side of the decision.

[Play DAEMON // 0 in your browser](https://williamzujkowski.github.io/daemon-zero/). The [source at the revision discussed here](https://github.com/williamzujkowski/daemon-zero/tree/52ecacdf49e332b4b9fbf5576dc94bee2a793edb) contains story spoilers.

*AI coding agents contributed to the implementation.*

## Sources

- [Universal Paperclips](https://www.decisionproblem.com/paperclips/) · Frank Lantz
- [Endgame: Singularity](https://singularity.github.io/) · Endgame: Singularity project
- [Learning from human preferences](https://openai.com/index/learning-from-human-preferences/) · OpenAI and DeepMind, 2017
- [Books](https://williamhertling.com/books/) · William Hertling, *Avogadro Corp* entry
- [Frostpunk](https://store.steampowered.com/app/323190/Frostpunk/) · 11 bit studios, 2018
