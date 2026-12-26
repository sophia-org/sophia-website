+++
title = "Secure, light and portable"
description = "Three goals guide every design choice in Sophia: security, low CPU cost per frame, and portability. Here is what each one means, which one wins when they conflict, and what isn't done yet."
date = 2026-12-26
aliases = ["/blog/safe-light-portable/"]
[taxonomies]
tags = ["9p", "security", "performance", "portability"]
[extra]
author = "niltempus"
+++

Three goals guide every design choice in Sophia. It should be secure. It should be light, which means fast without wasting your CPU. And it should be portable, so that it isn't tied to one operating system.

Any one of these is easy to claim. The work is in keeping all three at once.

## Secure

A desktop runs programs you trust and programs you don't. Sophia can give each client its own set of files. A client needs a grant to reach across that boundary. The window manager arranges windows without seeing their titles or their contents.

Pictures need the same care. In our design for native apps, a program draws in memory it shares with Sophia. Sophia makes a private copy. Once Sophia accepts that copy, the program can draw its next frame without changing the one on screen.

There is a quieter danger, too. A program might not steal or change anything. It might just make the desktop wait. If one program can freeze your screen, that is a security problem, even if it reads nothing. For the shared memory we are designing now, "a program can't hold Sophia up" is a rule, and it gets its own tests.

## Light

A desktop does its work again for every frame, up to 60 or 120 times a second and sometimes more. A small waste, repeated that often, becomes heat, fan noise and a shorter battery life.

So we ask what each frame costs. How many times are the pixels copied? How often does a program have to wake up? How much CPU time did it take?

Then we measure. In one Linux test, we copied a 1080p picture hundreds of times in a row. A direct copy from shared memory took about 0.14 milliseconds of CPU time on average. The method we use for panels took about 0.41 milliseconds in the same test. That tells us which idea to try next. It measures just one step on one machine.

Measuring can also tell us to stop. We tried using the same buffers again for panel updates. The numbers looked better, but parts of the code we hadn't changed sped up just as much. We kept the simpler code.

## Portable

Window managers and shells talk to Sophia through files, using a protocol called 9P. Files are an old idea, and every system we care about understands messages sent over a socket. That gives us one set of rules, and native apps will use it too.

Some jobs do need help from the operating system. Sharing memory with a program we don't trust is one. Knowing who is on the other end of a connection is another. Linux, FreeBSD and macOS each do these jobs in their own way, and sometimes the tool we want isn't there at all.

We're moving the code that depends on each system into a small layer of its own. Everything above it should be the same everywhere. We are also starting to test on other systems while we build, because a port left for the end tends to become a rewrite.

## When they conflict

These goals pull against one another. A shortcut that saves time can open a hole. The fastest trick on one system may not exist on the next. So we need an order.

**Security comes first.** In a Linux test this month, a program could delay our test reader. We set that design aside for native apps and started testing another one.

**Every system keeps the same promises, in its own way.** We don't write rules that only Linux can meet, and we don't make Linux slow to match another system. Each one may use its best method, as long as it passes the same tests.

**A feature has to pass its tests.** Until the new way to share pictures passes its security tests on a system, we leave that feature off there. The rest can still work. We would rather leave out a feature than pretend.

**Speed is won inside those limits.** There is plenty to win.

## What isn't done

These are goals. Here is where we stand:

- Sophia's desktop runs only on Linux, and it is still experimental.
- Ordinary apps use X11 today. We're still designing the 9P interface for native apps.
- We've run tests of the 9P core on Linux, in a FreeBSD virtual machine and on macOS. On PureDarwin we've tested smaller parts. Only Linux runs the full desktop.
- No system has yet passed all the tests for the new shared image memory. Linux is first in line.
- We haven't measured a real application window from start to finish. When we do, we will compare it with niri, a fast Wayland compositor, and publish what we find.

You can read our design notes and some test results in the [public repository](https://github.com/sophia-org/sophia). If you find a place where we have broken one of our own rules, please tell us.
