[![The cover of the Patient Tracker overview](images/00-cover.png)](docs/patient-tracker-overview.pdf)

**[Read the overview (PDF)](docs/patient-tracker-overview.pdf)** · two pages: what the guide is, what is in the repository, how it is built and its limits

**[Open the guide](https://adhamreda11.github.io/patient-tracker/)**

# Android Patient Tracker: the defence guide

A single-page guide to the Android Patient Tracker project, built from the final 37-page project file. It walks through the system in the order a discussion does: what the app does, the three actors, every diagram shown and explained element by element, the design decisions with the alternative the file rejects, the schedule, a question bank, and a glossary.

The page is one self-contained `index.html`: the fonts are embedded and the diagrams are redrawn from the original drawio sources. The chat panel answers from the page's own content first, and when the page does not cover the question it asks a general model over the network and marks that answer as not coming from the file.

## At a glance

| | |
| --- | --- |
| **Source** | the final project file, 37 pages |
| **Figures** | 28, every one shown and explained element by element |
| **Use cases** | 18, described |
| **Design decisions** | 6, of which 5 name the alternative the file rejects |
| **Glossary** | 30 terms |
| **Question bank** | 116 questions with answers, in 16 chapters |
| **Schedule** | 12 tasks across 5 phases, 18 November to 5 December 2026 |
| **Actors** | Patient, Doctor, Administrator |
| **Language** | Egyptian Arabic, right to left, technical terms kept in English as the file writes them |
| **Chat** | answers from the page first; a general model over the network for what the page does not cover, marked as not from the file |

## What is in this repository

```
README.md                          this file
index.html                         the guide, one self-contained file
docs/patient-tracker-overview.pdf  the overview, two pages
TRACE.csv                          597 rows, each naming the source page it came from
images/00-cover.png                page 1 of the overview, used as the cover here
LICENSE                            MIT
```

## How the page is built

- Every figure is redrawn as inline SVG from the project's own `.drawio` files, not traced from the PDF, so the labels are the file's labels. Where the file and its diagrams spell something in a particular way, the page keeps that spelling.
- One embedded Arabic typeface with a Latin companion, no CDN, one accent colour, light and dark themes, print stylesheet, keyboard-reachable controls, and a mobile layout down to 320 px.
- The page states which sentences come from the file and which are the guide's own explanation of how to read a diagram.
- The chat panel matches a question against the page's content and answers from it. When the page does not cover the question, it asks a general model over the network, and the answer is labelled as not coming from the file. When two entries score close together, the answer says which one it chose.

## Limitations

- **The app is not here.** This repository holds the guide to the analysis and design, not the Android source.
- **The page is in Egyptian Arabic.** Technical terms stay in English exactly as the project file spells them.
- **The chat is two-tier.** Tier one answers from the page's content and says when a question is outside it. Tier two is a general model over the network, used only when the page does not cover the question, and its answer is marked as not from the file.

---

Code in this repository is [MIT licensed](LICENSE). The written documents and images are © 2026 Adham Reda.
