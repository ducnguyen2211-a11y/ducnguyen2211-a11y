### Hi, I'm Duc!

**I build apps with AI agents.**

## About

Started as a side project, stayed for the fun of turning a raw idea into something people can actually download and use. I build with AI, and whatever goes wrong along the way ends up as a rule in my playbook.

Based in Paris

## Projects

**[OmniGoat](https://apps.apple.com/gb/app/id6820090125)** · live on the App Store since November 2026 · [case study](https://github.com/ducnguyen2211-a11y/ai-app-development-system/blob/main/case-studies/omnigoat.md) · [decision log](https://github.com/ducnguyen2211-a11y/ai-app-development-system/blob/main/decisions.md)

For groups of friends who play anything against each other (football, darts, EA FC, go-karting ...): log a match, the others confirm, the result lands in a shared feed with photos. Built in two months.

<img src="img/omnigoat-panorama.png" alt="OmniGoat App Store screenshots">

React Native · Expo · TypeScript · Supabase (Postgres with Row Level Security, Edge Functions, Storage) · Cloudflare R2 · Sign in with Apple / OAuth · push notifications · EAS Build & TestFlight · analytics and crash reporting

*Code is private.*

**Comicate** · in testing

A chat app for friends where every message turns into a live comic panel. Characters change expression and gesture by fixed rules; an optional AI step for unclear messages is built (Gemini or Claude, switchable) and tested against a mock so far.

React Native · Expo · Supabase Realtime (WebSockets) · rule engine in TypeScript · Supabase Edge Functions · eval set of 216 messages in three languages · 2,000+ automated tests

<img src="img/comicate-group-chat.png" width="260" alt="Comicate group chat"> <img src="img/comicate-share-page.png" width="260" alt="Share as comic page">

*Code is private.*

**[maily](https://github.com/ducnguyen2211-a11y/maily)** · public · [live demo](https://ducnguyen2211-a11y.github.io/maily/demo/)

Newsletters as a feed, not an inbox. A rule-based Python parser that turns Gmail newsletters into brand cards, keeps codes and receipts apart, and shows which senders can track opens; measured on my own labelled mail, with a clickable prototype.

The app is run like a product team of AI agents: [PRD](https://github.com/ducnguyen2211-a11y/maily/blob/main/docs/en/PRD.md) with 16 user stories and testable acceptance criteria, a ticket board, one agent per ticket, a review agent before every merge ([how I work](https://github.com/ducnguyen2211-a11y/maily/blob/main/docs/en/HOW-I-WORK.md) · [decisions](https://github.com/ducnguyen2211-a11y/maily/blob/main/docs/en/DECISIONS.md) · [roadmap](https://github.com/ducnguyen2211-a11y/maily/blob/main/ROADMAP.md)).

Python · Gmail API (read-only, local) · rule engine · HTML prototype · GitHub Projects · GitHub Actions

**[AI App Development System](https://github.com/ducnguyen2211-a11y/ai-app-development-system)** · public

The reusable system behind both apps: a playbook of rules learned from real incidents and audits, a component catalog, a project template, and the multi-agent workflow (subagents, review agents, hooks, guardrails) I build with. New apps now take weeks instead of months.

**[Building with AI agents](https://github.com/ducnguyen2211-a11y/building-with-ai-agents)** · public

My practice guide: roles and delegation, review and audit, guardrails, verification, prompt patterns, and lessons from real mistakes.

**[TIL: AI development](https://github.com/ducnguyen2211-a11y/til-ai)** · public

Short dated notes on what I try and learn while building with AI.

**[Repos I learned from](https://github.com/ducnguyen2211-a11y/repos-i-learned-from)** · public

The open-source projects I studied for OmniGoat and Comicate, and what I took from each.

## Tech stack

**AI building:** AI coding agents, multi-agent workflows, subagents, MCP, hooks, prompt engineering, Claude & Gemini API integration

**App & backend:** TypeScript, Python, React Native, Expo, Supabase / Postgres, Cloudflare Workers, WebSockets

**Delivery:** Git, GitHub Actions CI/CD, Docker, EAS Build, TestFlight
