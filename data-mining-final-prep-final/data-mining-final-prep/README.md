# Data Mining Final Preparation

A responsive React + TypeScript + Vite study site built around the 12 supplied Data Mining lecture PDFs and the official `Sample Questions(1).pdf`.

## What is included

- **12 lectures only** (Lectures 1–12; Lectures 13–15 are intentionally excluded).
- 158 theory concepts with English definitions, Mongolian explanations, worked intuition, examples, exam focus, short/full English answers and key vocabulary.
- 34 Python/library code walkthroughs with purpose and line-by-line explanations.
- 36 oral-exam practice questions.
- Formula sheets, comparisons and quick-review sections.
- Flashcards with remembered/difficult tracking.
- All four official sample variants and all 16 original question wordings.
- Eight official coding questions with illustrative Python code answers.
- Random mock exams with the official structure: 2 theory + 2 coding, 5 points each, 20 points total.
- Dark mode, concept search, responsive mobile layout and browser-local progress.

See [`CONTENT_AUDIT.md`](./CONTENT_AUDIT.md) for the lecture-by-lecture source coverage map.

## Run locally

1. Install Node.js 20 or later.
2. In this directory, run `npm install`.
3. Run `npm run dev`.
4. Open the localhost URL printed by Vite.

For production: `npm run build`, then `npm run preview`.

## Assessment notes

The mock exam always selects two theory and two coding questions. Its score is a **transparent keyword-coverage estimate**, not an AI grader and not a prediction of the instructor's mark. Compare each answer with the model answer and check whether you explained the definition, mechanism, example, assumptions/limitations and relevant metric.

The exam does not require executing Python during the test. The code examples are there to help explain libraries, functions and workflow accurately.

## Progress and privacy

Study progress is stored in this browser using `localStorage`; it does not sync across devices. No backend or account is required.

## Source and verification

Lecture concepts were expanded against the supplied Lecture 1–12 PDF text and slide headings. The official question strings were checked against the supplied sample PDF (16 of 16 matched after normalizing PDF line-wrap hyphenation). TypeScript content data passes a standalone `tsc` check. A full Vite production build could not be completed in this environment because dependency installation timed out; run `npm install` and `npm run build` locally to complete that final environment-dependent check.
