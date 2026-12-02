# Low Level Design — working rules

This folder is the notes vault for the **Coder Army LLD course**, and its own git repo (`Dummy-Bug/Low-Level-Design`, personal account). It is an Obsidian vault; `.obsidian/` is gitignored.

> [!important] **This is not the interview-prep LLD vault.**
> `~/Desktop/wiki/Low Level Design/` is a separate, older vault built around the AlgoMaster course and machine-coding interview rounds, with its own rules file, pattern priority lists and case studies. **This folder follows the Coder Army course and nothing else.** Do not read from it, write into it, or cross-reference it inside a note.

## The course

| | |
|---|---|
| **Source** | **Coder Army, the paid course**, recorded with OBS. Not the free LLD playlist on YouTube — that one was taught in C++ and is a different course. Stated by the user, 2026-11-18. |
| **Programme** | The same paid programme as the DevOps course in `~/Desktop/Devops/`. DevOps class recordings announce LLD as the course after DevOps. **Inferred from those transcripts, unconfirmed.** |
| **Language** | **Hindi, with English mixed in at times.** Stated by the user, 2026-11-18. |
| **Playback** | **1.5× by default**, unless the user names another speed for a recording. |
| **Instructor** | **Deliberately not named in this file** (user's instruction, 2026-11-18, matching the DevOps vault): personal details that are never written down have nowhere to leak from. The whiteboards use his own first name in examples, as the person who lives in a house or the student who enrols; **replace it with a neutral name in any note.** |
| **Lecture count** | **Unknown.** The repo held Lectures 01–06 on 2026-11-18 and Lectures 01–10 on 2026-11-25; it grows as the course goes. |
| **Course repo** | **`https://github.com/adityatandon15/LLD-Strike-Batch`** (given by the user, 2026-11-18). One `Lecture NN/` folder per lecture, each with `Notes.pdf` and `Excalidraw-Notes.svg`; some also have a `code/` folder. |
| **Starting point** | **Lecture 03, UML class diagrams.** Lectures 01 (phases of building an application) and 02 (OOP pillars) were skipped on purpose as too basic. They are not missing. No note in this folder covers OOP, so define OOP terms in one line where they first appear. |

### The two kinds of course material

- **`Excalidraw-Notes.svg` is the whiteboard as drawn in class.** Same examples as the recording. Its code is hand-typed and does not compile (`Stirng`, `implents`, `Class` with a capital C), so never copy it — rewrite, compile and run.
- **`Notes.pdf` is a polished write-up**, often with different examples (a library system) and topics the class never reached. When it and the lecture disagree, check the primary source and write the correct version. Mark anything taken from the PDF that the lecture did not teach.
- **Reading the PDF:** poppler is not installed. Render pages with macOS PDFKit through a short `swift` script. The PDF's text layer splits words at ligatures, so read the rendered pages, not the extracted text.

## Transcripts

Lectures reach this vault through the transcription rig at `~/Desktop/Transcribe/`. At the start of a session, read `~/Desktop/Transcribe/PROMPT-FOR-CLAUDE.md` (how the rig works) and `~/Desktop/Transcribe/tracks/lld.md` (this course's profile, run command and lecture log). That status file is where per-lecture transcription detail is recorded — not here.

- **Track:** `--track lld`, which sets `-l hi` and no prompt. Pass `--speed 1.5` unless the user names another speed, and always name the file, never a bare sweep.
- **Transcribe only when asked, and always as a background job** — standing consent from the user, 2026-11-18, so no need to ask first. Only once OBS has stopped writing the file. A 29-minute part at 1.5× takes about 10 minutes, which is past the foreground limit.
- **Live-class rule:** if student questions appear in a recording, keep the questions and answers and strip every name.

## Who the notes are for

**A stranger who never saw the video and never will.** They cannot rewind, cannot ask anybody what was meant, and have no transcript to check against. The note is their only source of truth, so every term is defined where it first appears and every example is set up before it is used.

**The unit of self-containment is the folder, not the file.** A note may build on earlier notes in this folder — that is what reading order is for. When it leans on a fact an earlier note established, it restates that fact in one line rather than assuming perfect recall, and rather than teaching it a second time. It may never lean on the video, on another vault, or on anything the reader is assumed to already know.

## Never compress

**A miss is a miss.** He does not rewatch, so anything left out is lost invisibly — he will never know it existed. Never replace a concrete example with a category: write the general statement and the named example, in that order. Never drop a passage because it did not fit the plan — that means the structure is missing a section, not that the passage was filler.

## Folder layout

Carried over from `~/Desktop/Devops/CLAUDE.md` on 2026-11-18, at the user's instruction.

- **One folder per subject, not per lecture.** Several lectures on one subject share a folder.
- **Folders are numbered in reading order; notes inside a folder are numbered in class order** until the user says otherwise. Reordering for pedagogy is a separate, later decision, and it is his to make.
- **Merge rather than split.** A 500–700 line note is fine; a 60-line one is not. When merging, remove duplication only. Never compress an explanation to save space.
- **No syllabus or index files, and no source footer.** Which lecture fed which note is recorded in `~/Desktop/Transcribe/tracks/lld.md`, never in a note.

## House style

- **No H1 inside a note.** Obsidian shows the filename as the title. `#` is for sections.
- **Never use italics.** Not asterisks, not underscores, and not for emphasis, a product name, a quoted phrase or an aside. Bold when something must stand out, plain text otherwise — in tables, callouts, blockquotes and headings alike.
- **Never hard-wrap a paragraph.** A single newline renders as a line break here, so one paragraph is one source line however long it runs. The same goes for list items, callout lines and blockquote lines. Code fences, tables and mermaid blocks keep their own line structure.
- **No "Next:" trailer lines.** Each note ends on its own content.
- **No quotation marks outside code.** Quoted speech is a bare blockquote; literal strings go in backticks.
- **Problem before solution.** Never open with "the Strategy pattern is…". Open with the code that hurts without it, break it on a harder case, then introduce the pattern as the thing that fixes it.
- **Justify with specifics, not adjectives.** Not "this is hard to extend" — "adding a sixth payment type means editing four separate switch statements".
- **Guarantees / does not guarantee** framing wherever a pattern makes a promise that has an edge to it.
- **One concept per note.** Split when the content justifies it, not before.
- **Never mention the source.** No course, lecture, instructor, video, playlist, class number or homework anywhere in a note. Provenance worth knowing goes in chat.
- **No interview-framing callouts.** No "if asked X, the weak answer is…", no viva angles. Write the concept and stop. This does not apply where the material itself raises an interview question as its subject.
- **Tables are edited with the Advanced Tables community plugin** (`.obsidian/plugins/table-editor-obsidian/`, version 0.23.2, installed by the user 2026-11-19). It acts only in the editor: Tab or Enter inside a table realigns the columns in the source, and reading view is unchanged. A literal pipe inside a table cell is written as `<code>…&#124;…</code>`, never a bare or escaped `|`, so neither Obsidian's table parser nor the plugin's formatter splits the cell there.

### Vary the punctuation

**No single mark does every job.** Carried over from `~/Desktop/Devops/CLAUDE.md` on 2026-11-18; the DevOps rule was set after the em dash was found standing in for every kind of join, about one per hundred words, which reads as monotonous and machine-made. Asides go in commas or parentheses, an explanation or a list goes after a colon, and a second complete thought gets its own sentence. **The em dash stays, for a sharp break or an aside that already contains commas, but a paragraph carries at most one and roughly one join in four is an em dash, not every one.** This counts table cells, callout lines and headings as well as paragraphs. **A definition hung off a word with a comma is only safe when the sentence has no other commas.** After a list, the comma reads as one more list item, so the definition goes in an em dash or parentheses instead. Removing an em dash without replacing it is the other failure: the sentence still needs its join, so pick the mark that fits.

### Callouts are varied rather than uniform

Spread across five or more types in a folder: `[!important]`, `[!info]`, `[!tip]`, `[!note]`, `[!question]`, `[!warning]`, `[!danger]`, `[!bug]`, `[!failure]`. A folder that uses two reads flat. **`[!warning]` and `[!danger]` are reserved for genuine danger or a real trap**, never for ordinary emphasis.

## Visuals

**Every conceptual section gets a diagram** unless the concept is genuinely one sentence long. Mermaid by default — it renders in both themes and stays searchable. Class diagrams and sequence diagrams carry most of the load in this subject.

**No dangling edges.** Never attach a floating annotation node to explain something (`P -.- NOTE["X lives here"]`) — it renders as a separate box and reads as a separate component. Put the fact inside the node it describes, or wrap the relevant nodes in a `subgraph` whose title carries the label. Every edge gets a direction, and a label wherever the relationship is not obvious.

### Colour carries the meaning — an unstyled diagram is a missed one

Declare the palette once per diagram as `classDef` and assign nodes with `class`, never a `style` line per node. **One colour means the same thing in every diagram**, and this palette is shared with `~/Desktop/Devops/` so the two vaults read alike:

```mermaid
classDef mech   fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
classDef step   fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
classDef actor  fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
classDef inert  fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
```

| Class | What it marks |
|---|---|
| `mech` | the mechanism being explained — the thing the diagram is about |
| `good` | the working path, the correct outcome, the refactored design |
| `broken` | the failure, the violation, the design being argued against |
| `step` | an intermediate stage, or a caution |
| `actor` | a neutral participant — a caller, a client, an external system |
| `inert` | present but not participating |

**In a class diagram, put the colour on the class's own declaration line**: `class Order:::mech` or `class Order:::mech {`. A separate `class Order:::mech` line after the class is already declared parses without error and is silently ignored by Mermaid 12.1, so the boxes render uncoloured. Found 2026-11-18 by rendering; parsing alone never caught it, and it had left every class diagram in `01-UML-Class-Diagrams/` uncoloured until fixed. **Render a diagram and look at it before calling it done.**

**If every node in a diagram lands in one class, the colour is saying nothing.** That is a signal the diagram has no argument in it — find the contrast it is meant to show, or leave it unstyled rather than painting it uniformly.

### Sequence diagrams are styled, not left grey

Carried over from `~/Desktop/Devops/CLAUDE.md` on 2026-11-18. Sequence diagrams take no `classDef`, but an unstyled one reads pale next to the coloured class diagrams and flowcharts. (ER diagrams do take `classDef`, with one difference: Mermaid's ER parser rejects the decimal in `stroke-width:1.5px`, so ER diagrams use the same palette with `stroke-width:2px`. Coloured ER diagrams need Mermaid 12.1, which Obsidian's Pele renderer accepts.)

- **Group the participants into `box rgba(...)` bands** in the palette's stroke colours at 0.45 opacity: `rgba(75,85,99,0.45)` for the caller's side, `rgba(47,110,166,0.45)` for the mechanism, `rgba(176,138,46,0.45)` for an intermediate stage.
- **Turn on `autonumber`** when the reader will trace the steps.
- **Stretch a `Note over` across several participants** so it does not collapse into a one-word-wide column, and keep a note inside one band rather than straddling two.
- **Break long participant names with `<br/>`**, and keep every message label to one short line: Pele wraps anything longer between neighbouring participants.
- **Turn off the repeated participant row at the bottom** with a frontmatter `config:` block setting `sequence: mirrorActors: false`.

**Lines, arrows and frames are coloured by a CSS snippet, not by the diagram.** Obsidian's Pele draws lifelines in the theme's border colour (`#3f3f3f` under Obsidianite dark) and messages in its line colour, and no `themeVariables` or other diagram setting reaches them; on a 0.45 band the lifelines vanished. Found 2026-11-19 from a screenshot, and checked in Pele's own source (`lib/pele.min.js` inside the Obsidian asar). The fix is `.obsidian/snippets/sequence-diagrams.css`, scoped to `svg.pele-sequence` only: near-white solid messages, dashed slate lifelines, blue activation bars, amber `alt`/`loop`/`opt` frames, a red destruction X, and a band tint lightened to about 0.2 effective opacity, with a matching light-theme set. So write the diagram source as above and leave colouring the lines to the snippet. `.obsidian/` is gitignored, so the snippet is not in the repo; the same file is kept by hand in the DevOps, AI and wiki vaults, each of whose CLAUDE.md carries this rule. It has to be switched on under Settings → Appearance → CSS snippets. **Without the snippet enabled, the lifelines are close to invisible.**

The reference is the request trace at the end of `~/Desktop/Devops/08-Kubernetes/02-The-Cluster-Architecture.md`:

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    participant You as You<br/>(kubectl)
    box rgba(47,110,166,0.45) Control plane
        participant API as API<br/>server
        participant etcd
    end
    You->>API: want 3 replicas
    API->>etcd: store it
    Note over API,etcd: Stretched across the band it describes.
```

### Images

**Prefer an image where it beats a diagram**, such as a widely reproduced standard illustration, and keep mermaid for anything specific to the folder's own running example. Download locally into `<folder>/Images/`, never hot-link, open and read the file before embedding, and record source, author, licence and any modification in that folder's `Images/CREDITS.md`.

## Code

**Every example is Java.** He knows Java, and a detour into another language is one more thing to decode before the concept lands. **If the course demonstrates in C++ or anything else, translate the example to Java** rather than carrying the original.

**Code blocks carry the file path as a top comment, are line-numbered, and always have a language tag.** The numbers come from the **Codeblock Customizer** community plugin (`.obsidian/plugins/codeblock-customizer/`, version 1.4.7, installed 2026-11-19 at the user's choice), which numbers every code block at render time in reading and editing view. It replaced Code Styler the same day: Code Styler's last release was February 2024 with 122 open issues, while Codeblock Customizer released in April 2026 and is still being worked on. **Never type line numbers into the source**: Obsidian cannot number code lines by itself, and typed numbers break copy and paste. If an Obsidian update breaks the plugin, the numbers disappear and the notes stay correct.

> [!danger] **Never write code, a command or a config key that came out of a transcript.**
> Typed code is silence in the recording, and silence is what makes whisper hallucinate. Anything code-shaped in a transcript is either garbled or invented. Take it from the course repo or the official docs, then compile and run it. If it cannot be recovered from either, say so in the note rather than guessing.

### Show the failure, not just the happy path

Carried over from `~/Desktop/Devops/CLAUDE.md` on 2026-11-18. Where the material shows an error (a compile failure, an exception, a design that breaks), **that is the most valuable content in it**. Keep the exact error text, the diagnosis and the fix, compiled and run like everything else.

## Verify by running it, never from recall

**Any claim about how Java or a library behaves gets compiled and run before it is written down.** Not recalled, not inferred from the name, not taken from a search result, and not copied from the source material. This covers **definitions**, not only code blocks — a definition is a claim about behaviour, and the failure mode is a sentence that reads fluently and is wrong in a way nobody notices until it matters.

**When something genuinely cannot be run**, say so in the note and in chat, and label what is measured against what is reconstructed. Never present an untested claim in the same voice as a tested one.

## How to work here

**Derive before writing.** Never create or edit a file until it is explicitly asked for. Propose the folder name and the note names in chat, wait for approval, then write.

**Read every transcript part in full before proposing anything.** Not skimmed, not sampled. Under-reading has been called out before.

**Socratic by default outside of note-writing.** The user answers first, then gets pushed on the assumption that is actually load-bearing.

**Never run git.** The user owns version control, including read-only commands.

**Never launch a background job without explicit consent.** Tell him the command instead. The one standing exception is transcription — see Transcripts above.

**Correctness checks are one word** — correct or incorrect, with no explanation unless asked.

## Status

**As of 2026-12-01:** five folders.

- `01-UML-Class-Diagrams/`, six notes, from Lecture 03 (UML class diagrams).
- `02-Sequence-Diagrams/`, four notes, from Lecture 04: lifelines and messages, synchronous and asynchronous messages, activation bars with creation and destruction, and the `alt` and `loop` fragments with which diagram to draw when.
- `03-ER-Diagrams/`, four notes, from Lecture 05: objects to tables, junction tables and crow's foot notation, attributes and keys, and cardinality in tables. Every SQL statement was run on MySQL 8.4 in a throwaway Docker container (`mysql:8.4`, database `college_db`).

- `04-SOLID-Principles/`, fourteen notes, from Lectures 06 to 09: why SOLID, coupling and cohesion, the Single Responsibility Principle, the Open-Closed Principle, three on the Liskov Substitution Principle (the principle itself, the four contract rules, and the rectangle, vehicle and bird examples), the Interface Segregation Principle, the Dependency Inversion Principle, and where the principles overlap (each one's intent, ISP versus LSP, DIP versus OCP). Lecture 08 ended the SOLID series; notes 11 to 14, from Lecture 09, refactor one checkout codebase with all five principles (the working checkout and its diagnosis, splitting by responsibility, discount and payment policies with the cash-on-delivery and refund failures, and depending on abstractions). They stay in this folder so they can recall the principle notes. The folder stays flat, one note per file, with no subfolder per principle (the user's choice, 2026-11-19: Obsidian lists subfolders above files, so a subfolder would jump ahead of the reading order).

- `05-Design-Patterns/`, seven notes from Lectures 10 to 12, in one subfolder per pattern (the user's choice, 2026-12-01; every entry in the folder is a subfolder, so nothing loose sorts below them): `01-Strategy/` (what design patterns are and their three families, inheritance breaking on a role-playing game, the Strategy pattern), `02-Factory/` (Simple Factory, Factory Method, Abstract Factory on a cross-platform UI) and `03-Singleton/` (the pattern with eager and lazy initialisation, then thread safety through double-checked locking and `volatile`). The unit of self-containment is `05-Design-Patterns/` as a whole: a Factory note may recall a Strategy note in a line. Like every folder, it restates the SOLID principles and UML terms it uses rather than pointing to `04-SOLID-Principles/`.

The course repo's `code/` folders, where a lecture has one, are compiled and used as the source of truth for that lecture's code.

**Rendering check:** diagrams can be rendered to PNG with headless Chrome and Mermaid 12.1 (a script in the session scratchpad, not kept in the vault). It is close to Obsidian's Pele renderer but not identical, so a final look in Obsidian is still worth doing.
