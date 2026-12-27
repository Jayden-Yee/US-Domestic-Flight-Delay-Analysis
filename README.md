# d_group23: Grounded: US Domestic Flight Delay Analysis

DSCI 320, 2026W1 · Lab section: [L1D]

<!-- > Fill in everything in [square brackets] and delete this line. -->

## Team

| Member | GitHub username | Chapter | Analytic question |
|---|---|---|---|
| Jayden Y | jyee99 | 1 | How does departure delay change over time across the shoulder seasons, and how do the frequency and timing of extreme delays compare between them? |
| Jayden L | jlieu02 | 2 | How does the length of flights affect delays? |
| Harvest | hli028 | 3 | How does the arrival state of a flight and airline type affect arrival delay times? |
| Justin | jshum01 | 4 | How does the share of recorded delay-cause minutes from each cause vary across the sampled months? |

Add or delete rows so there is one per member. Chapter numbers set the order of your chapters, and your file names use them (for example, `m3/chapter2.ipynb`).

## Dataset

- **Name:** US Flight Delays 2025 (BTS On-Time Performance)
- **Source:** https://www.kaggle.com/datasets/a7madmostafa/us-flight-delays-2025-bts-on-time-performance
- **Licence:** CC0: Public Domain

The full details go in `data/README.md`.

## Story question

Flight delay risks are well-known for the busy summer and disruptive winter seasons, but what about periods of more moderate weather and airline operations? This project explores: “What are the driving factors affecting US domestic flight delays during the shoulder seasons (Spring and Autumn)?” By discovering these potential factors, we aim to help frequent US domestic travelers anticipate unexpected disruptions during the shoulder seasons.

---

## Where things go

| Folder | What goes in it | Milestone |
|---|---|---|
| `data/` | Your dataset, and `data/README.md` describing it | M1 onward |
| `m1/` | Your M1 notebook and Sweetviz report | M1 |
| `m2/sketches/` | Every member's sketches | M2 |
| `m3/` | Each member's chapter notebook and the team's summary notebook | M3 |
| `charts/` | Every chart you export, as JSON and PNG | M3 onward |
| `images/` | Your team infographic and any other images | M3 onward |

The files you submit for grading (PDFs for M1, M2 and M5; HTML exports for M3) go to **Gradescope**. This repo is where your work lives, and TAs come here for the detail behind a submission.

The files for your website will be added later in the term, with their own instructions.

## Rules for every file in this repo

- **Don't use Git LFS.** GitHub Pages won't serve files stored with Git LFS, so charts stored that way won't draw on your website.
- **Keep files small.** GitHub warns about files over 50 MB and refuses files over 100 MB. Keep each chart's JSON file under 80 MB.
- **Edit your own files.** Each member works in their own chapter files, which avoids merge conflicts.
- **Pull before you push.** Run `git pull` before you start work and before you push.
