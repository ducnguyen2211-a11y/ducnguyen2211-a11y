### Hi, I'm Duc!

**I build apps with AI agents, from a raw idea to the App Store.** Based in Paris.

Started as a side project, stayed for the fun of turning a raw idea into something people can actually download and use. Whatever goes wrong along the way ends up as a rule in my playbook.

## At a glance

| Project | What it is | Status |
|---|---|---|
| **[OmniGoat](https://apps.apple.com/gb/app/id6820090125)** | Social app for friends who play anything against each other | Live on the App Store · [case study](https://github.com/ducnguyen2211-a11y/omnigoat-case-study) |
| **Comicate** | Chat app where every message becomes a comic panel | In testing |
| **[maily](https://github.com/ducnguyen2211-a11y/maily)** | Newsletters as a feed, not an inbox | Public · [live demo](https://ducnguyen2211-a11y.github.io/maily/demo/) |
| **[AI App Development System](https://github.com/ducnguyen2211-a11y/ai-app-development-system)** | The playbook, templates and workflow behind the apps | Public |
| **[Building with AI agents](https://github.com/ducnguyen2211-a11y/building-with-ai-agents)** | My practice guide for working with AI agents | Public |
| **[TIL: AI development](https://github.com/ducnguyen2211-a11y/til-ai)** | Short dated notes on what I learn | Public |
| **[Repos I learned from](https://github.com/ducnguyen2211-a11y/repos-i-learned-from)** | Open-source projects I studied, and what I took from each | Public |

## How my process grew

Each app taught me something, and each lesson became part of how I build the next one.

```mermaid
flowchart LR
  subgraph A1["App 1 · OmniGoat · live"]
    direction TB
    a1["Mockup before<br/>every screen"] --- a2["Decision log<br/>date, decision, why"] --- a3["Docs as code<br/>AGENTS.md map"] --- a4["Coordinator +<br/>parallel build sessions"] --- a5["Database tests<br/>(pgTAP)"] --- a6["Release +<br/>crash reporting"]
  end
  subgraph A2["App 2 · Comicate · in testing"]
    direction TB
    b1["+ Evals<br/>labels cross-checked by<br/>two blind agents,<br/>hit rate per field"] --- b2["+ Blind holdout set<br/>against overfitting"] --- b3["+ One worktree per agent,<br/>second model reviews<br/>before merge"] --- b4["+ Hard gates<br/>pre-commit hook,<br/>secrets scan, tests"]
  end
  subgraph A3["App 3 · maily · public"]
    direction TB
    c1["+ PRD<br/>user stories,<br/>acceptance criteria"] --- c2["+ CI<br/>tests on every push"] --- c3["+ Evals with<br/>confidence intervals"]
  end
  subgraph P["My playbook for the next app"]
    direction TB
    p1["<b>Define</b><br/>PRD, mockups,<br/>decision log"] --> p2["<b>Build</b><br/>coordinator + parallel<br/>agents in worktrees"] --> p3["<b>Verify</b><br/>second-model review,<br/>tests, evals, CI"] --> p4["<b>Ship & learn</b><br/>release, monitoring,<br/>new playbook rule"]
  end
  A1 --> A2 --> A3 --> P
```

Details: [how I work](https://github.com/ducnguyen2211-a11y/omnigoat-case-study/blob/main/docs/HOW-I-WORK.md) · [the playbook](https://github.com/ducnguyen2211-a11y/ai-app-development-system)

## OmniGoat

**Live on the App Store since November 2026, built in two months.** For groups of friends who play anything against each other (football, darts, EA FC, go-karting ...): log a match, the others confirm, the result lands in a shared feed with photos.

<img src="img/omnigoat-panorama.png" alt="OmniGoat App Store screenshots">

[App Store](https://apps.apple.com/gb/app/id6820090125) · [case study](https://github.com/ducnguyen2211-a11y/omnigoat-case-study) · [decision log](https://github.com/ducnguyen2211-a11y/omnigoat-case-study/blob/main/docs/DECISIONS.md) · *code is private*

<details>
<summary>Stack</summary>

React Native · Expo · TypeScript · Supabase (Postgres with Row Level Security, Edge Functions, Storage) · Cloudflare R2 · Sign in with Apple / OAuth · push notifications · EAS Build & TestFlight · analytics and crash reporting

</details>

## Comicate

**In testing.** A chat app for friends where every message turns into a live comic panel. Characters change expression and gesture by fixed rules; an optional AI step for unclear messages is built (Gemini or Claude, switchable) and tested against a mock so far.

<img src="img/comicate-group-chat.png" width="260" alt="Comicate group chat"> <img src="img/comicate-share-page.png" width="260" alt="Share as comic page">

*Code is private.*

<details>
<summary>Stack</summary>

React Native · Expo · Supabase Realtime (WebSockets) · rule engine in TypeScript · Supabase Edge Functions · eval set of 216 messages in three languages · 2,000+ automated tests

</details>

## maily

**Public, with a [live demo](https://ducnguyen2211-a11y.github.io/maily/demo/).** Newsletters as a feed, not an inbox. A rule-based Python parser that turns Gmail newsletters into brand cards, keeps codes and receipts apart, and shows which senders can track opens, with a clickable prototype. [Evaluated](https://github.com/ducnguyen2211-a11y/maily#result) on 181 fresh real emails labelled blind by three models: 86.5 % accuracy on the held-out half (95 % interval 78–92 %), still below my own 90 % bar.

Run like a product team of AI agents: [PRD](https://github.com/ducnguyen2211-a11y/maily/blob/main/docs/en/PRD.md) with 16 user stories and testable acceptance criteria, a ticket board, one agent per ticket, a review agent before every merge ([how I work](https://github.com/ducnguyen2211-a11y/maily/blob/main/docs/en/HOW-I-WORK.md) · [decisions](https://github.com/ducnguyen2211-a11y/maily/blob/main/docs/en/DECISIONS.md) · [roadmap](https://github.com/ducnguyen2211-a11y/maily/blob/main/ROADMAP.md)).

<details>
<summary>Stack</summary>

Python · Gmail API (read-only, local) · rule engine · HTML prototype · GitHub Projects · GitHub Actions

</details>

## Tech stack

| | |
|---|---|
| **AI building** | AI coding agents, multi-agent workflows, subagents, MCP, hooks, prompt engineering, Claude & Gemini API integration |
| **App & backend** | TypeScript, Python, React Native, Expo, Supabase / Postgres, Cloudflare Workers, WebSockets |
| **Delivery** | Git, GitHub Actions CI/CD, Docker, EAS Build, TestFlight |
