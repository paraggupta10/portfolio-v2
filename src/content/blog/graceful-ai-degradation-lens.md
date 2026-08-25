---
title: "Designing for graceful AI degradation: lessons from building Lens"
date: 2026-04-22
excerpt: "Lens is a multi-agent monitoring assistant with dual basic/expert model tiers and autonomous cross-agent collaboration. Every layer needed a deterministic offline fallback — here's why."
tags: ["ai", "multi-agent", "observability", "python"]
---

Lens is a natural-language investigation console that sits on top of
synthetic telemetry: you ask a question in plain English, and a coordinator
routes it to the right agent, which investigates and reports back. It's a
step up in ambition from a single-model tool, and that extra ambition is
exactly what forced me to think harder about failure modes.

## Coordinator routing and dual model tiers

At the center of Lens is a coordinator that takes a natural-language
request and decides which agent — and which tier of model — should handle
it. There are two tiers: a basic tier for straightforward lookups and a
more capable "expert" tier for requests that need deeper reasoning across
multiple signals. Routing between them isn't just about cost; it's about
matching the complexity of the question to the complexity of the model
answering it, so simple questions get fast answers and hard questions get
the model that can actually reason through them.

## Autonomous cross-agent collaboration

The more interesting piece is what happens when a single agent isn't
enough. Some investigations genuinely need more than one perspective — one
agent looking at one slice of telemetry, another looking at a different
slice, and a synthesis step that combines what they found. Lens supports
this kind of autonomous cross-agent collaboration: agents can hand off to
each other or pool findings without a human manually stitching the
conversation together. That's a satisfying thing to watch work, but it's
also where the surface area for failure grows fastest — more model calls,
more handoffs, more places where a single dropped or malformed response
can stall the whole investigation.

## Why every layer needed a deterministic offline fallback

That's the lesson that shaped the whole architecture: every layer that
depends on a live model call needed a deterministic, rule-based fallback
underneath it. The coordinator's routing decision, the individual agent's
investigation step, and the cross-agent synthesis step all have a
non-LLM path that still produces a usable answer from the same underlying
telemetry, even if no model is reachable at all.

This is the same principle I'd already leaned on in earlier work, just
applied at a larger scale: the AI layer should be a strict enhancement,
never the thing standing between a user and any answer at all. With one
model in the loop, a fallback is a single decision point. With a
coordinator routing across tiers and agents collaborating autonomously,
a missing fallback anywhere in the chain becomes a compounding failure —
the coordinator can't route, so the agent never runs, so there's no
synthesis, and the user gets nothing back.

Building the offline path for every layer up front, rather than retrofitting
it after the "real" multi-agent behavior worked, was slower initially but
meant I never had to debug a partial failure where some agents had a
fallback and others didn't. It also meant the whole system was fully
testable and demoable without needing live API access at all — which,
same as with the earlier Cortex project, turned out to matter just as much
for reliability as it did for convenience.
