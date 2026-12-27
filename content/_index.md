+++
title = "Sophia by niltempus"
template = "index.html"
+++

# Sophia by niltempus

**A portable display server.**

Sophia is a secure display server inspired by Plan 9, built to run on more than one operating system and starting with Linux. It has atomic display transactions, a namespace for every client, and a native X11 server. Window managers, panels, the screen lock and the rest of the desktop all talk to Sophia over one file protocol, 9P. Each client sees only the files it has been granted, and it proves who it is when it connects.

I started Sophia because I didn't like either of the usual choices. A traditional compositor puts layout, drawing, input routing and panels in one process, so when the window manager crashes, your session and every open application go down with it. X11 avoids that trap and falls into another: any client can read any other client's windows, clipboard and keystrokes. Sophia keeps layout policy out of the compositor, and it keeps clients from reading each other's data.

---

## The shape

```text
  X11 clients            9P clients: window manager · shells · output
        │                lock · administration · inspection · agents
        ▼                         │
  ┌───────────────┐         ┌────────────────┐
  │  X AUTHORITY  │         │  ONE 9P CORE   │
  │  native X11   │         │  9P2000.L      │
  │  frontend     │         │  one export    │
  │               │         │  per role      │
  └───────┬───────┘         └───────┬────────┘
          └────────────┬────────────┘
                       ▼
   ┌───────────────────────────────────────┐
   │      PROTOCOL AUTHORITY CONTRACT      │
   │   transactions in, routed input out   │
   └───────────────────┬───────────────────┘
                       ▼
   ┌───────────────────────────────────────┐
   │             SOPHIA ENGINE             │
   │ scene · commits · rendering · scanout │
   └───────────────────┬───────────────────┘
                       ▼
   ┌───────────────────────────────────────┐
   │               DRM / KMS               │
   └───────────────────────────────────────┘
```

Engine sits at the bottom. It owns the input devices, the scene graph, rendering and the display, and it doesn't speak any client protocol. It accepts transactions that have already been checked, and it sends back input, results and changes to the display layout.

Above Engine are the frontends. The X authority is Sophia's X server. It accepts X11 connections, keeps each client's resources inside its namespace, checks every request, and turns whatever passes into transactions for Engine. A native 9P frontend will do the same job for applications written for Sophia. Both will reach Engine through one shared contract. That contract isn't written yet.

The desktop roles sit beside them on the 9P core: window manager, shells, output, screen lock, factotum (which holds keys and proves identity), read-only inspection, and portals. Each role is a small file tree. You send a command by writing a line to its `ctl` file, and you read its state as a line from its `status` file. The window manager and shells run at frame rate, so their traffic stays in compact binary records. Administration and the metadata broker moved over last, in November, and their old role-specific protocols are retired.

Here's what happens when a window changes. The application draws, and its frontend translates and checks the request. The window manager sees an anonymous node and proposes where it should go. Engine checks the proposal, commits the new geometry and pixels together, and flips the page, so you never see a frame where one has arrived without the other.

---

## Namespaces

A namespace is everything a connection can reach. When a client connects, it proves its identity through factotum, and that identity holds for as long as the connection lasts. The server builds the client's file tree from the identity and whatever it has been granted. The client can't build the tree or change it. Then the server checks every step: connecting, walking to a path, opening a file, and every read or write after that. Hiding a path doesn't protect anything; the server's check does.

```text
          9P attach                       X11 admission
   factotum + launch record          socket + session cookie
                    └────────────┬────────────┘
                                 ▼
              admission context, fixed per connection
                                 ▼
           tree composed from identity and grants
                                 ▼
   ┌───────────────────┐  portal grant  ┌───────────────────┐
   │ Namespace A       │ ─────────────▶ │ Namespace B       │
   │ shared            │  (only edge)   │ confined          │
   └───────────────────┘                └───────────────────┘

   The recipient acts: a 9P bind (revoked, the open file
   answers ESTALE) or a translation into X terms.
```

That makes shared and confined sessions two different recipes rather than two different code paths. A trusted terminal and a confined browser get different trees. The browser can't name or read the terminal's windows, and any lookup that crosses namespaces fails.

## How a paste gets through

I can copy text in a confined browser and paste it into a terminal in another namespace. Both programs still speak X11. Sophia's X server asks the portal service over 9P whether the terminal may receive this paste. In the installed test, both the clipboard and PRIMARY worked. The portal refused a clipboard transfer in the other direction.

```text
Browser   →   X authority   →   Portal checks policy
                                  │
Terminal  ←   X authority   ←─────┘
```

The [portal design](@/docs/architecture.md#target-portal-architecture) gives native clients a route through the C and Rust libraries. The same permission checks apply whether 9P runs over a socket or a pair of local shared-memory queues. Portal connections use sockets today. The queues are under test.

Screen capture uses the same grant system. A client asks for one output and reads its screenshot over 9P. Locking the screen or changing the display cuts off old grants. In a five-minute test with mirrored displays, all 32 captures succeeded.

---

## X11 first, 9P native

X11 isn't a compatibility layer here. It's a full frontend with its own checks. X clients keep their socket, DRI3 and shared memory, and none of the 9P work changes anything for them.

New software takes the 9P path. Window managers, shells, services and, later, applications written for Sophia talk to the core and get their own file trees.

## Agents and remote control

Agents and remote operators are ordinary clients on the 9P path, each with its own identity. They read status files, write one-line commands and ask for grants like anyone else. Sophia builds no special powers for them. Observer, operator and driver are three separate sets of grants, not levels, and none of them includes another. Any grant can be revoked.

This is still in development. Private trials work in disposable desktops, including one over SSH, but an ordinary login issues no operator grants yet. [Who is driving the desktop?](@/blog/who-is-driving.md) explains the design and what it doesn't promise.

## Wayland and Plan 9

Wayland could run on the same contract, but it isn't on the roadmap. Someone could write a Wayland layer as a 9P client of the application frontend and carry its clients as sub-identities. I'll only write one myself if I run out of other options.

Sophia doesn't take everything from Plan 9. It has no draw protocol, because Engine already does the drawing; it doesn't treat kernel mounts as a security boundary; and its protocol replies never carry file descriptors. What it borrows is the namespace and the small file interface, laid over a compositor that commits whole frames.

---

## What you get

A confined browser can send the terminal a paste without gaining access to its windows or keystrokes. If a shell or the window manager crashes, Engine keeps the last frame on screen while the supervisor restarts it.

Every request meets the same checks, whether it arrives over X11 or 9P. Identity is fixed when the client connects, and its tree limits what it can reach. The interface is small enough that a shell script can drive the desktop by reading the discovery file and writing lines to `ctl` files.

## Status

The X authority and Engine run my desktop every day. The desktop roles share the 9P core, including administration, the metadata broker and portals. Clipboard, PRIMARY and screen capture have passed installed tests. Drag-and-drop, file and URI handoff, trusted prompts and notifications are still in development, as is agent and remote control. The general 9P application frontend and the shared contract between frontends and Engine are still planned.

---
