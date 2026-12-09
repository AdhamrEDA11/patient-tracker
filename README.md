[![The cover of the Android Patient Tracker defence guide](images/00-cover.png)](docs/defence-guide.pdf)

**[Read the defence guide (PDF)](docs/defence-guide.pdf)** · 102 pages, with every diagram, every design decision and the question bank

# Android Patient Tracker: the defence guide

An Android app for a single clinic, taking patient records, appointments, prescriptions and payment off paper, documented the way the project discussion reads it: what the system does, each diagram explained in order, why each design decision was taken, and the questions it invites.

## At a glance

| | |
| --- | --- |
| **System** | One clinic: patient record, appointment, prescription, payment |
| **Actors** | Patient, Doctor, Administrator |
| **Diagrams** | 18, each explained in the order it is read |
| **Use cases** | 14, described |
| **Design decisions** | 11, each with the reason and the alternative rejected |
| **Glossary** | 84 terms |
| **Question bank** | 163 questions, each answered |
| **Language** | Egyptian Arabic, right to left |
| **Guide** | 102 pages, printed from `index.html` |

## What is in this repository

```
README.md                 this file
index.html                the guide as one page; the PDF is printed from it
docs/defence-guide.pdf    the guide, 102 pages
images/00-cover.png       the cover: page 1 of the PDF, rendered at 140 dpi
backups/                  four earlier versions of index.html, kept as they were
```

## The document

Five parts in the order the discussion goes:

1. **Overview** - what the app does, the three actors and what each one can reach, and what sits outside the system.
2. **The diagrams, one by one** - each diagram with what it shows, the reading order to follow, and what it cannot tell you.
3. **The design decisions** - why the model looks the way it does, and the alternative that was rejected.
4. **The question bank** - 163 questions with the answer to each, grouped by area.
5. **The glossary** - 84 terms, defined in the words the document uses.

The web page and the PDF are the same document. `index.html` carries a print stylesheet, so printing it gives the paginated PDF rather than a screenshot of a web page.

## Reproducing it

From a fresh clone, at the repository root:

```bash
google-chrome --headless=new --no-sandbox --disable-gpu \
  --no-pdf-header-footer --virtual-time-budget=20000 \
  --print-to-pdf=docs/defence-guide.pdf "file://$PWD/index.html"

pdftoppm -f 1 -l 1 -r 140 -png docs/defence-guide.pdf /tmp/cover
cp /tmp/cover-001.png images/00-cover.png
```

The print stylesheet starts each part on a new page and prints every question in the bank with its answer expanded. The PDF records a creation date, so a re-run matches page for page rather than byte for byte.

## Limitations

- **The app is not here.** This repository holds the analysis, the design and the guide built on them, not the Android source. No screen in it is a mock-up: the diagrams are the project's own.
- **The project folder is not published.** The guide links to the Drive folder the work was delivered in; that link only opens for someone with access.
- **The guide is in Egyptian Arabic.** Every other project here is in English, so the same work reads differently in this repository.

---

Code in this repository is [MIT licensed](LICENSE). The written documents and images are © 2026 Adham Reda.
