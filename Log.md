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

## Day 2: Busiest repos and duplicate check

**Goal:** Find the top 5 busiest repos in one hour of GH Archive data and check whether any event appears twice.

**What I did**
- Downloaded and loaded a different hour (2026-02-11, 17:00) into pandas
- Pulled the repo name out of the nested `repo` column
- Grouped events by repo to find the busiest ones
- Counted unique repo names vs unique full names (owner/project)
- Compared the row count with the number of unique event ids

**What I found**
- 126,944 events across 71,177 unique repos in this hour
- Top repo: `merge-demo/mergequeue-st` with 379 events (looks automated, not sure)
- Top 5 by event count:
  - mergequeue-st (merge-demo): 379
  - majixai.github.io (majixai): 284
  - teenagerspopulation (escapingwork): 267
  - RobloxLua (gaston1799): 218
  - EVE-Data-Site-Dev (sidarthus89): 161
- Using only the short repo name gave 63,211 unique values, but full names gave 71,177. Short names were merging about 7,966 different repos together
- Zero duplicate events: 126,944 rows = 126,944 unique ids

**What got me stuck**
- My first duplicate check used `data.index.duplicated`. It checks row numbers, which are always unique, so "no duplicates" meant nothing
- I wasn't sure at first whether I should check the repo name or the event id for duplicates

**What I learned**
- Splitting off the owner from `owner/project` is a bug, because two different repos can share a project name. A key must never collide
- Repo names repeating is normal (many events per repo). Duplicate events are a different thing, and are checked with the event `id`
- Verify a result a second way before trusting it (rows vs unique ids)
- Top repos can be automated or demo repos, which could inflate a health score later (data quality issue)
- Skew is about shape: a few busy repos and a huge tail of tiny ones, not necessarily one repo owning most of the data

**Tomorrow:** Measure the skew properly (unique repos, how many have only one event, share of events from the top 10 repos)

---

## Day 3: Moving from Colab to a real local setup

**Goal:** Get the repo onto my laptop, set up a clean Python environment, and move the Day 2 notebook into the repo without committing any big data files.

**What I did**
- Installed git and cloned `oss-health-tracker` to my laptop
- Created a virtual environment inside the project folder and installed pandas and duckdb
- Created a `.gitignore` (for `.json.gz` files) before downloading any data
- Downloaded the Day 2 Colab notebook as `.ipynb`, put it in `notebooks/`, then committed and pushed it

**What I found**
- `LOG.md` and `README.md` show up in the cloned folder, so the clone worked
- `import pandas, duckdb` runs with no error inside the activated environment
- `git status` does not list any `.json.gz` files, so the ignore rule works

**What got me stuck**
- setting up github in my local system

**What I learned**
- A repo holds code and notes, not data. Big files go in `.gitignore` before they exist, because once a file is committed it stays in history even if you delete it later
- A virtual environment keeps this project's packages separate from everything else on the machine, and it has to be activated in every new terminal
- Colab and a local machine are different environments. Moving between them shows what was hidden (installed packages, file paths, where data lives)
- A small, boring setup step done properly now saves debugging time when Spark and bigger data arrive

**Tomorrow:** Measure the skew properly with DuckDB: unique repos, how many have only one event, and the share of events from the top 10 repos. Rerun the Day 2 duplicate check as a SQL query to compare it with the pandas result.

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
