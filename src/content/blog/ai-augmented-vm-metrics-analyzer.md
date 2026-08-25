---
title: "Building an AI-augmented VM metrics analyzer"
date: 2026-02-10
excerpt: "Notes on building Cortex VM Analyzer — a demo that pairs rule-based anomaly detection with an LLM narrative, and why the AI layer has to be strictly optional."
tags: ["observability", "ai", "python", "streamlit"]
---

I wanted to see how far I could push an observability demo without leaning on
a real production monitoring stack behind it. The result is Cortex VM
Analyzer: a Streamlit dashboard that generates synthetic VM metrics, runs them
through rule-based anomaly detection, and then hands the flagged anomalies to
an LLM to write a plain-language diagnostic narrative — with an offline
fallback if no LLM is available.

## Why synthetic metrics first

Starting with synthetic data instead of a live agent or exporter was a
deliberate choice. It let me focus on the shape of the pipeline —
metrics in, anomalies out, narrative on top — without getting tangled in
credentials, network access, or the operational overhead of standing up
real infrastructure just to demo a UI. The synthetic generator can produce
both normal and anomalous patterns on demand, which makes the detection
logic easy to exercise and easy to demo live.

## Rule-based detection does the real work

The anomaly detection itself is rule-based, not model-based. Thresholds and
patterns applied to CPU, memory, disk, and network-style metrics decide
what counts as anomalous. This is the layer that actually has to be
correct and explainable — if it flags something, I need to be able to say
exactly why. Keeping it rule-based also means the detection logic runs
identically whether or not an LLM is configured, which turned out to matter
more than I expected.

## The LLM as narrative, not oracle

Once the rule-based layer has flagged an anomaly, the LLM's job is narrow:
take the structured findings and turn them into a readable diagnostic
narrative — the kind of summary a human would write when handing off an
incident. It is not asked to detect anomalies itself, and it is not the
thing deciding whether something is wrong. That decision already happened.

This division of labor is the core design principle of the whole project:
**AI should be a strict enhancement, never a hard dependency.** If the
OpenAI API is unavailable, misconfigured, or simply not wired up in a given
environment, the dashboard falls back to an offline, templated narrative
built from the same structured anomaly data. The dashboard still works,
still tells you what happened, and still ships a complete answer — just
without the more fluent prose.

## Why that matters for demo-ability and reliability

Two practical things fall out of this. First, demo-ability: I can show the
project on a laptop with no internet connection and no API key, and it
still functions end to end. That's a real advantage when you're presenting
something and don't want the demo's credibility to depend on a third-party
API being reachable at that exact moment.

Second, reliability as a design habit: treating an external AI call as
something that can fail, time out, or be absent — and building the fallback
path first, not as an afterthought — is the same instinct I'd want in any
production system that depends on a service outside your control. It's a
small project, but the discipline is the same discipline you'd want in an
on-call rotation: the system should degrade gracefully, not fall over,
when a dependency it doesn't own goes away.

Packaging it all in Docker made it trivial to hand to someone else to run
without worrying about their local Python environment. The whole thing is
small on purpose — a demo, not a product — but the fallback-first pattern
is one I'd reach for again on anything that bolts an LLM onto an existing
pipeline.
