---
title: "IdeaPick"
description: "An AI platform that turns your skills or a problem into researched product ideas, validates them against real user complaints, and maps out the build."
status: live
started: 2026-03-07
logo: "./ideapick-logo.svg"
stack: [Next.js, TypeScript, Tailwind CSS, Supabase, OpenAI, Tavily, Upstash Redis]
links:
  - label: App
    href: https://app.ideapick.app/
  - label: Landing
    href: https://www.ideapick.app/
  - label: GitHub
    href: https://github.com/olegvol15/ideapickapp
key: IDP
tickets:
  - title: "Initial brainstorm flow with OpenAI idea generation and Tavily competitor discovery"
    status: done
    done: 2026-03-07
    href: https://github.com/olegvol15/ideapickapp/commit/b71c1cd
  - title: "Separate mobile and SaaS discovery paths using iTunes search and market insights"
    status: done
    done: 2026-03-08
    href: https://github.com/olegvol15/ideapickapp/commit/8f857f7
  - title: "Supabase authentication, database persistence, and saved ideas"
    status: done
    done: 2026-03-10
    href: https://github.com/olegvol15/ideapickapp/commit/1629c43
  - title: "Landing page with interactive preview and waitlist at ideapick.app"
    status: done
    done: 2026-03-12
    href: https://github.com/olegvol15/ideapick-landing/commit/1c1fbca
  - title: "Interactive implementation roadmap canvas with node persistence"
    status: done
    done: 2026-03-14
    href: https://github.com/olegvol15/ideapickapp/commit/505fd1c
  - title: "Upstash Redis rate limiting, Zod schema validation on LLM output, CSP headers, and Google OAuth"
    status: done
    done: 2026-03-15
    href: https://github.com/olegvol15/ideapickapp/commit/97f311b
  - title: "Dedicated idea validation dashboard backed by database history"
    status: done
    done: 2026-03-19
    href: https://github.com/olegvol15/ideapickapp/commit/765b802
  - title: "Niche-aware deterministic scoring engine and step-by-step validation progress UI"
    status: done
    done: 2026-04-18
    href: https://github.com/olegvol15/ideapickapp/commit/195ef51
  - title: "Project workspaces with a task board, X and Reddit draft generator, and embedded roadmap"
    status: done
    done: 2026-04-26
    href: https://github.com/olegvol15/ideapickapp/commit/bbd6628
  - title: "Onboarding wizard to explore interests and run a quick initial validation"
    status: done
    done: 2026-04-29
    href: https://github.com/olegvol15/ideapickapp/commit/c57c29e
  - title: "Real App Store reviews, pain themes, and competitor likes/dislikes in validation reports"
    status: done
    done: 2026-06-12
    href: https://github.com/olegvol15/ideapickapp/commit/f22f724
  - title: "X evidence source, interview targets, Action Plan tab, and willingness-to-pay buy signals"
    status: done
    done: 2026-07-01
    href: https://github.com/olegvol15/ideapickapp/commit/a8767c7
  - title: "Public demo mode: guest access with IP rate limits, shared daily AI budget, and keep-alive health check"
    status: done
    done: 2026-12-18
    href: https://github.com/olegvol15/ideapickapp/pull/8
---

IdeaPick is a web app for finding and pressure-testing product ideas before you spend months building the wrong thing. It has two parts: the landing page at [ideapick.app](https://www.ideapick.app/), which introduces the workflow and collects waitlist signups, and the full application at [app.ideapick.app](https://app.ideapick.app/).

I built it after running into the same trap more than once: writing decent code for products that didn't have enough real demand. Generating ideas with an LLM is the easy part; the hard part is grounding them in existing competitors and real user complaints so you can decide whether something is actually worth building.

The app walks through four steps:

- **Brainstorm**: describe your skills, interests, or a problem, optionally filter by product type and difficulty, and get three product opportunities. Under the hood, it generates focused search queries, discovers competitors through Tavily and iTunes/App Store search, streams them to the UI over NDJSON, and analyzes market gaps before proposing ideas.
- **Validate**: run an evidence check on an idea. IdeaPick searches Reddit, App Store reviews, X, and developer/founder forums for real user complaints, groups them into pain themes with direct quotes, pulls competitor likes and dislikes, checks willingness-to-pay signals, and computes a deterministic Idea Score from problem strength, complaint frequency, and audience reachability (with a saturation penalty when heavily reviewed incumbents already own the category).
- **Roadmap**: turn a promising idea into an interactive node graph (`@xyflow/react` and `dagre`) where you can inspect, edit, collapse, and expand implementation steps.
- **Workspace**: move an idea into execution with a task board, an embedded roadmap, and a generator for X posts and Reddit validation drafts.

It runs on Next.js 16, TypeScript, Tailwind CSS, Zustand, TanStack Query, Supabase Auth and Postgres (with row-level security), OpenAI, Tavily, and Upstash Redis. You can try brainstorming, validation, roadmaps, and workspaces directly at [app.ideapick.app](https://app.ideapick.app/) in guest demo mode - capped per IP and by a shared daily AI budget - or sign in to save your history and workspaces across sessions.
