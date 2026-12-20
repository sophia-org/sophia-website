+++
title = "Who is driving the desktop?"
description = "OpenAI Skydive and tools like it can run a whole desktop. X11 allowed that for thirty years, and Wayland made it hard. Sophia treats a remote person or an agent as a 9P client with its own identity and grants that can be taken back."
date = 2026-12-20
[taxonomies]
tags = ["9p", "agents", "x11", "security", "openai-skydive"]
[extra]
author = "niltempus"
+++

On December 14, OpenAI released Skydive. It lets ChatGPT run a Mac while you watch. According to the reports, OpenAI Skydive watches the screen as live video, moves the pointer, and types. It gives control back when you move the mouse, and it asks before it does something risky, such as sending a message.

Skydive will not be the last tool of this kind. The next ones will come from other companies and run on other systems.

So a desktop can no longer ask whether a program will drive it. It has to ask a better question: what does the desktop know about the program that is driving?

## X11 could always do this

None of this is new on X11. Since the early 1990s, an extension called XTEST has let one program press keys and move the pointer for another. A request called `GetImage` reads the screen. Tools such as `xdotool`, `x11vnc`, and `ssh -X` are built on these parts. So is every test tool and screen reader that uses them. Together they have driven X desktops for about thirty years, on one machine or across a network.

XLibre keeps that server alive today. An agent pointed at an X display needs nothing the protocol does not already offer.

The cost is well known. A classic X server gives every program the same power and asks no questions. Any program that can connect can read every window, record every key, and type into anything, including your password prompt. The server cannot tell a screen reader from a keylogger, because it never asks who is connected.

## Wayland took the ability away

Wayland fixed that problem by leaving the ability out. A program sees its own windows and its own input. The core protocol has no way to press a key for another program or to read the screen.

People still needed those things, so they came back in pieces:

- Some compositors add their own protocols for a virtual pointer and keyboard.
- Desktop portals share the screen and offer remote control through PipeWire.
- Some desktops support a library called libei.
- `ydotool` goes around all of it and feeds input to the kernel as root.

Which of these work depends on the compositor you run. The portal path also expects a person at the screen to click a dialog. That does not fit a machine you are not sitting at. It does not fit an agent that should get one window and nothing else.

The rules ended up in the wrong place both times. X11 put them nowhere. Wayland left them to each compositor, and each compositor chose differently.

## What Sophia does

Sophia keeps the ability and adds the rules. This is the design I am building now.

Sophia has its own X server, written from scratch. Each X program stays inside the namespace that admitted it. XTEST is present but off by default, and only an administrator can turn it on.

Everything else uses 9P. Skydive and tools like it work from the outside. They look at pixels and move the pointer, and the safeguards live inside the agent. It stops when you touch the mouse. It asks before a risky step. Those are good manners, but they are the agent's manners. Sophia puts the limit in the desktop, where it holds whether the agent behaves or not.

On Sophia, a remote person or an agent is an ordinary client of the [one 9P core](@/blog/one-9p-core.md). It connects under its own identity. The server builds a file tree for it from its grants. The client can do what the files in that tree allow. It cannot reach anything else, because nothing else is there.

- **Each power is a separate grant.** Reading status, running commands, capturing the screen, using the clipboard, and sending input are five different grants. Holding one gives you none of the others. For example, a program that is allowed to take a screenshot of one display can do that and nothing more. It cannot type.
- **Input goes to one window.** A grant names one namespace. The client writes key, button, and pointer records to a file for one window, using that window's own coordinates. Suppose the focus moves, another window covers the spot, or the screen locks before the record takes effect. Sophia cancels the record. It never sends it somewhere else.
- **Injected input is labeled.** Sophia marks it as synthetic and gives it a device of its own. The journal records which grant sent it and what happened. It does not record what was typed.
- **Locks and passwords are off limits.** Locking shuts off injected input before anything else changes. An agent cannot unlock the screen, answer a trusted prompt, or enter a password.
- **A grant ends with the person who gave it.** A lock clears every grant. So does a person taking over at the keyboard, and so does losing the connection that gave the grant. Nothing comes back automatically.

Sophia treats remote people differently from agents. Each person is approved by name and connects over SSH with a key from a known device. The connection lands on a relay that speaks 9P and nothing else.

If the desktop is locked, that person can ask for a remote-only session. They must sign in again, and the sign-in counts for that one connection only. The physical displays stay covered, and the local keyboard still talks only to the lock screen. If someone walks up to the machine and signs in, the remote session ends.

Agents stay off until the session's owner turns them on. When the owner's session ends, the agents are turned off with it.

## What this does not promise

Grants limit which windows an agent can reach. They do not limit what those applications can do.

An agent that can type into your terminal is you. It has your files and your keys. A browser with your accounts signed in is no different. Grants decide which windows an agent gets and for how long. They cannot make a powerful application harmless.

If you do not fully trust an agent, give it a desktop of its own, with a separate namespace and a separate account. Sophia's namespaces are built so that this is a normal setup and not a special mode.

Grants also cannot stop someone from fooling an agent. An agent like OpenAI Skydive reads whatever is on the screen, and a web page can give it instructions as easily as you can. A grant limits what a fooled agent can touch. It does not make the agent harder to fool.

Screen capture and the clipboard let data leave the machine. Once bytes are delivered, nobody can take them back. And covering the display does nothing about the speakers.
