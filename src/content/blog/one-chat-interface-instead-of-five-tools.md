---
title: "One chat interface instead of five tools: building Lens"
date: 2026-04-22
excerpt: "Investigating an issue across metrics, logs, and a database usually means several open tools and a manual correlation step. Lens replaces that with one natural-language chat interface — here's the architecture behind it."
tags: ["ai", "multi-agent", "observability", "python"]
---

Investigating a problem across a service with more than a couple of
telemetry systems always plays out the same way: open the metrics
dashboard, open the log search tool, open the database console, maybe
an infra/APM tool too, and manually stitch together what each one is
telling you. None of that is hard individually. What's hard is holding
all of it in your head at once, under time pressure, while a system is
degraded.

Lens is a natural-language investigation assistant built to replace
that manual correlation step with a single chat interface. Ask a
question in plain English, and a coordinator figures out which
specialist agent — logs, metrics, a document store, database
performance, or infrastructure — should look into it, lets agents
autonomously pull in a peer for corroborating evidence when needed, and
returns a synthesized answer alongside a full trace of what was checked
and why.

## The problem: several tools, one mental correlation step

The pain isn't any single tool being bad. It's that a real
investigation almost never lives in one system. "Why did this job take
three times longer than normal?" might need a metrics dashboard to
confirm a latency spike, a log search to find the actual error, and a
database performance view to check whether a slow query was the root
cause underneath both of those symptoms. Doing that by hand means
knowing which tools to open, which query language each one speaks, and
being disciplined enough to actually cross-reference timestamps between
them instead of guessing.

## The fix: one interface, automatic routing, agents that call each other

Lens's coordinator takes the raw question, classifies it — which domain
does this touch, and does it need a quick lookup or a deeper multi-step
investigation — and routes it to the specialist agent that owns that
domain. That agent doesn't have to work in isolation: if a metrics
agent finds an anomaly and needs corroborating log evidence, it can
autonomously call the logs agent for it, the same way a person would
say "let me go check the logs for that" mid-investigation.

The result is one conversational entry point where the correlation work
— the part that used to be entirely manual — happens automatically, and
the coordinator's routing decision, each agent's findings, and any
cross-agent hand-off are all shown back to the user as a transparent
trace rather than hidden behind a single opaque answer.

## An architecture, not a single model call

The interesting engineering problem here isn't "call an LLM" — it's the
multi-agent shape around it: a coordinator, a set of specialist agents
with clearly scoped responsibilities, and a narrow, capped protocol for
one agent to consult another (a single hop, so an investigation can't
spiral into an uncontrolled chain of agents calling agents). That's the
same general pattern used by multi-agent frameworks like Google's Agent
Development Kit (ADK). Lens reimplements the pattern from scratch on
top of plain function-calling rather than depending on any specific
agent framework, which also means it isn't tied to one model provider:
anything that supports tool/function calling — OpenAI, Claude Sonnet,
or otherwise — can sit behind the same coordinator and agent structure
without changing the architecture itself.

## The fallback layer, briefly

Every layer — routing, each agent's investigation, and cross-agent
collaboration — also has a deterministic, non-AI path underneath it, so
a missing or misbehaving model call degrades a single answer instead of
taking down the whole investigation. That was a smaller design decision
than the architecture above, but a useful one: it meant the entire
multi-agent flow was fully testable without live API access, and it
kept the AI layer honestly scoped as an enhancement rather than a
single point of failure.
