---
description: "03.12: 'Znajdź strony lokali' takes any number of places, or all waiting; the run is sent in batches of 30, stops at $5 of searches a day and goes on by itself the next day; Zatrzymaj gives the unsent places back; the heartbeat ping gets its own queue so a long run cannot make the site look down."
---

# A paid site search takes any number of places, within $5 a day

**Date:** 2026-12-03
**Status:** Decided
**Executed:** 2026-12-03 — v0.1.47, deployed to the home server; Ansible updated the worker to take the `heartbeat` queue first, and the 17:25 ping was seen on it
**Area:** Sourcing

---

## Problem

The production-day rehearsal on the home server showed that a paid site search (Brave) takes at most 30 places per run. With 7,329 Warsaw places waiting, that is about 245 runs by hand, about $37 and 13–15 hours of queue time. Simply raising the cap fails: the search ran as one job with a 600 s limit, at 6–8 s a place, so a run of 100 would time out and give every place back. And a run of many hours on one queue holds back the outside heartbeat ping, so the monitor would call the site down.

## Options considered

A: raise the cap to about 60 (still about 120 runs by hand). B: any number or "all" in one click, split into batches that queue one after another, with a daily dollar limit. C: a nightly automatic batch within a budget, spending money with nobody watching.

## Decision

Paweł chose B (03.12), asking that any number, or all, can be given and simply queued. The limit is $5 a day, and when it is reached the remaining batches continue by themselves the next day (his option a). The real limit on growth is reviewing menus in Przegląd pozycji, not the search, so one click that can send a lot is right, and a schedule that spends every night is not, before launch.

## Rules

The field "Ile punktów" has no maximum; empty means all waiting. A run claims all its places at once and sends them 30 per job, each job queuing the next. The daily budget counts every Brave search of the UTC day, source A's included; past it, the next batch waits until 00:05 UTC. A refused request is not counted. *Zatrzymaj* in Wyszukiwania stops a run: the queries already sent are still checked, the rest go back to waiting. The list shows a run's progress ("2 z 5") and when it waits for tomorrow. The heartbeat ping runs on a `heartbeat` queue the workers take first. The modal shows the cost before sending, and the days it will take at the limit.

## What this prevents

Hundreds of runs by hand on production's first weeks; a big run failing at the job limit and losing its progress; an outside "site down" alert caused by a busy queue; money spent at night with nobody watching.

## Revisit when

When sourcing a second city, or if the review queue keeps up and $5 a day becomes the bottleneck.

*See also:* [[decisions/product/production-waits-for-the-pitstop]]
