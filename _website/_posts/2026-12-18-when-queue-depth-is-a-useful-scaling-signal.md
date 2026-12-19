---
layout: post
title: "When is queue depth a useful scaling signal?"
description: Two queues contain 40 requests. How long would a new arrival wait in each?
date: 2026-12-18 09:00:00 -0800
tags: [inference, queueing]
---

Suppose you open a dashboard and see 40 requests waiting for a GPU. Is that a reason to add capacity? Before acting, I’d want to know how quickly work leaves the queue and how long the oldest request has been waiting.

### What does a queue of 40 mean?

Imagine two services with one worker each. Both use first-in, first-out scheduling. The worker is about to pick up the first of 40 waiting requests, and your request joins the back. Each service runs requests one at a time, with a fixed processing time.

| | Service A | Service B |
|---|---:|---:|
| Requests ahead of yours | 40 | 40 |
| Time per request | 50 ms | 500 ms |
| Time until your request starts | 2 seconds | 20 seconds |

The queue depth is identical. The work ahead of you differs by a factor of ten. For a service with uniform requests and a steady completion rate, dividing the number ahead by completions per second gives a useful first estimate of the wait.

### Would another worker arrive in time?

Take Service A. Suppose new requests arrive at 15 per second while the worker continues to finish 20 per second. Its backlog shrinks by five per second, so those 40 extra requests clear in about eight seconds. If a new worker takes 30 seconds to start, it misses this burst.

Now change only the arrival rate to 22 per second. The same queue grows by two requests per second. By the time a new worker is ready, another 60 requests have joined the backlog on net. The direction of the trend changes the scaling decision.

### What I would put on the dashboard

I’d put **arrivals and completions per second** on the same chart, with **queue depth and oldest waiting age** alongside it. For a service that batches requests or serves several input sizes, I’d also measure the distribution of actual queue waits by request class. A single long generation and a short one each count as one request.

For a first experiment, replay a short burst and then a sustained increase in traffic. Record when a new worker receives its first request and the 95th-percentile queue wait in each run. That tells you which users a scaling decision could actually help.
