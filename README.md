# Comfort TV Curated Skip-List, Holiday Specials & Bottle Episodes Index

Original editorial episode-tagging datasets spanning **204 classic Western sitcoms, animated series, and cozy TV shows**: **715 skip-list warnings** (522 tearjerkers/sad, 146 extreme cringe, 47 clip shows), **1123 seasonal holiday episodes** (Halloween, Thanksgiving, Christmas, Valentine's Day), and **38 classic bottle episodes**.

> **Interactive Random Episode Picker & Live Cable Guide:** Want one-click mood-filtered random episodes ("Skip Sad & Cringe", "Halloween Marathon", "90s Sitcom Cable") with zero spoilers? Use **[ComfortTV Live](https://tv.cleartoolhub.com)** ([Technical Dossier](https://cleartoolhub.com/workbenches/comforttv/)).

## Clean-Room Content Scope

To respect copyright and licensing boundaries, this repository publishes **only our original editorial classification tags and brief mood-warning notes** indexed by show name, broadcast code (`SxxExx`), episode title, and numeric TVMaze episode ID. **Zero third-party plot summaries, ratings, scripts, or copyrighted poster imagery are redistributed.**

## Dataset Inventory

| File | Records | Format | Contents |
| --- | :---: | :---: | --- |
| `data/skip-list-episodes.json` / `.csv` | 715 | JSON + CSV | Tearjerker (522), extreme secondhand-cringe (146), and recap/clip-show (47) episode flags with brief spoiler-aware context |
| `data/holiday-episodes.json` / `.csv` | 1123 | JSON + CSV | Categorized Halloween, Thanksgiving, Christmas, and Valentine's Day specials for seasonal binge planning |
| `data/bottle-episodes.json` / `.csv` | 38 | JSON + CSV | Single-location, dialogue-driven classic bottle episodes (e.g., *Dinner Party*, *Cooperative Calligraphy*, *Fly*) |

## Benchmark Preview: Iconic Skip-List Entries

| Show | Code | Episode Title | Category | Curated Mood Note |
| --- | --- | --- | --- | --- |
| Futurama | S05E02 | Jurassic Bark | sad | [Pet Loss] Seymour waits patiently outside Panucci's Pizza for Fry for twelve years. Widely considered television's biggest tearjerker. |
| The Office | S06E12 | Scott's Tots | cringe | [Severe Cringe] Maximum secondhand embarrassment as Michael breaks a decade-old college tuition promise to high school seniors. |
| Scrubs | S03E14 | My Screw Up | sad | [Funeral / Twist] Devastating funeral twist where Dr. Cox realizes Ben has passed away. |
| How I Met Your Mother | S06E13 | Bad News | sad | [Family Grief] Infamous hidden countdown ending with Marshall learning his father suddenly passed away. |
| Avatar: The Last Airbender | S02E15 | Book Two: Earth - Chapter Fifteen: The Tales of Ba Sing Se | sad | [Family Grief] Iroh's 'Leaves from the Vine' tribute to his late son Lu Ten guarantees tears. |
| Buffy the Vampire Slayer | S05E16 | The Body | sad | [Sudden Grief] Unflinching, music-free masterpiece on sudden grief; impossible for casual dinner viewing. |
| The Office | S06E14 | The Banker | clipshow | [Clip Show / Recap] Clip-show episode framing highlights from earlier seasons around a Sabre due-diligence visit. |
| The Office | S05E06 | Employee Transfer | sad | [Breakup Heartbreak] Painfully quiet car ride to Nashua as Michael and Holly realize corporate is splitting them up. |

## Quick Start

```bash
npm test
```

```python
import pandas as pd
holidays = pd.read_csv("data/holiday-episodes.csv")
print(holidays[holidays["holidayType"] == "halloween"]["showTitle"].value_counts().head(10))
```

## Suggest a Missing Tearjerker or Holiday Episode

Disagree with a skip tag or notice a missing Thanksgiving/Halloween special? Open a **[Data Correction Issue](https://github.com/cleartoolhub/comfort-tv-episode-guides/issues/new/choose)** with the show name and `SxxExx` code.

---
Maintained by **[ClearToolHub](https://cleartoolhub.com)** | Live Episode Picker: **[https://tv.cleartoolhub.com](https://tv.cleartoolhub.com)**
