# Project Log: OSS Health Tracker

A daily record of what I built, what confused me, and what I learned.
(Interview material in the making.)

---

## Day 1: First look at real GitHub data

**Goal:** Load one hour of GH Archive data and count events by type.

**What I did**
- Created the repo and opened a Colab notebook
- Loaded one hour of GitHub events into a pandas DataFrame
- Counted events by `type`

**What I found**
- 146,664 rows, 8 columns
- Top 3 event types:
  - PushEvent: 105,635 (~72%)
  - PullRequestEvent: 10,110 (~7%)
  - CreateEvent: 8,610 (~6%)
- Almost 3 out of 4 events are pushes, so the data is heavily lopsided (skew)

**What got me stuck**
- The `gharchive` library returned an Archive object instead of rows
- Fixed it by exploring the object (`dir()`, `help()`) and trying things until I got a DataFrame

**What I learned**
- Real data is lopsided, and this will matter for Spark later
- Unfamiliar objects can be explored, not just guessed at

**Tomorrow:** Find the top 5 busiest repos and check for duplicate event IDs

---

<!-- COPY THIS TEMPLATE FOR EACH NEW DAY -->

## Day N: Title

**Goal:**

**What I did**
-

**What I found**
-

**What got me stuck**
-

**What I learned**
-

**Tomorrow:**

---
