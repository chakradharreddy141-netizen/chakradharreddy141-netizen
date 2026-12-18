[![Chakri — Tools for the work you do twice. Automation, web and Android.](threads.svg)](https://chakri-automates.vercel.app/)

# Chakradhar Reddy

I’m Chakri, a mathematics student at BITS Pilani. I build automation for small teams, browser tools and Android apps.

**[Explore the portfolio](https://chakri-automates.vercel.app/)** · [Email me](mailto:chakri.automates@gmail.com) · [LinkedIn](https://www.linkedin.com/in/chakradhar-reddy-471877420/) · [Upwork](https://upwork.com/freelancers/chakriautomates)

## Three rows a URL match would drop

Four job listings shared a link. Each had a different employer and title. Here’s what would survive a spreadsheet cleanup on the same 13 records.

| Keep one row per… | Retained | Discarded |
| --- | ---: | ---: |
| URL | 10 | 3 |
| Employer | 12 | 1 |
| Employer and title | 13 | 0 |

I’d flag shared links for review and check requisition IDs before merging. Across two separate lead lists, I also found **33 distinct hostnames in 33 rows**. That tells me where exact matching stops being useful.

**[Try the three rules →](https://chakri-automates.vercel.app/workflows.html#benchmark)** · [Synthetic hiring workflow](https://chakri-automates.vercel.app/workflows.html#jobs)

<details>
<summary><strong>Two more workflows · What reaches a human reviewer?</strong></summary>

**[Sales inbox](https://chakri-automates.vercel.app/workflows.html#mail)** — Six messages went in. Two interested prospects got drafts linked to their original threads. No replies went out. [Open the one-page report](https://chakri-automates.vercel.app/media/sample-report.pdf).

**[Résumé intake](https://chakri-automates.vercel.app/workflows.html#intake)** — Three sample PDFs became five-field records. Missing phone numbers stayed blank. A fourth, malformed model response stopped the parser before it could create a row. [Inspect the JSON](https://chakri-automates.vercel.app/media/sample-records.json).

</details>

*The table uses aggregate counts from saved records. The email, résumé and hiring replays use synthetic data.*

## A mathematics problem you can drag

[![APIx recording switching between time periods and comparing routes](showcase/fares.gif)](https://chakri-automates.vercel.app/apix.html)

**APIx** · Python, FastAPI, SQLite

Double one fare and halve another. With equal weights, the index lands right back at 100. The average ticket price can still fall. [Try it with two sliders](https://chakri-automates.vercel.app/#apix), then see how the [six-route implementation](https://github.com/chakradharreddy141-netizen/airfare-index) handles missing observations.

The recording uses 5,004 simulated fares. I used a screenshot of this same dashboard to test [Purna](https://github.com/chakradharreddy141-netizen/purna), my browser file workbench. The WebP was **55.8% smaller** at the same dimensions. [Compare the chart lettering yourself](https://chakri-automates.vercel.app/purna.html).

## Two Android experiments

<table>
<tr>
<td width="50%" valign="top">

**[FocusForge](https://github.com/chakradharreddy141-netizen/focus-forge)**

What if opening YouTube took seven seconds of deliberate effort?

<a href="https://chakri-automates.vercel.app/#focusforge"><img src="showcase/focus.png" width="205" alt="FocusForge blocking YouTube with a seven-second hold"></a>

[Watch the YouTube block →](https://chakri-automates.vercel.app/#focusforge)

</td>
<td width="50%" valign="top">

**[Fliq](https://github.com/chakradharreddy141-netizen/Fliq)**

Can a phone tell a thumbs-up from a peace sign as my hand moves?

<a href="https://chakri-automates.vercel.app/#fliq"><img src="showcase/fliq.png" width="205" alt="Fliq detecting a Victory sign on Android 16"></a>

[Watch three signs register →](https://chakri-automates.vercel.app/#fliq)

</td>
</tr>
</table>

Recorded on my Android 16 phone. Fliq recognized an open palm, a thumbs-up and a peace sign in this clip. The percentages are per-frame confidence scores.

## Try to break something

- [Enter order #333](https://chakri-automates.vercel.app/#support) and choose **Still missing**. Compare that design experiment with the [original North Star prototype](https://chakri-automates.vercel.app/north-star.html).
- [Give the résumé parser malformed JSON](https://chakri-automates.vercel.app/workflows.html#intake). See where the record stops.
- [Change the time spent on one recurring task](https://chakri-automates.vercel.app/#estimate). The calculator turns your numbers into an editable project brief.

**Have a workflow in mind?** [Tell me what you repeat](mailto:chakri.automates@gmail.com?subject=Workflow%20project) and the last time an exception made you start over.
