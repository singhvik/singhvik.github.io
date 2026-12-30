---
layout: post
title: "What Are Tools? How AI Goes From Talking to Doing"
date: 2026-12-31 00:00:00 +1300
tags: [ai, tools, basics]
---

In [the last post]({% post_url 2026-11-12-what-is-an-llm %}) we saw that an LLM predicts the next word. It can't check today's weather or read your files. **Tools** let it do that.

## How it works

A tool is an action an app makes available to the model. That app might be an AI client you already use, or code you’ve written yourself. Ask “Do I need an umbrella today?” and the app and the model take turns:

<figure style="margin:0">
<svg viewBox="0 0 340 366" role="img" aria-label="The app sends the question and tool list to the model. The model asks the app to run get_weather. The app runs it and sends the result back. The model sends the answer." style="display:block;width:100%;max-width:420px;margin:24px auto;font-family:Inter,system-ui,sans-serif">
  <path d="M64 44V358" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="8" y="4" width="112" height="40" rx="10" fill="var(--card)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="64" y="30" text-anchor="middle" font-size="16" font-weight="600" fill="var(--text)">App</text>
  <path d="M276 44V358" stroke="var(--line)" stroke-width="2" stroke-dasharray="4 5"/>
  <rect x="220" y="4" width="112" height="40" rx="10" fill="var(--tint)" stroke="var(--accent)" stroke-width="1.5"/>
  <text x="276" y="30" text-anchor="middle" font-size="16" font-weight="600" fill="var(--text)">Model</text>
  <text x="170" y="86" text-anchor="middle" font-size="13" fill="var(--text)">1. question + list of tools</text>
  <path d="M64 96H274m-8 -6l8 6l-8 6" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="170" y="146" text-anchor="middle" font-size="13" fill="var(--text)">2. “run get_weather”</text>
  <path d="M276 156H66m8 -6l-8 6l8 6" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <rect x="8" y="180" width="152" height="40" rx="8" fill="var(--card)" stroke="var(--line)" stroke-width="1.5"/>
  <text x="84" y="205" text-anchor="middle" font-size="13" fill="var(--text)">3. runs get_weather</text>
  <text x="170" y="258" text-anchor="middle" font-size="13" fill="var(--text)">4. “14°C, rain likely”</text>
  <path d="M64 268H274m-8 -6l8 6l-8 6" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  <text x="170" y="318" text-anchor="middle" font-size="13" fill="var(--text)">5. “Take an umbrella.”</text>
  <path d="M276 328H66m8 -6l-8 6l8 6" fill="none" stroke="var(--accent)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
</svg>
</figure>

The model never runs anything itself. It only asks.

## What a tool looks like

A name, a description and the inputs it needs. This is the shape Claude uses:

```json
{
  "name": "get_weather",
  "description": "Get today's forecast for a city. Not for past weather.",
  "input_schema": {
    "type": "object",
    "properties": {
      "city": { "type": "string", "description": "For example 'Christchurch, NZ'" }
    },
    "required": ["city"]
  }
}
```

## Writing a good tool

Building your own tool, for your code or to plug into an AI client? The model can't see how it works inside, only what you tell it.

- **Name it clearly.** `get_weather`, not `handler2`.
- **Say when to use it,** and what it can't do.
- **Give an example** for each input.
- **One job per tool.**
- **Return helpful errors.** "City not found, try adding the country" beats "Error 400".
- **Ask a person first** before deleting, sending or paying.

## What's next

Let the model use tools again and again until a job is done, and you have an **agent**. That's the next post.
