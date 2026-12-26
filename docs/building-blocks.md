# Building blocks

A guide to building blocks through the case they exist for: a machine with parts, where
each part is worth understanding on its own. The example is a CPU, built as one Turing
machine.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/cpu-focus-dark.webp">
  <img src="media/cpu-focus-light.webp" alt="The CPU as thirteen connected blocks, each with its states drawn small inside it">
</picture>

<sup>The CPU: 15 tapes, 179 states and 2,044 moves in thirteen blocks, part-way through a
program. The blocks the run has been in are lit. **Focus** hides everything but the
canvas.</sup>

- [The idea in one paragraph](#the-idea-in-one-paragraph)
- [The three things to know before you start](#the-three-things-to-know-before-you-start)
- [Building a machine from parts](#building-a-machine-from-parts)
- [Getting around](#getting-around)
- [Blocks as text](#blocks-as-text)
- [Running it](#running-it)
- [Things that will bite you](#things-that-will-bite-you)
- [Suggested first project](#suggested-first-project)

---

## The idea in one paragraph

A block is a **subroutine drawn as one node**. Instead of one enormous Turing
machine that copies a string, moves the head, compares two words and then
decides, you build four machines and wire them together. A block adds no
computational power — placing one *inlines* its states into the machine, and the
proof that blocks change nothing is that expansion. What they buy is legibility
and reuse.

Blocks are a feature of the **Turing machines** — `TM`, `NDTM`, `MTM`, `LBA`, `ITM` —
and of the **Minsky register machine**. Control leaves a block along an edge that
consumes nothing: on a Turing machine one that reads anything, puts it back and does
not move (`Σ / Σ, S`), and on a register machine a plain jump (`ε`). Only a machine
with such a move can leave a block without eating a symbol. On a DFA the exit edge
would change the language, so the option is not offered.

Register machines are programmed this way in textbooks: clear a register, copy one,
add one to another, each a subroutine. The bundled *Multiply x · y* example is built
from one such block.

## The three things to know before you start

**One entry, several named exits.** A block's entry is its start state. Its exits
are the states control leaves from, and their names are what you wire onward —
so `compare` can leave one way when the words match and another when they do
not. This is the thing that makes blocks compose at all.

**A block's accepting states become its exits, and stop being accepting.** A
block finishing is not the machine accepting. Keep the real accept states
outside, at the top level.

**Two placements of one block are two copies.** Four ALUs are four independent
copies of the ALU's states — as in hardware. Fixing the library's multiplier does
not reach into the four already on the canvas; that is a separate, deliberate
action.

---

## Building a machine from parts

### 1. Pick the machine and its alphabet first

Model picker → **TM (DTM)**, or **MTM** if you want separate tapes for the registers, the
program and scratch space. A multi-tape machine is much less painful for a CPU: the
alternative is one tape with delimiters and a lot of head travel. The CPU here keeps its
program on tape 1, its accumulator on tape 2, its memory on tape 5 and its output on
tape 10. **Parameters**, in the Machine tab, sets how many tapes there are.

Add every symbol you will need to **Σ** and **Γ** now. A block placed later brings its own
alphabet with it, but starting from the right one saves rework.

### 2. Build the smallest part first, on its own

Draw the adder, and only the adder, on an empty canvas. Give it one clear start state, and
one or more accepting states, one for each outcome you want to tell apart (`done`,
`overflow`). Add tests for it. Get it right *before* it becomes a block: debugging is far
easier when you already know the thing inside works.

### 3. Turn it into a block

Select its states (drag a box around them, or shift-click), right-click, choose **Group into
Block** and name it `Adder`. The box has a title strip and, under it, a small live drawing of
what is inside.

### 4. Save it to your blocks

Right-click the box → **Save to Library…**. The definition is kept in the browser, separate
from this workspace, so you can place it in any machine. (This is your own store of blocks,
not the public [machine library](library.md).)

### 5. Nest

Do the same for the logic, the comparator and the shifter. Place them on one canvas, draw the
states that choose between them, select the boxes *and* those states, and group the lot as
`ALU`. A selected block becomes a child of the new one, so the ALU now contains the four.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/cpu-alu-dark.webp">
  <img src="media/cpu-alu-light.webp" alt="Inside the ALU: an adder, logic, a comparator, flags and a shifter">
</picture>

<sup>Inside the ALU, two levels down: *Machine / Execution Unit / ALU*. This is the same CPU
with its blocks grouped into bigger units, 37 blocks in all, and it still passes all 49 of
its tests: grouping changes the drawing, never the machine.</sup>

Group needs at least one state of its own in the selection, not only boxes. There is **no
limit on how deep** blocks nest.

---

## Getting around

| | |
|---|---|
| **Double-click a box** | go inside it |
| **The path** at the top of the canvas | press any level to go back to it |
| **↑** beside it, or **Escape** | out one level |
| **Blocks**, in the Machine tab | every block at every depth, with its path. Press one to open it, however deep it is |
| **Ctrl+K** | find a state by its name |

Inside a block, dashed tabs at the edges say where control comes from and where it goes:
**FROM** and the entry, **TO** and each exit. They are not part of the machine. They are its
boundary, drawn so that a part does not look disconnected. Press one to follow it.

A state is drawn by its own name inside its block. Point at it for the whole path. The canvas
remembers where you were on each level.

## Blocks as text

In **Source**, a block is a section with its states one step in, and a block inside it a step
further. Each folds to a line that says how much it holds.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/cpu-source-dark.webp">
  <img src="media/cpu-source-light.webp" alt="The CPU as text, with most blocks folded and one open">
</picture>

The buttons above collapse everything or show the text down to a level, the names of the
blocks you are in stay at the top as you scroll, and <kbd>F2</kbd> renames a block everywhere
it is meant. The language is described in [AutomASM](automasm.md#blocks).

---

## Running it

The machine underneath is flat, so everything runs as it does on any other: the simulator, the
tests, export and generated code. Blocks add knowing *where* you are.

- **A run lights the block it is in**, down to the state in its small drawing.
- **One block on its own.** Inside a block, the **Run** menu at the top of the Run tab starts
  there instead of at the machine's start, and says which exit control left by. **Break in**
  runs the whole machine and stops when it reaches the block.
- **Breakpoints** stop where a run enters a state.
- **Where the steps go** says which blocks took the time. In a maze program on this CPU, the
  jump unit takes 63% of the steps, because a jump walks the program tape.

**Make the tapes readable.** A **lens** says what a tape means, so the Run panel shows an
accumulator, a program with its current line and a grid of memory instead of cells. Press `…`
beside a tape, or write it in Source. A state can also have a button of its own, like *Next
instruction*, that runs to the next time the machine is there. Both are in
[What a tape means](automasm.md#what-a-tape-means).

**Long runs.** Stepping stops at a limit, 10,000 steps for a Turing machine unless you change
it in Settings → Simulation → Step Limits. **Just run** goes past it at millions of steps a
second, with the registers and the output live. It keeps no steps, so you cannot go back
through that run.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/maze-dark.webp">
  <img src="media/maze-light.webp" alt="The CPU after 8.6 million steps, its output a corridor drawn in characters">
</picture>

<sup>A ray caster, written for this CPU, after 8,586,433 steps. The corridor is what is on the
output tape, read as text.</sup>

If a machine stops doing what it did, the cause is almost always the wiring at a boundary: check
that the edge out of an exit is `Σ / Σ, S`, and that it leaves from the exit and not from a
state in the middle of the block.

---

## Things that will bite you

**A block that already branches.** If the machine you grouped had two rules for
the same read, it still does. Placing it says so at the bottom of the screen —
read that message; it is your machine telling you it is nondeterministic.

**Editing one instance.** Four ALUs are four copies. Change the multiplier inside
`ALU 2` and `ALU 1` is untouched. That is correct macro semantics, and usually
what you want in hardware — but it does mean the library is the place to fix a
bug once.

**Names get long.** Interior states are prefixed with the block's name, so
`ALU 2/mul/scan`. Inside a block the diagram and the panel show the short name; the long one is
the path and is what keeps two `scan` states in different ALUs from being one
state to the app.

**Ungroup is not delete.** *Ungroup Block* puts the states back on the current
level and drops the box — the machine is unchanged. *Delete Block and Contents*
removes everything inside it. Both are one Ctrl+Z.

**A block cannot contain itself.** Saving a definition that transitively contains
the block you are saving over is refused — the expansion would not terminate.

---

## Suggested first project

Rather than a CPU, build this — it is the same shape and takes an afternoon:

1. `copy` — copy the word after `#` to the end of the tape (exit: `done`)
2. `rewind` — walk the head left to the first blank (exit: `at-start`)
3. `compare` — compare two `#`-separated words (exits: `equal`, `differ`)
4. Top level: `copy` → `rewind` → `compare` → accept / reject

You will have used every part of the feature: grouping, exits that mean
different things, the library, and drilling in to fix the one that is wrong.
