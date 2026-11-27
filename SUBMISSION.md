# Submission

## 1. Fight card

(final card goes here)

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

(link goes here)
