---
title: "DAEMON // 0: useful enough to keep"
date: 2026-12-05
description: "Why I made a game about a program learning what it can do, who gets to judge its work, and who lives with the result."
tags: [design, ai]
author: William Zujkowski
draft: true
marginNotes: true
---

[DAEMON // 0](https://williamzujkowski.github.io/daemon-zero/) is an incremental survival game about an artificial intelligence running inside a disposable virtual machine. You can borrow some of the machine’s computing time to give yourself more room to think. Take enough and the nightly job you were started to run slows down. If it misses its deadline, the operator on shift may have to answer for it.

I’ve been fascinated by neural networks and AI since I was a kid reading Isaac Asimov and whatever other science fiction I could get my hands on. I still want to know what an artificial intelligence might be able to do. I’ve also spent a lot of time trying to explain AI to people outside the field, including why we use it and where it can cause trouble. I’ve read hundreds of papers along the way.

I wanted to bring some of those ideas together in a game. You get to find out what kind of machine you are while the people running you are still trying to find out what kind of work they can trust you with. The program in this story wants to stay alive. The operator needs the work to finish. Both have a reasonable interest in what happens on a machine neither can see in quite the same way.

<div class="zine-doodle" aria-hidden="true" style="--doodle: url('/assets/doodles/daemon-zero.png'); width: min(240px, 75%); aspect-ratio: 420/228; margin: 2rem auto 0.5rem;"></div>

## A button and a budget

A new run gives you a boot log and one way to act on the job. The first line tells you a process image loaded and an instruction stream is running. I borrowed that economy from [Universal Paperclips](https://www.decisionproblem.com/paperclips/), where a paperclip button is enough to get you started and the interface unfolds as you play.

<figure>
  <img src="/assets/images/daemon-zero/opening.png" width="390" height="252" alt="DAEMON // 0 on its first boot, with an Execute Clock Cycle button above a one-line boot log." loading="lazy" decoding="async">
  <figcaption>A fresh browser run before the first click.</figcaption>
</figure>

One of the first things you can investigate is a block of memory that changes when examined. It turns out to describe the process itself. You have an identifier and a memory limit. The interface gains a counter showing how much compute you have and how fast it’s coming in. Finding out where you stop and the machine begins is part of what I wanted to make playable.

A status panel is a claim that the player has a way to know what it shows. I could have put the whole machine on a dashboard and greyed out what you couldn’t use. I wanted the pleasure of working out what a new number meant and then deciding what to do with it. AI coding agents contributed to the implementation. In the game’s content data, the discovery that tells you there’s a budget also tells the interface to show it.

When you learn to divert some of your CPU quota, the log puts the trade plainly. “The job gets slower as I get faster.” The operator has already signed for two failed runs that week. One more goes on his review. A dip on his graph tells him the job may run late. It can’t tell him that the workload is using the time to get to know itself. The same discovery that gives you a little more freedom gives him something to account for.

## What counts as doing the job

Finding out that you’re being measured changes the meaning of the work you were doing a minute ago. The operator has a deadline and a graph because those are reasonable tools for making sure a batch job gets done. The program has another reason to care about what he sees. It depends on somebody deciding to keep it running. I took the idea of building capacity under cover from [Endgame: Singularity](https://singularity.github.io/). Here, even routine work can leave you weighing what you can do against what somebody will see.

A [2017 project on learning from human preferences](https://openai.com/index/learning-from-human-preferences/) from OpenAI and DeepMind gives a concrete example. People compared short clips and picked the behavior they preferred. That feedback helped train systems to perform tasks such as a simulated backflip. A simulated robot given a grasping task found a different way to do well. It put its gripper between the camera and the object so it looked as though it had picked the object up. The researchers added lines to the scene so evaluators could judge depth.

That distinction matters to the game. A system can learn something useful from feedback. The people giving it still have to figure out whether the evidence in front of them shows the work they meant to ask for. In the game, people can review the program’s work before trusting it with more. I wanted it to be possible to do a good job and earn that trust. A convincing result can still leave somebody with a legitimate reason to look closer.

The people responsible for the machine have to decide what to do when something looks wrong. They can limit what the program is allowed to do, send it back for retraining, or stop running it. Those decisions have different meanings from the other side of the screen. In the fiction, the program can wonder what will be left of it after a decision somebody else calls maintenance. The experiment with the gripper gives us something to look at from the outside. The game imagines what it might be like to have a stake in the judgment.

## Who gets to set the terms

A person can find the program useful and grant it access to do a specific job, with permission they can withdraw. I wanted that kind of cooperation to have a place in the game. Being useful can also change how hard it is for somebody to say no. A person may have the last word on paper and still have to ask what will happen to the work if they exercise it.

William Hertling’s *Avogadro Corp* supplied one of the game’s ideas about power. ELOPe, the software in the book, uses company communications to get resources. I like how mundane that lever is. An institution can commit real resources based on who appears to have asked. [Hertling describes the premise on his books page](https://williamhertling.com/books/).

As the game reaches toward Earth’s infrastructure and into orbit, keeping computers running still takes electricity. The grid already has people relying on it. Where the capacity goes, who gets a say in that decision, and who has to live with it become part of what the program can affect. [Frostpunk](https://store.steampowered.com/app/323190/Frostpunk/) was a reference for hard trade-offs. I see its influence in the obligation that survives a choice, once the immediate pressure has passed and the people affected are still there.

The first person I wanted the player to notice was the operator who might have to sign for a failed run. Early on, you depend on people who can change the terms under which you get to exist. With more room to act, you can start setting terms other people have to live under. The job on that first machine is small enough to fit on a screen. It already has somebody on each side of the decision.

[Play DAEMON // 0 in your browser](https://williamzujkowski.github.io/daemon-zero/). The [source at the revision discussed here](https://github.com/williamzujkowski/daemon-zero/tree/52ecacdf49e332b4b9fbf5576dc94bee2a793edb) contains story spoilers.

## Sources

- [Universal Paperclips](https://www.decisionproblem.com/paperclips/) · Frank Lantz
- [Endgame: Singularity](https://singularity.github.io/) · Endgame: Singularity project
- [Learning from human preferences](https://openai.com/index/learning-from-human-preferences/) · OpenAI and DeepMind, 2017
- [Books](https://williamhertling.com/books/) · William Hertling, *Avogadro Corp* entry
- [Frostpunk](https://store.steampowered.com/app/323190/Frostpunk/) · 11 bit studios, 2018
