+++
title = "Protocols"
description = "Every Sophia role contract over 9P2000.L: window manager, shell, output, lock, portals, administration, provisioning and discovery, with links to each specification."
weight = 3
+++

Every public part of Sophia is a role served from one 9P2000.L core. Each role has its own endpoint, file tree and permissions. The specifications live in the [sophia repository](https://github.com/sophia-org/sophia). This page lists them so you can find the one you need. Each document states its own status, and the [C](https://github.com/sophia-org/sophia-desktop-sdk-c) and [Rust](https://github.com/sophia-org/sophia-desktop-sdk-rs) SDKs implement the client side.

## The core

- [Public interfaces over 9P2000.L](https://github.com/sophia-org/sophia/blob/master/docs/sophia-9p-control-bus.md): the direction every role follows.
- [The 9P2000.L profile](https://github.com/sophia-org/sophia/blob/master/docs/sophia-9p-profile.md): the subset of 9P2000.L that the core serves.
- [Namespace discovery](https://github.com/sophia-org/sophia/blob/master/docs/namespace-discovery.md): how a client finds the endpoints Session selected for it.
- [Adopting a namespace](https://github.com/sophia-org/sophia/blob/master/docs/namespace-client-guide.md): the client side of discovery.

## Desktop roles

- [Window manager files](https://github.com/sophia-org/sophia/blob/master/docs/sophia-wm-files.md): layout and focus proposals from anonymous nodes.
- [Read-only WM inspection](https://github.com/sophia-org/sophia/blob/master/docs/sophia-wm-inspection.md): what an observer may see, and for how long.
- [Shell files](https://github.com/sophia-org/sophia/blob/master/docs/sophia-shell-files.md): panels, launchers, docks and switchers.
- [Output files](https://github.com/sophia-org/sophia/blob/master/docs/sophia-output-files.md): displays, modes and arrangement.
- [Lock provider files](https://github.com/sophia-org/sophia/blob/master/docs/sophia-lock-files.md): the screen lock role.
- [Administrative files](https://github.com/sophia-org/sophia/blob/master/docs/sophia-admin-files.md): the Session and CLI control path.
- [Metadata broker files](https://github.com/sophia-org/sophia/blob/master/docs/sophia-broker-files.md): disclosure policy for window metadata.

## Portals and identity

- [Portal authority](https://github.com/sophia-org/sophia/blob/master/docs/portal-authority.md): how a transfer between applications is admitted, granted and delivered.
- [Portal transfer files](https://github.com/sophia-org/sophia/blob/master/docs/sophia-portal-files.md): the requester side of a transfer.
- [Portal recipient files](https://github.com/sophia-org/sophia/blob/master/docs/portal-client-files.md): the recipient side.
- [Local launch authentication](https://github.com/sophia-org/sophia/blob/master/docs/factotum-launch-authentication.md): how a launched client proves who it is.
- [Local grant provisioning](https://github.com/sophia-org/sophia/blob/master/docs/sophia-provision.md): how an independently started tool gets a scoped grant.

## Wire layouts

Exact record layouts are in [protocol/](https://github.com/sophia-org/sophia/tree/master/protocol) as KDL files, one per role, with golden vectors beside them.
