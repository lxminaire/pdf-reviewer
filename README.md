# PDF to reviewer

Drop in a PDF and get a whole interactive study reviewer built from it: summaries, key terms, flashcards, quizzes and drills. Everything runs in the browser, and your file never leaves your device.

**Live:** https://lxminaire.github.io/pdf-reviewer/

## Three designs

- **Crossword:** your key terms built into a real crossword, with their definitions as the clues. Also has Fill in the blank, Quick clues, an Overview and a Terms list.
- **Study desk:** a corkboard with highlighted notes you can cover up, index cards, sticky notes, a matching game and a graded pop quiz.
- **Chalkboard:** each topic written on a classroom board with the key words rubbed out. You type them back in, then practise with questions.

Switch designs at any time from the top bar. Your progress is saved in the browser.

## How it works

- [pdf.js](https://mozilla.github.io/pdf.js/) reads the text from the PDF and finds its headings.
- **Quick mode** (offline) pulls out definitions, key terms and sentences to build the cards, quizzes and puzzles.
- **Smart mode** uses Claude to write the study material. It only appears when the page runs as a Claude artifact on claude.ai. Anywhere else, the app builds in Quick mode.

PDFs need selectable text. Scanned pages with no text layer won't work.

## Run it locally

It's one static file with no build step:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Docs

- [docs/PRODUCT.md](docs/PRODUCT.md): who it's for and what it should do
- [docs/DESIGN.md](docs/DESIGN.md): the design system for all three designs
