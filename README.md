[![Chakri — Tools for the work you do twice](threads.svg)](https://chakri-automates.vercel.app/)

# Chakradhar Reddy

I’m Chakri. I study mathematics at BITS Pilani and build software for small teams in Hyderabad. My favourite part is finding the example that breaks a perfectly reasonable rule.

**[Portfolio](https://chakri-automates.vercel.app/)** · **[Discuss a project](mailto:chakri.automates@gmail.com?subject=Workflow%20project)** · [LinkedIn](https://www.linkedin.com/in/chakradhar-reddy-471877420/) · [Upwork](https://upwork.com/freelancers/chakriautomates)

## One link, four employers

I tried three ways to remove duplicates from 13 job listings. Four records shared the same URL, but each had a different employer and title.

**How many rows survive each rule?**

<a href="https://chakri-automates.vercel.app/workflows.html#benchmark"><picture><source media="(max-width: 650px)" srcset="showcase/compact.svg"><img src="showcase/matches.svg" width="100%" alt="Of 13 listings, matching by URL keeps 10, employer keeps 12, and employer plus title keeps 13."></picture></a>

A URL match would throw away three rows. I’d flag those listings and check their requisition IDs before merging. [Try the matching rules yourself →](https://chakri-automates.vercel.app/workflows.html#benchmark)

<details>
<summary><strong>What happened with the lead lists?</strong></summary>

I combined two exports containing 18 and 15 rows. After standardizing case and removing the leading www., I counted **33 distinct hostnames**. A business can have several sites, so I’d still check the company behind each domain. Only aggregate results are public.

</details>

## Two ways to put down a phone

<p align="center"><a href="https://chakri-automates.vercel.app/#android"><img src="showcase/android.gif" width="464" alt="Android 16 recordings. FocusForge pauses YouTube on the left while Fliq detects three hand signs on the right."></a></p>

**[FocusForge](https://github.com/chakradharreddy141-netizen/focus-forge) · Android 2.0.1** — On the left, a seven-second hold gives me time to reconsider opening YouTube. When I only want to avoid Shorts, I can leave regular videos alone.

The timer, schedules and weekly review run offline. I tested an in-place upgrade from 1.8.0 to 2.0.1 on an emulator. My Shorts rule, 15-minute timer setting, focus history and 65 XP survived. [Explore the screens](https://chakri-automates.vercel.app/#focusforge) · [Download the signed APK](https://github.com/chakradharreddy141-netizen/focus-forge/releases/download/v2.0.1/FocusForge-v2.0.1.apk)

**[Fliq](https://github.com/chakradharreddy141-netizen/Fliq)** · On the right, the front camera recognizes an open palm, a thumbs-up and a peace sign. The percentages show confidence for individual frames. [Watch the gestures](https://chakri-automates.vercel.app/#fliq).

Both recordings came from my Android 16 phone.

## What happens when one fare doubles and another halves?

With equal weights, the two changes cancel out in a geometric mean. The average ticket price can still fall. [Move the two fare sliders](https://chakri-automates.vercel.app/#apix) to see why.

[![APIx switching time periods and comparing fares across routes](showcase/fares.gif)](https://chakri-automates.vercel.app/apix.html)

**[APIx](https://github.com/chakradharreddy141-netizen/airfare-index)** · I built this dashboard with Python, FastAPI and SQLite. The recording uses 5,004 simulated fares across six routes. [See the index tests](https://chakri-automates.vercel.app/apix.html).

**[Purna](https://github.com/chakradharreddy141-netizen/purna)** · I took a screenshot of that chart and converted it to WebP in my browser. The file shrank **55.8%** at the same dimensions. [Compare the fine print](https://chakri-automates.vercel.app/purna.html).

## Try the edge cases

These workflow replays use synthetic data and simulated external services.

- **[Sales inbox](https://chakri-automates.vercel.app/workflows.html#mail)** — Which two of six replies should get a draft? [Inspect the report](https://chakri-automates.vercel.app/media/sample-report.pdf).
- **[Résumé intake](https://chakri-automates.vercel.app/workflows.html#intake)** — Choose malformed JSON to see where the parser stops. [Check the successful records](https://chakri-automates.vercel.app/media/sample-records.json).
- **[Hiring research](https://chakri-automates.vercel.app/workflows.html#jobs)** — Follow 12 search hits into a seven-row workbook.
- **[North Star](https://chakri-automates.vercel.app/#support)** — Pick order #333 and choose **Still missing**. Compare that experiment with the [original support bot](https://chakri-automates.vercel.app/north-star.html).

---

**What did you do twice today?** [Estimate the hours](https://chakri-automates.vercel.app/#estimate) or [email me the steps](mailto:chakri.automates@gmail.com?subject=Workflow%20project) and the last time something went wrong.
