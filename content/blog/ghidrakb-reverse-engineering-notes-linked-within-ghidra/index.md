---
title: "GhidraKB: Reverse Engineering notes linked within Ghidra"
date: 2026-12-23T13:26:29-05:00
draft: false
description: "GhidraKB is a free and open-source Ghidra extension that puts a complete documentation system inside the CodeBrowser, with notes linked to your functions, addresses and datatypes."
tags:
  - Reverse Engineering
  - Ghidra
  - AI/LLM
authors:
  - name: Nicholas Sparks
    link: https://github.com/NicholasSparks01
    image: https://github.com/NicholasSparks01.png
---

{{< figure src="logo.png" alt="A red dragon curled around a burning book" width="240" >}}

Reverse Engineering a compiled application is a complex process. As you start working through a binary, you gather knowledge about functions, data structures, protocols, and the behavior of the app itself, which requires technical deep-dives that, with enough time, can be hard to track.

<!--more-->

Current note-taking apps are proven ways of capturing this knowledge, however, they all suffer from one fundamental flaw.

They are *disconnected* and *uni-directional*, meaning all the notes point to Ghidra, and nothing within Ghidra can point to your notes. It's this lack of connectivity which makes it particularly hard to get into an efficient tempo with creating, appending, connecting, and correcting notes. In my experience, it's a constant annoyance that only gets worse as a project grows.

Despite this, I'm not going to ignore the fact that Ghidra already has some built-in methods to document how your program works via the various comment options (with linking), bookmarks, labels, and datatype manager, however, it's not an environment designed for note-taking and documentation.

So out of all of this, I built GhidraKB, a free and open-source Ghidra extension that puts a complete documentation system as part of the Ghidra CodeBrowser itself.

![The Knowledge Base panel in Ghidra, beside the Listing and the Decompiler](panel.png)

## Pages that know the code

Pages are written in standard markdown with OFM (Obsidian-like syntax). Type `[[`, and you can link to a function, address, datatype, or another page:

```
[[function:verify_header]] takes a [[datatype:/FwHeader]] and checks the image after it.
```

Three things make that more useful than other note-taking apps:

- **Links follow renames:** When `FUN_00412000` becomes `verify_header`, the pages that mention it change too.
- **Bi-directional:** Put the cursor in a function, and the panel lists the pages that mention it.
  - There's also a small icon in the margin of the Listing and the Decompiler windows.
- **Pages can show live code:** Put `![[decompile:verify_header]]` on a line of its own, and the page shows the decompiled function as it is now, not as it was when you pasted it.

One major feature I am excited about is that the pages are stored in the program itself, which has full version tracking built in! Actions like check-in and check-out are fully supported. This also means that a team can share the same notes if Ghidra Server is used.

## Quantifiable RE Coverage

The dashboard feature shows how much is documented, which pages are still in progress, and which functions are most worth writing about next.

There's also a map for the big picture. Group functions into subsystems, and it shows how they depend on each other:

![A map of three subsystems and the calls between them](subsystems.png)

## MCP Support for AI Agents

What good tool these days doesn't support AI anyway?

So I built in a toggleable MCP server that allows for AI agents to read and *propose* changes to notes, which allows the reader to understand and accept changes that agents are suggesting, without the worry of pushing bad "AI slop":

![A suggested edit with its reason and the changed lines, above the buttons Accept, Edit and Reject](proposals.png)

It's off by default and has to be turned on manually.

## Try it

GhidraKB has builds for Ghidra 11.4.3, 12.0.4, 12.1.3, 12.1.4 and 12.2. On another update of one of those (12.0.2, say), take the nearest zip and choose **Install Anyway** when Ghidra mentions the version.

1. Download the zip for your Ghidra version from the [latest release](https://github.com/NicholasSparks01/GhidraKB/releases/latest).
2. In Ghidra's Project window, choose **File → Install Extensions**, add the zip, and restart Ghidra.
3. In the CodeBrowser, tick **Knowledge Base Plugin** under **File → Configure**.

Open a program, and the panel shows you how to start.

It's still beta software. Every version is tested automatically on each supported Ghidra, and on programs saved by older versions, but keep a backup of anything you care about.

## I'm looking for testers

GhidraKB is close to 1.0! What it needs now is people who aren't me. If you try it on something real, please [tell me how it went](https://github.com/NicholasSparks01/GhidraKB/issues/new?template=feedback.yml). No more than three minutes of your time, and your input will direct where my efforts should be.

The code is on [GitHub](https://github.com/NicholasSparks01/GhidraKB), under the Apache 2.0 license.
