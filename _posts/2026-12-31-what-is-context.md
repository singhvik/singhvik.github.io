---
layout: post
title: "What Is Context? Why Long AI Chats Get Muddled"
date: 2026-12-31 08:23:25 +0000
tags: [ai, agents, basics]
---

In [the post on turns]({% post_url 2026-12-31-what-is-a-turn %}), one question could take many steps. All of those steps pile up in the **context**: everything the model can read right now.

## What's in it

Some of it is there before you type a word:

- **System prompt:** the app's standing instructions.
- **Tools:** their names, descriptions and inputs.
- **Skills:** how-to guides. Usually only a short description is loaded until one is needed.
- **Instruction files:** notes about your project, such as `AGENTS.md` (used by many coding tools) or `CLAUDE.md` (Claude Code). Memory notes about you can be loaded too.

The rest builds up as you work: your messages, the replies and every tool result, such as files that were read.

## It fills up

The **context window** is the most the model can read at once. Each turn adds to it.

<figure style="margin:0">
<svg viewBox="0 0 340 268" role="img" aria-label="The context window fills a little more with each turn. Summarising shrinks the history to a short summary. Starting fresh leaves only what is always there." style="display:block;width:100%;max-width:420px;margin:20px auto;font-family:Inter,system-ui,sans-serif">
  <text x="88" y="27" text-anchor="end" font-size="13" fill="var(--text)">Turn 1</text>
  <rect x="98" y="8" width="236" height="28" rx="5" fill="var(--card)" stroke="var(--line)" stroke-width="1.5"/>
  <rect x="100" y="10" width="40" height="24" rx="3" fill="var(--muted)"/>
  <rect x="142" y="10" width="30" height="24" rx="3" fill="var(--accent)"/>
  <text x="88" y="69" text-anchor="end" font-size="13" fill="var(--text)">Turn 5</text>
  <rect x="98" y="50" width="236" height="28" rx="5" fill="var(--card)" stroke="var(--line)" stroke-width="1.5"/>
  <rect x="100" y="52" width="40" height="24" rx="3" fill="var(--muted)"/>
  <rect x="142" y="52" width="110" height="24" rx="3" fill="var(--accent)"/>
  <text x="88" y="111" text-anchor="end" font-size="13" fill="var(--text)">Turn 20</text>
  <rect x="98" y="92" width="236" height="28" rx="5" fill="var(--card)" stroke="var(--line)" stroke-width="1.5"/>
  <rect x="100" y="94" width="40" height="24" rx="3" fill="var(--muted)"/>
  <rect x="142" y="94" width="190" height="24" rx="3" fill="var(--accent)"/>
  <text x="88" y="153" text-anchor="end" font-size="13" fill="var(--text)">Summarise</text>
  <rect x="98" y="134" width="236" height="28" rx="5" fill="var(--card)" stroke="var(--line)" stroke-width="1.5"/>
  <rect x="100" y="136" width="40" height="24" rx="3" fill="var(--muted)"/>
  <rect x="142" y="136" width="36" height="24" rx="3" fill="#E0A38C"/>
  <text x="88" y="195" text-anchor="end" font-size="13" fill="var(--text)">Start fresh</text>
  <rect x="98" y="176" width="236" height="28" rx="5" fill="var(--card)" stroke="var(--line)" stroke-width="1.5"/>
  <rect x="100" y="178" width="40" height="24" rx="3" fill="var(--muted)"/>
  <rect x="40" y="234" width="12" height="12" rx="3" fill="var(--muted)"/>
  <text x="58" y="245" font-size="12" fill="var(--text)">always there</text>
  <rect x="146" y="234" width="12" height="12" rx="3" fill="var(--accent)"/>
  <text x="164" y="245" font-size="12" fill="var(--text)">conversation</text>
  <rect x="264" y="234" width="12" height="12" rx="3" fill="#E0A38C"/>
  <text x="282" y="245" font-size="12" fill="var(--text)">summary</text>
</svg>
</figure>

## When it gets too big

Replies can get slower and cost more, and details can get lost. Some apps then drop old messages or swap them for a summary. Summaries can miss things.

## What you can do

These ideas work in most apps, but the command names differ.

- **See what's using the space** (in Claude Code: `/context`).
- **Summarise**, and say what to keep (in Claude Code: `/compact focus on the login bug`).
- **Start fresh** when you switch tasks (in Claude Code: `/clear`).
- **Open a new session** to keep separate work apart.

## Good habits

- One task per conversation.
- Turn off tools and skills you don't need. They take up space too.
- Keep lasting rules short, in a file the app always loads (`AGENTS.md`, `CLAUDE.md`).
- Point to the exact file or section, not the whole project.
- Before starting fresh, save a short note of where you got to.
