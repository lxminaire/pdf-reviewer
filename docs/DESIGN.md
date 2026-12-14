---
name: PDF to reviewer
description: Drop in a course PDF, study it in one of three worlds (Crossword, Study desk, Chalkboard) that share one shell and one progress store.
colors:
  shell-ground: "#ffffff"
  shell-ground-dark: "#111214"
  shell-ink: "#111111"
  shell-ink-dark: "#f3f3f1"
  shell-muted: "#555555"
  shell-muted-dark: "#a9a9a9"
  shell-rule: "#e4e4e4"
  shell-soft: "#f4f4f2"
  shell-action-blue: "#2443ff"
  shell-notice-yellow: "#ffe14d"
  cross-ground: "#ffffff"
  cross-ground-dark: "#222222"
  cross-ink: "#111111"
  cross-ink-dark: "#f2f2f2"
  cross-panel: "#f3f3f3"
  cross-panel-dark: "#2c2c2c"
  cross-rule: "#e2e2e2"
  cross-muted: "#595959"
  cross-muted-dark: "#b4b4b4"
  cross-grid-black: "#000000"
  cross-band: "#111111"
  highlighter-yellow: "#ffd60a"
  sky-word: "#8ec5ff"
  sky-word-dark: "#3b6fa8"
  sky-ink: "#0c2a4d"
  solved-navy: "#0b2f80"
  error-red: "#e5383b"
  error-tint: "#ffe1e1"
  desk-cork: "#b9834d"
  desk-cork-dark: "#2a1d12"
  desk-paper: "#ffffff"
  desk-paper-dark: "#1f1d1a"
  desk-pen-ink: "#1d2433"
  desk-rule-blue: "#cfe0f6"
  desk-highlighter: "#ffe94d"
  desk-highlighter-pink: "#ff9ccd"
  desk-ballpoint-blue: "#2349c9"
  desk-red-pen: "#d9302a"
  desk-bar-walnut: "#7a4d22"
  desk-sticky-yellow: "#fff176"
  room-ground: "#141f1b"
  room-bar: "#121b18"
  slate: "#23352f"
  slate-light: "#33504a"
  wood-frame: "#6b4a2b"
  wood-ledge: "#57391f"
  chalk-white: "#f4f1e8"
  chalk-yellow: "#ffd84d"
  chalk-blue: "#8fb9d9"
  chalk-red: "#ff8a7a"
  chalk-panel: "#1f2e29"
  chalk-panel-line: "#33463e"
  chalk-muted: "#a8b7ae"
  chalk-tab-idle: "#b9c7bf"
  chalk-dark-ink: "#16211d"
typography:
  shell-display:
    fontFamily: "Figtree, system-ui, sans-serif"
    fontSize: "clamp(36px, 5.4vw, 52px)"
    fontWeight: 800
    lineHeight: 1.04
    letterSpacing: "-0.02em"
  shell-body:
    fontFamily: "Figtree, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.55
  cross-title:
    fontFamily: "Libre Franklin, Figtree, sans-serif"
    fontSize: "clamp(24px, 3.2vw, 34px)"
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "-0.02em"
  cross-clue-card:
    fontFamily: "Libre Franklin, Figtree, sans-serif"
    fontSize: "clamp(20px, 2.6vw, 27px)"
    fontWeight: 600
    lineHeight: 1.3
  cross-clue-bar:
    fontFamily: "Libre Franklin, Figtree, sans-serif"
    fontSize: "17px"
    fontWeight: 500
    lineHeight: 1.35
  cross-clue:
    fontFamily: "Libre Franklin, Figtree, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.38
  cross-stat:
    fontFamily: "Libre Franklin, Figtree, sans-serif"
    fontSize: "32px"
    fontWeight: 800
    lineHeight: 1.15
    fontFeature: "tnum"
  cross-label:
    fontFamily: "Libre Franklin, Figtree, sans-serif"
    fontSize: "15px"
    fontWeight: 700
    lineHeight: 1.2
  desk-hand:
    fontFamily: "Caveat, cursive"
    fontSize: "clamp(34px, 4.6vw, 52px)"
    fontWeight: 700
    lineHeight: 1
  desk-body:
    fontFamily: "Figtree, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: "32px"
  chalk-heading:
    fontFamily: "Schoolbell, cursive"
    fontSize: "clamp(32px, 4.4vw, 48px)"
    fontWeight: 400
    lineHeight: 1.05
  chalk-question:
    fontFamily: "Schoolbell, cursive"
    fontSize: "clamp(24px, 3vw, 34px)"
    fontWeight: 400
    lineHeight: 1.3
  chalk-line:
    fontFamily: "Schoolbell, cursive"
    fontSize: "clamp(20px, 2.3vw, 27px)"
    fontWeight: 400
    lineHeight: 1.5
  chalk-sub:
    fontFamily: "Schoolbell, cursive"
    fontSize: "clamp(17px, 1.9vw, 21px)"
    fontWeight: 400
    lineHeight: 1.3
  chalk-ui:
    fontFamily: "Atkinson Hyperlegible, Figtree, sans-serif"
    fontSize: "16px"
    fontWeight: 700
    lineHeight: 1.55
  chalk-stamp:
    fontFamily: "Atkinson Hyperlegible, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.04em"
rounded:
  stamp: "4px"
  board: "6px"
  clue: "8px"
  control: "10px"
  bar: "12px"
  panel: "14px"
  card: "16px"
  sheet: "20px"
  dropzone: "24px"
  pill: "999px"
spacing:
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "24px"
  gutter: "clamp(14px, 3vw, 28px)"
  container: "1240px"
  target: "44px"
components:
  shell-switch-on:
    backgroundColor: "#ffffff"
    textColor: "{colors.shell-ink}"
    rounded: "{rounded.pill}"
    padding: "6px 14px"
    height: "40px"
  shell-primary:
    backgroundColor: "{colors.shell-action-blue}"
    textColor: "#ffffff"
    rounded: "{rounded.pill}"
    padding: "12px 26px"
    height: "50px"
  cross-button:
    backgroundColor: "{colors.cross-ground}"
    textColor: "{colors.cross-ink}"
    typography: "{typography.cross-label}"
    rounded: "{rounded.pill}"
    padding: "9px 18px"
    height: "44px"
  cross-button-yellow:
    backgroundColor: "{colors.highlighter-yellow}"
    textColor: "{colors.cross-ink}"
    rounded: "{rounded.pill}"
  cross-button-black:
    backgroundColor: "{colors.cross-ink}"
    textColor: "{colors.cross-ground}"
    rounded: "{rounded.pill}"
  cross-tab-selected:
    backgroundColor: "{colors.cross-ink}"
    textColor: "{colors.cross-ground}"
    rounded: "{rounded.pill}"
    padding: "9px 16px"
    height: "42px"
  cross-cell-active:
    backgroundColor: "{colors.highlighter-yellow}"
    textColor: "{colors.cross-ink}"
  cross-cell-word:
    backgroundColor: "{colors.sky-word}"
    textColor: "{colors.cross-ink}"
  cross-clue-bar:
    backgroundColor: "{colors.sky-word}"
    textColor: "{colors.sky-ink}"
    typography: "{typography.cross-clue-bar}"
    rounded: "{rounded.bar}"
    padding: "12px 16px"
    height: "52px"
  cross-blank-input:
    backgroundColor: "{colors.cross-panel}"
    textColor: "{colors.cross-ink}"
    rounded: "6px 6px 0 0"
    padding: "0 8px"
    height: "36px"
  chalk-button:
    backgroundColor: "{colors.chalk-yellow}"
    textColor: "{colors.chalk-dark-ink}"
    typography: "{typography.chalk-ui}"
    rounded: "{rounded.control}"
    padding: "10px 18px"
    height: "50px"
  chalk-ledge-input:
    backgroundColor: "{colors.chalk-dark-ink}"
    textColor: "{colors.chalk-white}"
    rounded: "{rounded.control}"
    padding: "10px 14px"
    height: "50px"
  chalk-tab-selected:
    backgroundColor: "{colors.chalk-yellow}"
    textColor: "{colors.chalk-dark-ink}"
    rounded: "{rounded.clue}"
    padding: "9px 16px"
    height: "42px"
  chalk-topic-on:
    backgroundColor: "{colors.chalk-yellow}"
    textColor: "{colors.chalk-dark-ink}"
    rounded: "{rounded.clue}"
    padding: "10px 8px"
    height: "44px"
  chalk-panel:
    backgroundColor: "{colors.chalk-panel}"
    textColor: "{colors.chalk-white}"
    rounded: "{rounded.panel}"
    padding: "16px"
  desk-button:
    backgroundColor: "{colors.desk-paper}"
    textColor: "{colors.desk-pen-ink}"
    rounded: "{rounded.control}"
    padding: "10px 18px"
    height: "46px"
---

# Design System: PDF to reviewer

## Overview

**Creative North Star: "One Hallway, Three Classrooms"**

The reviewer is a plain, quiet hallway (the shared shell: home page, black app bar, design switcher) with three doors off it. Behind each door is a complete study room with its own materials, type and colour, scoped under a theme class on `#app`: `.t-cross` is a newsprint puzzle page, `.t-desk` is a student's desk with cork, ruled paper and index cards, and `.t-chalk` is a lecture-hall board in a wood frame. The rooms never borrow from each other. The hallway stays neutral so the rooms can be loud in their own idiom, and the same document and the same progress walk through every door.

Each room is a different way of studying, not a reskin. The Crossword turns the document's key terms into a generated grid whose clues are their definitions. The Chalkboard writes each topic as board work with key words rubbed out, and the student chalks them back in line by line. The Study desk (kept unchanged from the earlier build) offers highlighted notes with cover-up, Leitner index cards, a sticky-note glossary, a matching game and a red-pen pop quiz. Every interaction must improve recall; mechanics that only decorate (the retired monster battles and swipe decks) are rejected.

Rejected outright: the generic flip-card app, template quiz cards, gamified battle mechanics, and any element that reads as a costume rather than a real material of its room.

**Key Characteristics:**
- One neutral shell (Figtree, white or near-black, blue focus ring) hosting three self-contained worlds.
- Each world is a real, physical study material: a newsprint crossword, a desk of paper goods, a slate board.
- Term recall is typed, never tapped: the student produces the word, the interface does not offer it.
- Progress is never silently erased: solved words lock, chalked-in terms are stamped DONE.
- Light and dark in Crossword and Study desk; the Chalkboard room is dark in both schemes.

## Colors

The shell is monochrome with one action blue; each world carries its own small, material palette and never shares accents with the others.

### Shell
- **Shell Ground / Ink** (#ffffff / #111111; dark #111214 / #f3f3f1): home page and busy dialog ground and text, set with `light-dark()`.
- **Action Blue** (#2443ff): the primary Build button, the drop zone's filled state, the progress bar and the global focus ring (3px outline, 2px offset). Nowhere inside a world.
- **App Bar Black**: each world sets its own bar (`--tbar`): #111 Crossword, #7a4d22 / #170f08 Study desk, #121b18 Chalkboard. The bar text is always white; the selected switcher pill is white with #111 text.
- **Notice Yellow** (#ffe14d): the one-line note strip under the bar (for example, Quick mode fallback).

### Crossword (`.t-cross`)
- **Newsprint White / Ink** (#ffffff / #111111; dark ground #222222, ink #f2f2f2): the page ground and all text.
- **Grid Black** (#000000): the 3px grid frame, the 1px cell gaps and blocked squares. Cells stay white in dark mode; the grid is a printed object, not a themed surface.
- **Highlighter Yellow** (#ffd60a): the active cell only, the timer chip, the Explain this term button, the focused fill-in gap, the puzzle-complete panel, underlined key terms in Overview, and text selection.
- **Sky Word** (#8ec5ff; dark #3b6fa8 for bar and clue rows, ink #0c2a4d / #ffffff): the cells of the active word, the sticky clue bar and the active clue row.
- **Solved Navy** (#0b2f80): letters of a solved word. Correct fill-in gaps use #1d4ed8 border on #dbe9ff.
- **Error Red** (#e5383b on #ffe1e1): wrong letters after Check word, wrong fill-in answers, and the red corner flag on revealed cells.
- **Panel Grey** (#f3f3f3 / #2c2c2c) and **Rule** (#e2e2e2 / #3a3a3a), **Muted** (#595959 / #b4b4b4): stats panel, hover fills, row rules, enumerations.

### Study desk (`.t-desk`, kept as built)
- **Cork** (#b9834d / #2a1d12) with a two-layer dot texture; **Paper** (#ffffff / #1f1d1a); **Pen Ink** (#1d2433 / #ece8e1).
- **Rule Blue** (#cfe0f6) every 32px with a pink margin line; **Highlighter** (#ffe94d / #7d6c00) and **Pink Highlighter** (#ff9ccd) for peeled cover-ups.
- **Ballpoint Blue** (#2349c9 / #93b2ff) for handwriting and selected states; **Red Pen** (#d9302a / #ff7d72) for marks, ticks and the score stamp.
- **Sticky notes**: #fff176, #ffadd2, #9fd7ff, #ffc580 (plus #c9f29b, #d5c2ff for matched pairs).

### Chalkboard (`.t-chalk`)
- **Room Ground** (#141f1b) and **Room Bar** (#121b18): dark in both colour schemes (`color-scheme: dark`).
- **Slate** (#23352f, lit by a radial from #33504a to #1f302a) inside a **Wood Frame** (#6b4a2b) with a **Ledge** gradient to #57391f.
- **Chalk White** (#f4f1e8): the active line, practice questions, UI text. Inactive lines use the same chalk at .64 alpha.
- **Yellow Chalk** (#ffd84d): board headings, chalked-in (done) words, DONE stamps, the selected tab, the selected topic and the primary ledge button.
- **Blue Chalk** (#8fb9d9): the active gap (dashed underline and hint letters), the ledge input border, coaching messages, and the NOW tag.
- **Chalk Red** (#ff8a7a): the wrong option on the Practice board.
- **Side panels** (#1f2e29 on #33463e lines, muted #a8b7ae): topic list and terms on this board.

### Named Rules
**The Separate Rooms Rule.** A world's accent never appears in another world. Highlighter yellow (#ffd60a) and yellow chalk (#ffd84d) are different materials and are never swapped; the shell's action blue never enters a world.

**The One Yellow Per Grid Rule.** In the Crossword, exactly one cell is yellow at a time (the cursor); the word under it is sky blue. If two cells are yellow, the cursor is lost.

**The Chalk Fade Rule.** Only the active board line is full chalk white; every other line sits at .64 alpha (`rgba(244,241,232,.64)`), legible but recessive. A completed board lifts every line to full chalk.

## Typography

**Shell Font:** Figtree (system-ui fallback) for the home page, app bar, toasts and the Study desk's body text.
**Crossword Font:** Libre Franklin throughout, weights 500 to 800; heavy (800) for clue numbers, titles and stats. One family, no display pairing: the newsprint voice comes from weight contrast.
**Study desk Fonts:** Caveat 700 for handwriting (labels, card answers, sticky fronts, red-pen marks) over Figtree.
**Chalkboard Fonts:** Schoolbell for writing on the board only (headings, lines, questions, explanations); Atkinson Hyperlegible 400/700 for every control, panel, list and input.

### Hierarchy
- **Shell display** (800, clamp(36px, 5.4vw, 52px), 1.04, -0.02em): the home headline only.
- **Crossword title** (800, clamp(24px, 3.2vw, 34px), 1.08, -0.02em): document title in the black band. Sheet headings 800 at clamp(24px, 3vw, 30px); section heads 800 at 18px over a 2px ink rule.
- **Crossword clue card** (600, clamp(20px, 2.6vw, 27px), 1.3): the Quick clues definition. The letter pattern beneath is 800 with .28em tracking.
- **Crossword clue bar** (500, 17px, 1.35) with the number and direction in 800; clue rows 16px at 1.38 with an 800 number in a 30px column and the enumeration in muted 600.
- **Grid letters** (700, 56% of cell width, uppercase) and clue numbers (600, 22% of cell, min 9px), sized by container query so the grid scales with no breakpoints.
- **Crossword stats** (800, 32px, tabular figures) over 14px muted labels.
- **Chalk heading** (Schoolbell 400, clamp(32px, 4.4vw, 48px), 1.05, yellow chalk); **board line** (clamp(20px, 2.3vw, 27px), 1.5, max 46ch); **sub line** (clamp(17px, 1.9vw, 21px), 1.3, #c9d6cf); **practice question** (clamp(24px, 3vw, 34px), 1.3, max 34ch).
- **Chalk UI** (Atkinson Hyperlegible 700, 15 to 18px): tabs, buttons, options, ledge input (18px), panel heads (14px muted).
- **Desk hand** (Caveat 700, clamp(34px, 4.6vw, 52px), line-height 1) for the paper label; in-page hand headings 34px on the 32px rule.

### Named Rules
**The Board Writing Rule.** Schoolbell is only for what a lecturer would write on the board. Anything the student operates (inputs, buttons, tags, lists) is Atkinson Hyperlegible, including the DONE stamp.

**The Weight Not Faces Rule.** The Crossword never adds a second family; hierarchy is Libre Franklin weight (500 to 800) and size.

## Layout

- **Container**: 1240px max, centred, gutters clamp(14px, 3vw, 28px), 64px bottom padding in every world.
- **Shell bar**: sticky, wrapping flex (8px by 12px gaps); controls 40 to 44px tall. The bar height is published as `--barh` so the Crossword clue bar can stick under it.
- **Crossword grid view**: two columns, grid board (1.3fr) and side (minimum 300px), collapsing to one column at 900px. The board width is `columns x 46px + 6px`, and above 900px it is also capped so the whole grid fits the viewport height (100dvh minus 230px). The clue lists go two-up, collapsing to one by container query at 520px.
- **Crossword sheets**: Fill in the blank 820px max, Quick clues 720px, Overview 780px, Terms 980px (three-column rows collapsing at 640px).
- **Chalkboard**: board plus a 320px side panel, collapsing at 900px. Board padding clamp(18px, 3.4vw, 38px) by clamp(16px, 3.6vw, 44px); the ledge bleeds to the frame edges and becomes sticky at the bottom below 700px so the answer field stays in reach on phones. Lines are spaced clamp(8px, 1.2vw, 14px).
- **Study desk**: tabs on paper, pane padded clamp(16px, 3vw, 34px), 32px ruled rhythm.
- **Targets**: every control is at least 42 to 44px tall (Chalkboard primaries 50px).
- **Breakpoints in use**: 600px, 640px, 700px, 860px, 900px.

## Elevation & Depth

The shell and the Crossword are flat: printed paper has no shadows, depth comes from the black frame, tonal panels and the 2px ink rules. The Study desk and the Chalkboard are physical rooms and use shadow to place real objects.

**Shadow Vocabulary**
- `inset 0 0 70px rgba(0,0,0,.38), 0 12px 30px rgba(0,0,0,.25)`: the slate board (vignetted surface, hung on the wall).
- `0 -8px 18px rgba(0,0,0,.3)`: the chalk ledge when it sticks to the bottom on phones.
- `0 0 0 8px <ground>`: the Crossword clue bar's halo, which masks content scrolling under the sticky bar. Not an elevation.
- `0 10px 30px rgba(0,0,0,.28)`, `0 10px 24px rgba(0,0,0,.25)`, `0 8px 14px rgba(0,0,0,.25)`, `0 6px 14px rgba(0,0,0,.25)`: desk pane, index card, sticky notes and paper label.

### Named Rules
**The Printed Page Rule.** Nothing in the Crossword casts a shadow. If an element needs separation, use the panel grey, a 2px ink border or the black frame.

## Shapes

- **Crossword**: square cells in a 3px black frame; everything the student presses is a pill (999px): tabs, buttons, timer chip, score bar, tags. Panels 16px, the Quick clues card 20px with a 3px ink border, the clue bar 12px, clue rows 8px. Fill-in gaps are an underline input (3px bottom border, 6px top corners).
- **Chalkboard**: the board 6px inside a wood border clamp(8px, 1.4vw, 14px) thick (6px on Overview boards); controls 10px; tabs and topic rows 8px; panels 14px; the DONE stamp a 4px box with a 2px yellow border at -4deg. Gaps are a 3px dashed blue underline; rubbed-out words are soft oval smudges sized to the word length.
- **Study desk**: paper at 4 to 8px, folder tabs 12px top corners, sticky notes square with a translucent tape strip and a slight rotation, the red-pen score stamp a 4px circle at -10deg.
- **Shell**: drop zone 24px with a 2.5px dashed border, design cards 20px, pills elsewhere.

## Components

### Shell: app bar and design switcher
Quiet and identical in every world. A sticky bar on the world's `--tbar` colour: a translucent white New PDF pill, the document title (700, 15px, ellipsis), and a segmented switcher (Crossword, Study desk, Chalkboard) whose pressed item is a white pill with #111 text. Toasts are #111 pills of Figtree 15px that rise and fade over 1.4s.

### Crossword
- **Grid** (signature): white cells, black blocks, 1px black gaps; states are active (yellow), word (sky), solved (navy letters, locked against edits), wrong (red on #ffe1e1 after Check word), revealed (red corner flag). A solved word's cells pop (scale 1.18, .5s). A hidden 1px input receives typing so mobile keyboards open; Tab and Escape leave the grid, arrows move, Space turns direction, Enter checks the word, Backspace deletes and steps back.
- **Clue bar**: sticky under the app bar, sky blue, "12 Across" in 800 then the clue and its enumeration.
- **Action buttons**: outlined pill (2px ink) for Check word and Reveal a letter; yellow pill for Explain this term; black pill for the next step (Next puzzle, Check). Hover fills panel grey.
- **Clue lists**: Across and Down under 2px ink rules; the active clue row is sky; solved clues are muted and struck through.
- **Note panel**: 2px ink border, 16px radius, slides in; shows the term and its full definition when a word is solved, or another line from the document for Explain this term, with the source section in muted 14px. The finished puzzle panel is solid yellow.
- **Fill in the blank**: document sentences grouped by section with inline underline gaps sized to the answer; focused gap turns yellow; a sticky black pill score bar at the bottom holds Check answers (yellow) and Clear.
- **Quick clues**: one card with the definition, a letter pattern that fills from Hint, and a typed answer row (Check, Hint, Skip); wrong answers shake the card.
- **Terms list**: term (800, 18px), definition, section; a yellow tag marks terms already solved.

### Chalkboard
- **Board** (signature): heading in yellow chalk, a sub line "Topic 2 of 5 · 3 of 8 rubbed-out words chalked back in", then the lines. The active gap shows a dashed blue underline plus any hint letters; other gaps are smudges; chalked-in words are yellow chalk and write on from the left (.9s clip reveal). A line whose gaps are all filled carries a DONE stamp.
- **Ledge**: wood strip under the board with the answer input (dark slate, 2px blue chalk border, yellow focus outline), Chalk it in (yellow), and Hint, Skip and Show it as line buttons (translucent black, 2px chalk border). Complete boards offer Next topic and Wipe and redo this board.
- **Tabs**: Board work, Practice, Overview, Terms on the dark room bar; the selected tab is yellow chalk with dark ink.
- **Side panels**: Topics (each with a tabular done/total count, the current one yellow) and Terms on this board with a status tag: DONE (yellow), NOW (blue), ON BOARD, TOPIC. A term whose word is still rubbed out is listed as "Hidden word, N letters" with its meaning, which doubles as a hint.
- **Practice board**: a question in Schoolbell on the slate with lettered options (2px translucent chalk border, 12px radius, A to D or 1 to 4 keys); right turns yellow, wrong turns chalk red, the explanation is written in blue chalk, then Next question on the ledge.
- **Overview**: each section on its own small framed board (6px wood border), headings in yellow Schoolbell, key terms in yellow chalk.
- **Terms**: searchable panel cards showing term, meaning, topic and status (Chalked in, Still rubbed out, Not on a board).

### Study desk (kept unchanged)
Corkboard view with a rotated paper label, folder tabs, ruled paper notes with highlighted terms and a cover-up toggle, Leitner index cards that flip (.55s overshoot), sticky-note glossary, a dashed-card matching game, and a red-pen pop quiz graded with a rotated score stamp. Buttons are 10px paper rectangles with a 2px ink border; red and blue variants fill with red pen and ballpoint.

### Named Rules
**The Typed Recall Rule.** Every term the student is asked to recall is produced by typing: grid letters, fill-in gaps, quick clues and board gaps. The interface never offers the term as a choice to tap. The Chalkboard's Practice board and the desk's pop quiz are the only multiple-choice surfaces, and they grade the document's own questions, not term recall.

**The Stamp Stays Rule.** Progress is never silently undone. Solved crossword words lock and cannot be overtyped; chalked-in words stay yellow and stamped DONE across sessions. Only an explicit, labelled reset (Clear this puzzle, Clear, Wipe and redo this board) removes them.

**The Unnamed Answer Rule.** A term that is still hidden is never printed anywhere on screen: not in the side panel (it reads "Hidden word, N letters"), not in the Explain this term note (the term is masked as ___ in the line it shows), and not in the Quick clues definition. The answer appears only after it is solved, revealed or shown on request.

## Do's and Don'ts

### Do:
- **Do** scope every world token under its theme class (`.t-cross`, `.t-desk`, `.t-chalk`) and read it through the shared slots (`--tb`, `--ti`, `--tbar`, `--tf`).
- **Do** keep exactly one yellow (#ffd60a) cell in the crossword grid, with the active word in sky (#8ec5ff).
- **Do** keep crossword cells white (#ffffff) with black (#000000) blocks in dark mode as well.
- **Do** write only board content in Schoolbell and every control in Atkinson Hyperlegible.
- **Do** fade inactive board lines to chalk at .64 alpha and keep the active line at full #f4f1e8.
- **Do** stamp completed board lines DONE in yellow chalk (#ffd84d) and keep them through reloads.
- **Do** give every interactive control at least a 44px target (42px for tabs, 50px on the chalk ledge).
- **Do** let Tab and Escape leave the crossword grid; the grid captures letters, arrows, Space, Enter and Backspace only.
- **Do** turn off every animation and the confetti under `prefers-reduced-motion`.

### Don't:
- **Don't** offer a term as a tappable choice where the task is recalling that term; recall is typed.
- **Don't** print a hidden term anywhere before it is solved, including hints, side panels and Explain this term.
- **Don't** wipe a solved word or a DONE stamp as a side effect; only Clear this puzzle, Clear or Wipe and redo this board may.
- **Don't** reintroduce Reveal word in the crossword; the stuck path is Reveal a letter and Explain this term.
- **Don't** carry an accent between worlds (no highlighter yellow on the board, no chalk yellow in the grid, no action blue inside a world).
- **Don't** add shadows to the Crossword; it is a printed page.
- **Don't** put a small label above a heading in any world; titles stand alone.
- **Don't** set Chalkboard UI text, inputs or tags in Schoolbell.
- **Don't** change the Study desk; it is kept as built by the user's decision.
