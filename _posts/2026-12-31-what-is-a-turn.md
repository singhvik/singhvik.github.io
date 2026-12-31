---
layout: post
title: "What Is a Turn? What Happens Between Your Question and the Answer"
date: 2026-12-31 07:55:50 +0000
tags: [ai, agents, basics]
---

It's easy to think a turn is one message and one reply. With [tools]({% post_url 2026-12-31-what-are-tools %}), a lot can happen in between.

A **turn** starts when you send a message and ends when the model hands control back to you.

## 1. No tools

The simplest turn: the model already knows enough to answer.

<figure style="margin:0">
<svg viewBox="0 0 340 228" role="img" aria-label="One turn with no tools: your question goes through the app to the model, and the answer comes back." style="display:block;width:100%;max-width:420px;margin:20px auto;font-family:Inter,system-ui,sans-serif">
  <path d="M46 36V224" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="2" y="4" width="88" height="32" rx="9" fill="var(--card)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="46" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">You</text>
  <path d="M170 36V224" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="126" y="4" width="88" height="32" rx="9" fill="var(--card)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="170" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">App</text>
  <path d="M294 36V224" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="250" y="4" width="88" height="32" rx="9" fill="var(--tint)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="294" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">Model</text>
  <text x="108" y="67" text-anchor="middle" font-size="12" fill="var(--text)">“What is a tool?”</text>
  <path d="M46 74H168m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="105" text-anchor="middle" font-size="12" fill="var(--text)">your question</text>
  <path d="M170 112H292m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="143" text-anchor="middle" font-size="12" fill="var(--text)">the answer</text>
  <path d="M294 150H172m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="108" y="181" text-anchor="middle" font-size="12" fill="var(--text)">the answer</text>
  <path d="M170 188H48m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
</figure>

## 2. One tool

The model needs today's weather, so it asks the app to get it.

<figure style="margin:0">
<svg viewBox="0 0 340 304" role="img" aria-label="One turn with one tool: the model asks for the weather, the app fetches it, and the model answers." style="display:block;width:100%;max-width:420px;margin:20px auto;font-family:Inter,system-ui,sans-serif">
  <path d="M46 36V300" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="2" y="4" width="88" height="32" rx="9" fill="var(--card)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="46" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">You</text>
  <path d="M170 36V300" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="126" y="4" width="88" height="32" rx="9" fill="var(--card)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="170" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">App</text>
  <path d="M294 36V300" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="250" y="4" width="88" height="32" rx="9" fill="var(--tint)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="294" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">Model</text>
  <text x="108" y="67" text-anchor="middle" font-size="12" fill="var(--text)">“Umbrella today?”</text>
  <path d="M46 74H168m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="105" text-anchor="middle" font-size="12" fill="var(--text)">question + tools</text>
  <path d="M170 112H292m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="143" text-anchor="middle" font-size="12" fill="var(--text)">run get_weather</text>
  <path d="M294 150H172m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="181" text-anchor="middle" font-size="12" fill="var(--text)">rain likely</text>
  <path d="M170 188H292m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="219" text-anchor="middle" font-size="12" fill="var(--text)">“Take one.”</text>
  <path d="M294 226H172m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="108" y="257" text-anchor="middle" font-size="12" fill="var(--text)">“Take one.”</text>
  <path d="M170 264H48m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
</figure>

It's still one turn. You sent one message and got one answer.

## 3. Several tools

Ask a coding assistant to fix a typo and it may take a few steps before replying.

<figure style="margin:0">
<svg viewBox="0 0 340 456" role="img" aria-label="One turn with three tools: the model reads a file, edits it and runs a check before replying." style="display:block;width:100%;max-width:420px;margin:20px auto;font-family:Inter,system-ui,sans-serif">
  <path d="M46 36V452" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="2" y="4" width="88" height="32" rx="9" fill="var(--card)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="46" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">You</text>
  <path d="M170 36V452" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="126" y="4" width="88" height="32" rx="9" fill="var(--card)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="170" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">App</text>
  <path d="M294 36V452" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="250" y="4" width="88" height="32" rx="9" fill="var(--tint)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="294" y="25" text-anchor="middle" font-size="14" font-weight="600" fill="var(--text)">Model</text>
  <text x="108" y="67" text-anchor="middle" font-size="12" fill="var(--text)">“Fix the typo”</text>
  <path d="M46 74H168m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="105" text-anchor="middle" font-size="12" fill="var(--text)">request + tools</text>
  <path d="M170 112H292m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="143" text-anchor="middle" font-size="12" fill="var(--text)">read the file</text>
  <path d="M294 150H172m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="181" text-anchor="middle" font-size="12" fill="var(--text)">file contents</text>
  <path d="M170 188H292m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="219" text-anchor="middle" font-size="12" fill="var(--text)">edit the file</text>
  <path d="M294 226H172m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="257" text-anchor="middle" font-size="12" fill="var(--text)">saved</text>
  <path d="M170 264H292m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="295" text-anchor="middle" font-size="12" fill="var(--text)">run the check</text>
  <path d="M294 302H172m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="333" text-anchor="middle" font-size="12" fill="var(--text)">passed</text>
  <path d="M170 340H292m-7 -5l7 5l-7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="232" y="371" text-anchor="middle" font-size="12" fill="var(--text)">“Fixed.”</text>
  <path d="M294 378H172m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="108" y="409" text-anchor="middle" font-size="12" fill="var(--text)">“Fixed.”</text>
  <path d="M170 416H48m7 -5l-7 5l7 5" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
</figure>

## Why it matters

- **Waiting:** more steps in a turn means a longer wait.
- **Cost:** each step sends text to the model, and you often pay for it.
- **Control:** a long turn can do a lot before you see it, so risky actions should ask first.

One catch: some APIs count each model response as its own turn. Check which meaning is being used.
