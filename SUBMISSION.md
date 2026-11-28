# Submission

## 1. Fight card

Two official cards from the repo as committed, `PRESET=medium ROWS=50`, on one RTX 3080 laptop GPU.

| Card | Seed | Team | Stock | Delta |
|---|---|---|---|---|
| 1 | 20261128 | 75.2% | 65.7% | +9.5 |
| 2 | 4242 | 86.0% | 40.9% | +45.1 |

<details open>
<summary><b>Card 1, seed 20261128</b></summary>

### Fight card: Otari Fight Night

**format-then-vendor** beat the stock team by **+9.5 points**: net repair 75.2% vs 65.7% on 50 rows (64 messy, 105 problems), preset `medium`. Generated 2026-11-27T22:54:34+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

#### Machine

- OS: Linux 6.18.33.2-microsoft-standard-WSL2 (x86_64)
- CPU: 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz
- RAM: 8 GB
- GPU: none detected
- Ollama 0.40.18, Otari 0.54.0 at http://localhost:8000

#### Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 65.7% | **75.2%** (+9.5) |
| Problems fixed | 73 / 105 | 86 / 105 |
| Clean cells broken | 4 | 7 |
| Cells exactly right (reference) | 85.6% | 89.0% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 1 |
| Rows a model lost or garbled (kept as-is) | 7 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 37 | 63 |
| Request seconds (including failures) | 56.8 | 74.3 |
| Requests | 14 | 119 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 34.0 | 39.0 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 87.5%, vendor 5.9%, amount 90.9%, category 73.9%, note 63.6%

Repair rate per column, yours: date 90.6%, vendor 58.8%, amount 95.5%, category 82.6%, note 63.6%

#### Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 14 | 119 |
| Errors | 0 | 0 |
| Prompt tokens | 20092 | 68349 |
| Completion tokens | 7278 | 8862 |
| Avg gateway latency (ms) | 3999 | 592 |
| Cost | $0.00 | $0.00 |

#### Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| format | qwen2.5:3b | 64 | 64 | 38.8 | 0 | 0 |
| vendor | qwen2.5:3b | 55 | 55 | 35.5 | 0 | 0 |

##### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| format | 36773 | 4638 | 53.6% | 52.3% | ollama: 64 |
| vendor | 31576 | 4224 | 46.4% | 47.7% | ollama: 55 |

Most request time: **format** (52.3%). Most tokens: **format** (53.6%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

#### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `ceb5fc2`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.18.112.1:11434`
- Prompt bytes: stock 1746, yours 3028
- Answer-key check: no dataset ids or golden rows found in prompts

#### Reproduce

`TEAM=team.yml SEED=20261128 PRESET=medium ROWS=50 make fight`. Messy file sha256 `ae51e58eaaf6`. Team file sha256 `38d09fc52772`, stock `13571dac3037`.

</details>

<details open>
<summary><b>Card 2, seed 4242</b></summary>

### Fight card: Otari Fight Night

**format-then-vendor** beat the stock team by **+45.1 points**: net repair 86.0% vs 40.9% on 50 rows (57 messy, 93 problems), preset `medium`. Generated 2026-11-28T07:06:38+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

#### Machine

- OS: Linux 6.18.33.2-microsoft-standard-WSL2 (x86_64)
- CPU: 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz
- RAM: 8 GB
- GPU: none detected
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

#### Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 40.9% | **86.0%** (+45.1) |
| Problems fixed | 50 / 93 | 81 / 93 |
| Clean cells broken | 12 | 1 |
| Cells exactly right (reference) | 78.0% | 94.4% |
| Duplicates kept | 1 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 1 | 0 |
| Rows a model lost or garbled (kept as-is) | 8 | 0 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 50 | 66 |
| Request seconds (including failures) | 49.4 | 69.4 |
| Requests | 12 | 111 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 21.2 | 44.6 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 58.8%, vendor 42.1%, amount 86.4%, category 34.5%, note 50.0%

Repair rate per column, yours: date 94.1%, vendor 73.7%, amount 95.5%, category 82.8%, note 100.0%

#### Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 111 |
| Errors | 0 | 0 |
| Prompt tokens | 17426 | 63817 |
| Completion tokens | 6432 | 8236 |
| Avg gateway latency (ms) | 4090 | 593 |
| Cost | $0.00 | $0.00 |

#### Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| format | qwen2.5:3b | 57 | 57 | 35.4 | 0 | 0 |
| vendor | qwen2.5:3b | 54 | 54 | 34.0 | 0 | 0 |

##### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| format | 32818 | 4217 | 51.4% | 51.0% | ollama: 57 |
| vendor | 30999 | 4019 | 48.6% | 49.0% | ollama: 54 |

Most request time: **format** (51.0%). Most tokens: **format** (51.4%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

#### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `ceb5fc2`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://172.18.112.1:11434`
- Prompt bytes: stock 1746, yours 3028
- Answer-key check: no dataset ids or golden rows found in prompts

#### Reproduce

`TEAM=team.yml SEED=4242 PRESET=medium ROWS=50 make fight`. Messy file sha256 `8be9c6cd28d0`. Team file sha256 `38d09fc52772`, stock `13571dac3037`.

</details>


Across 12 seeds at `PRESET=medium ROWS=50` the team beat stock on every one. Average net repair
84.5% against 51.1% for stock, 68 to 92 seconds per fight on one RTX 3080 laptop GPU.

| Seed | Team | Stock | Delta |
|---|---|---|---|
| 5 | 75.8% | 61.5% | +14.3 |
| 99 | 86.2% | 63.8% | +22.4 |
| 2024 | 85.5% | 56.4% | +29.1 |
| 777 | 87.1% | 58.8% | +28.3 |
| 20261127 | 86.7% | 65.1% | +21.6 |
| 31 | 86.6% | 45.4% | +41.2 |
| 11 | 82.1% | 56.8% | +25.3 |
| 42 | 87.3% | 52.9% | +34.4 |
| 123 | 87.9% | 41.8% | +46.1 |
| 314 | 81.4% | 38.2% | +43.2 |
| 2718 | 77.8% | 46.7% | +31.1 |
| 9000 | 90.1% | 70.4% | +19.7 |

The same seed moves a few points between runs (temperature is 0.1), so we judged every change
on six seeds, never on one.

## 2. Team

One model, `qwen2.5:3b`, in two map stages:

- `format` fixes date, amount and note. The prompt lists the seven date shapes with one example
  each and says the year is always 2026.
- `vendor` sets the vendor name and its category from the list of 31 vendors. It runs last, so
  nothing after it can change the case of a name.

Both stages use `batch: 1`. That was the change that made the difference. With four rows per
request the model started copying rows back unchanged: lowercase vendors stayed lowercase,
"eating out" stayed "eating out". With one row per request, and not one word of the prompts
changed, the average over 12 seeds went from about 63% to 84.5%. It costs more requests (about
110 instead of 30) but each one is small, so a fight still takes a little over a minute.

Splitting the job came first. One long rulebook prompt scored 55.6% on our first seed. Two
specialists scored 72.2% on the same seed. A third stage only for category made things worse:
it copied the categories it was given. Putting the vendor stage first also hurt (83% to 50%),
because it guessed vendor names before the format stage had cleaned the cells.

Things we tried and dropped, each on six seeds:

| Change | Average |
|---|---|
| Final team | 84.7% |
| Short prompts with only the target format, no examples, no vendor list | 45.6% |
| A prompt the model wrote for itself after we showed it its own mistakes | 50.2% |
| A last stage that sees the whole file and marks duplicate ids | 80.6% |
| A friendly tone ("Eyup asks you to tidy his sheet, nothing to be afraid of") | 84.2% (3 seeds) |
| The friendly tone plus "if you are not sure, leave it" | 80.8% |
| A stricter drop rule ("only an id that is exactly empty") | 83.3% |

The prompt the model wrote for itself was the most useful failure. It asked for notes "without
spaces", which is how it had read our "no extra spaces", and it added a rule we never gave it:
drop the row on any other error. That told us where its mistakes came from.

One honest note on the card: the model marks many real rows `"drop": true`. The referee refuses
every one of them, and stock does the same (28 to 34 refused on our seeds). A stricter drop
rule did not stop it, and it made the team keep more duplicates, so we left the original rule in.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

- Pulling `mzdotai/otari:0.54.0` from Docker Hub kept dying with connection resets on a home
  connection, and the `mirror.gcr.io` fallback answered 429. We got the image in by fetching the
  layers from the registry API with resumable downloads and `docker load`. A tarball on the
  release page would help people on bad connections.
- Ollama inside WSL2 did not see the NVIDIA GPU. Pointing it at the CUDA libraries made GPU
  discovery hang, and `nvidia-smi` hung with it. We ran on CPU first: one 50-row fight took about
  12 minutes. Then we used Ollama on Windows (it sees the GPU) and pointed `OLLAMA_URL` and
  `OLLAMA_URL_FROM_DOCKER` at the Windows host from WSL. The same fight took 54 seconds.
- For that, Windows Firewall blocked WSL from reaching port 11434 even with an allow rule,
  because the Ollama installer adds block rules for the public profile and block wins. We had to
  narrow those rules. A line about this in `docs/troubleshooting.md` would save people an hour.
- WSL shuts the VM down when idle, and a fight started after that failed with "Ollama not
  answering". A warm-up request before `make fight` fixed it.
- The card says "GPU: none detected" because it reads the machine it runs on (WSL), even though
  every request was served by a GPU on the same laptop.

**What did you look for in Otari (dashboard, logs, config) and not find?**

- A per-row view: which stage changed which cell, and from what to what. The card gives stage
  totals, so we wrote a small diff of golden, messy and cleaned rows to find our mistakes.
- A way to set temperature or a seed per stage. Temperature is fixed at 0.1, so the same seed
  scores a few points differently from run to run, and every comparison needs several runs.

**Would you put Otari in front of your own local models after this?**

Yes, for the bookkeeping. The per-key usage and the "served locally" check are the parts we
would not want to build ourselves, and the gateway added almost nothing to request time. What
we would want next is the per-row trace above, so a bad answer can be traced to one request.

## 4. Video

https://youtu.be/Sy0jGzAD310 (1:39): the team file, `make fight` on seed 20261128, the card, and why the team is split this way. Voice is mine.
