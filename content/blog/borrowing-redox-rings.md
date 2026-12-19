+++
title = "Borrowing Redox's Rings"
description = "Why qualifying Sophia clients will switch from a socket to two shared-memory message rings, an idea borrowed from Redox."
date = 2026-12-18
[taxonomies]
tags = ["9p", "transport", "performance"]
[extra]
author = "niltempus"
+++

On December 16 we made a decision about how programs on your computer will talk to Sophia. They will still start the way they do now, over an ordinary connection called a socket. But programs that qualify will then switch to something faster: two small shared message queues, one for each direction. We copied the idea from [Redox](https://www.redox-os.org/), an operating system written in Rust. This post explains why.

## Two old ideas

Sophia grew out of Plan 9, an operating system that Bell Labs built in the 1980s and 1990s. Plan 9 had a simple rule: every service is a set of files. To ask a service to do something, you write a line to one of its files. To find out what it's doing, you read another. Sophia's window manager, its screen lock, and its panels all work this way. Each one speaks the same small protocol, called 9P.

Redox learned from Plan 9 too. Its own documentation calls its design "largely inspired by Plan 9." In Redox, a program opens a service by name, much as it would open a file. Redox doesn't go all the way, though. It doesn't use 9P, and it doesn't keep Plan 9's habit of giving each service one file for commands and a separate one for its state. Sophia keeps both.

When we read Redox's code, we found our own design looking back at us. Redox looks up a name when a program first connects, not on every message. After that the program holds a handle to the service and uses it directly. Redox can also give a program a smaller view of the system. Its audio service, for example, opens the sound hardware first and then gives up nearly everything else it could see. It can still play sound, because it is still holding the one thing it needs.

Sophia already worked this way. It checks who a program is when the program connects, decides what that program may see, and sets all of this up before the first frame is drawn. Reading Redox sharpened two of our rules. First, knowing the name of something is not the same as being allowed to use it. Second, a request should mean the same thing on every operating system, even when the machinery underneath is different. Linux, the BSDs, and Redox each move memory and wake programs in their own ways. Sophia should be able to use the best way each one offers without changing what any request means.

## Why sockets cost time

A socket works like a phone line between two programs. Every message goes through the operating system's kernel, and every message can wake up the program on the other end. One message is cheap. But a panel on your screen may trade messages with Sophia sixty times a second, all day long, and that adds up.

Redox found a cheaper way. Two programs share a small piece of memory laid out as a ring of slots. One program writes messages into the slots, and the other reads them out. Because both programs can see the same memory, the messages themselves never pass through the kernel. Only a wake-up call does, and only when one is needed. When a program runs out of work, it marks itself as waiting, checks the ring one last time, and goes to sleep. The other side wakes it only if it is actually asleep.

Redox reported that this made some of its file operations about fourteen times faster. We didn't expect anything like that. Those tests measured a different kind of work, and Redox had changed its kernel at the same time.

## What we measured

We tried the rings first on a panel, because a panel talks to Sophia on every frame. Our first version rang a doorbell to wake the other side after every batch of messages. It lost to the plain socket in every test. The second version rang only when the other side was asleep, and that one won.

Then we tested the second version against the socket Sophia was already shipping. We ran 24 pairs of tests and wrote down the rules for passing before we started. The rings saved 1.9 percent of the processor time that the panel and Sophia used together, about 17 millionths of a second per frame. Twenty of the 24 pairs favored the rings. Frames reached the screen about as quickly as before.

The saving didn't fall evenly. The panel did less work, but Sophia did a little more. An idle desktop also used slightly more processor time, right up to the limit we had set. And we measured a simple test panel, not the panel I use every day.

A 1.9 percent gain wouldn't be worth a new kind of connection for one panel. What made it worth doing was the chance to build it once and let every part of the desktop use it.

## What we decided

Shared rings will become the standard way for programs written for Sophia to talk to it when both run on the same computer. The libraries those programs are built on will make the switch on their own, so a program doesn't need to know which path it is using. Every connection gets its own pair of rings. No two programs share them.

The socket isn't going away. Every program still starts on it, proves who it is, and uses it to show that it is still alive. Programs that only know how to use the socket will keep working. If the switch to rings fails cleanly, the program keeps going on the socket. If something breaks after the switch, that connection closes, and the program starts over with a fresh check.

Using the rings gives a program no new powers. In particular, it gets no access to images. Pictures still travel on their own checked path, as they always have.

We also decided how to borrow from Redox. We will take the smallest piece we can use, pin it to an exact version, and keep all of Sophia's safety checks outside it. Right now Redox's code needs an experimental version of Rust and doesn't fit the layout our panel already uses, so for now we keep our own version of the rings and follow Redox's methods and tests. Before each release we will review what Redox has changed and decide, change by change, what to bring over. C programs get their own version of the rings, so they never need Rust.

## Where things stand

The rings are built. The panel already uses the first version. The general version is now part of Sophia and of both its Rust and C libraries. Separate Rust and C test programs passed fifty isolated tests, including ones that fed them damaged or forged setup messages to make sure they refused.

The rings are now the default in Sophia's source code. The first programs to get them are read-only tools that watch the desktop, each with its own grant, on 64-bit Linux. Each library now has one call that such a tool makes once, right after it logs in. That call opens what the tool asked for and moves the connection onto the rings when it can, with no setting to change. If the rings aren't offered, if the computer can't use them, or if Sophia says no, the tool stays on the socket and keeps working. The whole decision takes no more than three seconds.

We made this choice knowing the measurements weren't perfect. On a real desktop the rings met our limits for how quickly frames reach the screen. In our latest test they also cleared the limit for total processor time and the one for Sophia's share. They missed the limit for the program's own share, and one test came in well above the rest. We decided to go ahead anyway. Redox is putting steady work into its rings and the shared memory behind them, and every improvement they make is one we can review and bring over. If we waited for perfect numbers on our own, we would be doing that work alone. We will keep measuring as we go.

None of this has reached anyone's desktop yet, because no installed release has switched. It will arrive in a coming release of Sophia and its libraries.

When it does, you won't see a difference. A program will connect, prove who it is, and, if it qualifies, move its messages onto a pair of rings that no other program can read. It will see the same files and have the same permissions either way. That was the point.

The full reasoning is in the [transport decision](https://github.com/sophia-org/sophia/blob/master/docs/notes/decisions/y69ygle3-make-redox-aligned-rings-the-standard-local-9p-transport.md), and the CPU limit we haven't met yet is recorded in the [rollout note](https://github.com/sophia-org/sophia/blob/master/docs/notes/milestones/8y3bqv9n-separate-the-inspection-transport-default-from-panel-cpu-qualification.md).
