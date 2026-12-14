# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Single static HTML file (pdf-reviewer/index.html) published as a claude.ai artifact. Libraries load only from allowed CDNs (pdf.js 3.11.174 from cdnjs); no build step.

## Users

College students turning their own course material (lecture notes, readings, handouts) into a study reviewer. The same student uses it in different moments: long sit-down sessions on a laptop, short bursts on a phone between classes, and fast coverage right before an exam.

## Product Purpose

Drop in a PDF and get a complete, interactive reviewer built from it: overview, topic sections with key points, key terms, flashcards, multiple-choice and true/false questions. Success is a student who actually knows the material better after a session, not one who was merely entertained.

## Positioning

The reviewer is generated from the student's own document, so every card, question and term comes from their course, not a generic deck. The student chooses among several reviewer designs, each a different way of studying the same content, and progress carries across all of them.

## Operating Context

Used alongside lecture slides, textbook PDFs and handouts, around exams and weekly coursework. Content arrives in two qualities: Smart mode (Claude writes the material, on claude.ai) and Quick mode (heuristic extraction in the browser, rougher).

## Capabilities and Constraints

- One shared data model per reviewer: title, summary, sections {title, summary, points}, terms {term, def, section}, cards {q, a}, quiz {q, options, answer, explain}, tf {statement, answer, explain}.
- Shared progress in localStorage: XP, mastered cards, Leitner boxes, best scores, reviewed sections.
- Three designs total. Study desk is kept as is (confirmed by the user). Quest and Pulse are being replaced: the user found them generic/template-y, and their interactions (monster battles, swiping) did not make studying better.
- Each design must hold up on phone and laptop, light and dark.
- Runs in a sandboxed frame: no downloads, no alert/confirm, no remote images.

## Brand Commitments

Product name in the UI: "PDF to reviewer". Study desk design stays (corkboard, lined notes with highlighted terms, index cards with Leitner boxes, sticky-note glossary, matching game, red-pen pop quiz).

## Evidence on Hand

A built-in sample reviewer on photosynthesis (synthetic, labelled as sample). No testimonials, usage numbers or outcomes exist; do not invent any.

## Product Principles

- Interactions must earn their place by improving recall or understanding, not by decoration.
- Each design is a distinct way of studying, not a reskin of the same screens.
- Every piece of content shown comes from the student's document.
- Works for a 5-minute phone session and a 2-hour laptop session alike.
