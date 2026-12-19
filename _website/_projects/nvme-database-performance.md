---
layout: page
title: Measuring database performance on NVMe
description: How much of a storage device’s speed reaches a database client?
permalink: /projects/nvme-database-performance/
importance: 1
---

A drive benchmark reports operations per second. A database client measures how long a query or update takes. In a study I co-authored for ACM SYSTOR, we asked how much a faster storage interface changes that second measurement.

Our team traced I/O through the storage stack and compared NVMe and SATA SSDs under relational and NoSQL database workloads. Across the workloads we tested, the largest client-side improvement reached 8×. The result depended on the workload and hardware configuration.

I still like this paper as an example of how to benchmark a system. Measure the component in isolation, then run the application that will use it. The gap between those two measurements helps explain where the next bottleneck lies.

[Read the SYSTOR paper](https://doi.org/10.1145/2757667.2757684) · [Full text from a co-author](https://manuawasthi.in/pubs/systor2015.pdf)
