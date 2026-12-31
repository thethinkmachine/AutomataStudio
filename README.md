<div align="center">

# AutomataStudio

**An IDE for designing, simulating and analysing automata and formal languages.**

Build a machine as a drawing, a table or text. Run it a step at a time or millions of
steps a second, test it, derive its language, put it through the textbook constructions,
and take it out as a diagram, LaTeX or working code. It covers 31
machine types, from DFAs to multi-tape Turing machines, Minsky register machines and
ω-automata.

[![Version](https://img.shields.io/github/v/release/thethinkmachine/AutomataStudio?label=version)](https://github.com/thethinkmachine/AutomataStudio/releases)
[![License: PolyForm Noncommercial](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)](LICENSE)

[**Open in the browser**](https://automatastudio.pages.dev/) ·
[Download the desktop app](https://github.com/thethinkmachine/AutomataStudio/releases/latest) ·
[Machine library](https://thethinkmachine.github.io/automata-library/) ·
[Guides](#guides) ·
[Cite](#citation)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/strand-os-dark.webp">
  <img src="docs/media/strand-os-light.webp" alt="An operating system running on a Turing machine in AutomataStudio, beside its source and its diagram: a state machine is drawn in its paint program, a C program is compiled and run, a small neural network learns XOR, a chess game is opened and the Mandelbrot set is drawn">
</picture>

<sup>An operating system on one Turing machine: 15 tapes, 179 states and 2,044 moves. It paints,
compiles C, trains a small neural network, has a chess board and draws the Mandelbrot set, here
in thirteen billion steps with the waits cut out. The machine is
[STRAND-15](https://github.com/thethinkmachine/strand-15); its source, its diagram and its
screen are side by side.</sup>

</div>

---

## Contents

- [Getting started](#getting-started)
- [Guides](#guides)
- [Features](#features)
- [Algorithms and theory](#algorithms-and-theory)
- [Command line](#command-line)
- [Development](#development)
- [Known issues](#known-issues)
- [Contributing](#contributing)
- [Citation](#citation)
- [License](#license)

## Getting started

You can use AutomataStudio in three ways.

| | How | Notes |
| --- | --- | --- |
| **Web** | [automatastudio.pages.dev](https://automatastudio.pages.dev/) | Nothing to install, and your machines stay in your browser. |
| **Desktop** | [Latest release](https://github.com/thethinkmachine/AutomataStudio/releases/latest) for Windows, macOS and Linux | Windows and Linux AppImage builds update themselves. The `automata` CLI ships inside. |
| **From source** | Not available | The source code is not public. |

### Your first machine

1. Choose a model from the picker, for example **DFA**.
2. Use the **State** tool to place states and the **Transition** tool to connect
   them. What you select is edited in the **Selection** tab, where a state is marked as
   the start or accepting.
3. Type a word into the run box and step through it, or add it to **Tests**, along the
   bottom, with the answer you expect. The tests run again after every edit.
4. The **Analyze** tab derives the language for you: a regular expression, the
   formal tuple, and an acceptance fingerprint.

You can also skip drawing. The **Machine Wizard** builds a machine from your answers
to a few questions, **StateMate** builds one from a prompt, and the
[machine library](https://thethinkmachine.github.io/automata-library/) has ready-made
machines to open and remix.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/divisible-by-251-dark.webp">
  <img src="docs/media/divisible-by-251-light.webp" alt="A DFA with 251 states in a circle, its 502 arrows forming a curve, part-way through a word">
</picture>

<sup>A DFA that accepts the binary numbers 251 divides, part-way through a word. It has a
state for each remainder, and the curve is what its 502 arrows make. Because it is a finite
automaton, the status bar says that what the app claims about its language can be
proved.</sup>

## Guides

Each part of the app has a guide of its own in [`docs/`](docs), with pictures:

| Guide | Covers |
| --- | --- |
| [Your first machine](docs/first-machine.md) | drawing, testing and running a DFA from an empty canvas, in eight short steps |
| [Running a machine](docs/running.md) | playing a word, breakpoints, traces and space-time, tests, machines that never halt, comparing two |
| [Setting and solving exercises](docs/exercises.md) | making a task from a machine, how answers are checked, grading a class |
| [Save, share and export](docs/sharing.md) | where work is kept, links, files, pictures, LaTeX and code, opening JFLAP and others |
| [Make it yours](docs/settings.md) | panels, themes, shortcuts, the text editor, notation, moving settings to another computer |
| [The machine library](docs/library.md) | searching and running shared machines, Babel, badges, saving offline, submitting, updates and remixes |
| [Algorithms](docs/algorithms.md) | all 35 constructions, two-machine operations, the lexer generator |
| [The grammar workbench](docs/grammar.md) | writing grammars, the 25 tools, CYK and derivations, conversions to and from the canvas |
| [StateMate](docs/statemate.md) | setting up a provider, the build-and-verify pipeline, write modes, agentic mode, commands, privacy |
| [The reference](docs/reference.md) | the machine pages, decidability and language classes |
| [Building blocks](docs/building-blocks.md) | sub-machines, nesting and reuse, worked through on a CPU |
| [The command line](docs/cli.md) | `automata` by task, with the full [command reference](docs/cli-reference.md) |
| [The file format](docs/file-format.md) | writing a machine by hand, by script or with an AI assistant, for every machine type |
| [Make a machine you can play](docs/play.md) | from an empty page to a small game in five steps, drawn on a tape and played with the arrow keys |
| [AutomASM](docs/automasm.md) | a machine as text, a line per move, for the Source view, Git and the command line |
| [Privacy](docs/privacy.md) | what the website measures, what it never sends, and how to turn it off |

## Features

### Machines

| Group | Machines |
| --- | --- |
| Finite automata | DFA, NFA, ε-NFA, 2DFA, 2NFA, PFA |
| ω-automata | DBA, DcoBA, DPA, DWA, NBA, NcoBA, NPA, NWA |
| Memory automata | DPDA, NPDA, Queue Automaton, Counter Automaton, 2-Stack PDA, Embedded PDA |
| Turing machines | TM, NDTM, Multi-tape TM, LBA, Minsky register machine |
| Transducers | Moore, Mealy, FST, Pushdown Transducer, Two-way Transducer |

The ω-automata are deterministic and nondeterministic variants of four acceptance
conditions (Büchi, co-Büchi, parity and weak), and their input is an ultimately periodic
word `u(v)`. A Turing machine's tape can be infinite to the right or
in both directions, and a multi-tape one can have any number of tapes.

### Building
- **Canvas.** Draw states and transitions, bend edges, and arrange the diagram
  automatically. Notes, regions and separators are part of the saved document. What is
  selected is edited in the panel beside it.
- **Diagram, table or source.** The same machine as a drawing, as a transition table, or
  as text in [AutomASM](docs/automasm.md), one at a time or side by side. An edit in one
  is an edit in all three. The text editor renames, formats, folds blocks and has a minimap,
  snippets, Vim keys if you want them, and a font and colours of its own.
- **Problems.** What is wrong with the machine is listed as you build it, with the fix
  where there is only one.
- **Search.** <kbd>Ctrl</kbd>+<kbd>K</kbd> finds any command, state, workspace, library
  machine, algorithm or reference page by name.
- **Building blocks.** A block is a sub-machine shown as one node, with one entry and
  named exits. Blocks nest and can be reused, and they are inlined when placed, so
  every simulator and exporter sees an ordinary machine.
  See [docs/building-blocks.md](docs/building-blocks.md).
- **Machine Wizard.** Builds or edits any machine type from a series of questions.
- **Panels.** Drag any tab to the left, right or bottom panel, split a panel in two, or
  press **Focus** to hide everything but the canvas.
- **Workspaces and themes.** Edit in multiple tabs, choose from 35 light and dark themes, and use the
  mobile layout on small screens.
- **Your own keys.** Any shortcut can be changed, starting from the app's keys or from those of
  VS Code or Notepad++.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/cpu-dark.webp">
  <img src="docs/media/cpu-light.webp" alt="A 15-tape Turing machine that is a CPU, running a program: its blocks on the left, its source in the middle, and its registers, program and memory on the right">
</picture>

<sup>**A CPU at work.** The machine from the top of this page, in building blocks, running a program
that prints prime numbers. The diagram, the source and the registers are the same machine at
the same step.</sup>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/cpu-source-dark.webp">
  <img src="docs/media/cpu-source-light.webp" alt="The CPU as text: blocks inside blocks, some folded, one open, with a minimap of the whole file">
</picture>

<sup>**Source.** The same CPU as text, 2,336 lines of it. Blocks fold to one line each, the
block the run is in is marked, and the minimap shows the whole file.</sup>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/editor-settings-dark.webp">
  <img src="docs/media/editor-settings-light.webp" alt="The Editor settings: font, spacing and colours, with a sample beside them">
</picture>

<sup>**Your own editor.** The Source view in the font and colours you like. The sample shows each
change before you apply it.</sup>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/cpu-alu-dark.webp">
  <img src="docs/media/cpu-alu-light.webp" alt="Inside the ALU: an adder, logic, a comparator, flags and a shifter, each a block with its states drawn small">
</picture>

<sup>**Building blocks.** Two levels into the CPU, inside its ALU. Each box is a block with
what it holds drawn in it, lit where the run has been. The dashed tabs say where control
comes from and goes to, and the path at the top leads back out.</sup>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/wizard-dark.webp">
  <img src="docs/media/wizard-light.webp" alt="The Machine Wizard at the transitions step, a row for each move">
</picture>

<sup>**Machine Wizard.** Pick a model, name the alphabet, list the states and fill in the
moves. The machine is drawn in one step, which one Ctrl+Z undoes.</sup>

### Running
- **Step-by-step simulation** with a scrubber, a trace log in plain sentences, and a
  tape view that shows each model's tape boundaries.
- **Tests** are saved with the machine and run again after every edit, across every
  CPU core when the list is long.
- **Breakpoints** stop a run where it enters a state.
- **Your own step.** Any state can have a button that runs to the next time the machine is
  there, such as *Next instruction*, and one that goes back.
- **Where the steps go** shows which blocks and states a run spent its time in.
- **Tape lenses** say what a tape means, as a number, words, a list or text, so a machine
  with a computer built on it shows its registers, memory and output instead of cells.
  See [What a tape means](docs/automasm.md#what-a-tape-means).
- **Pictures, keys and the mouse.** A tape can be a picture, a drawing or a page of text, and
  a machine can read keys and the mouse as it runs, so a Turing machine can be a program you
  use or a game you play. The picture can float in a window of its own.
  [Make a machine you can play](docs/play.md) builds one from an empty page.
- **Just run** goes at millions of steps a second and past the step limit, for runs too
  long to step through. A long input can be opened from a `.word` file.
- **Compare** puts two workspaces side by side. For finite automata it finds the shortest
  word they disagree on, or proves that there is none; for other machines it checks short
  words.
- **Nondeterminism** is shown as a computation tree. Turing machines can be proved to
  halt, or proved never to halt, beyond what a step budget can tell you.
- **Language panel** shows the derived regular expression, the language class and an
  acceptance fingerprint.
- **Space-time diagrams** draw a whole tape run, one row per step, with an overview of
  the run beside them. Runs of millions of steps stay responsive.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/dragon-curve-dark.webp">
  <img src="docs/media/dragon-curve-light.webp" alt="A dragon curve in a window over the machine that drew it">
</picture>

<sup>**A drawing on a tape.** A machine of 29 states writes the moves of a pen, and the app draws
them: a dragon curve of 2,048 lines, in a window over the diagram.</sup>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/falling-dot-dark.webp">
  <img src="docs/media/falling-dot-light.webp" alt="A small game: a dot has landed on a green pad, beside the machine as a diagram and as text">
</picture>

<sup>**A game on a tape.** Steer the falling dot onto the pad. Landing is accepting, so the words
this machine accepts are the ways to win. [The guide](docs/play.md) builds it in five steps.</sup>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/maze-dark.webp">
  <img src="docs/media/maze-light.webp" alt="The CPU after 8.6 million steps, its output a corridor drawn in characters, with its memory above and where the steps went below">
</picture>

<sup>**A 3D maze on a Turing machine.** The CPU above has run a ray caster for 8,586,433
steps with **Just run**. Lenses show its memory and, as text, the corridor it drew.</sup>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/busy-beaver-dark.webp">
  <img src="docs/media/busy-beaver-light.webp" alt="The space-time diagram of the BB(5) champion, all 47,176,870 steps, beside its five states">
</picture>

<sup>**Space-time diagram** of the BB(5) busy beaver champion, the five-state machine that
runs longest before it halts. The overview on the right is the whole run, all 47,176,870
steps; the left is a few hundred of them, cell by cell.</sup>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/compare-dark.webp">
  <img src="docs/media/compare-light.webp" alt="Two 251-state machines side by side, with the shortest word they disagree on">
</picture>

<sup>**Compare.** Two machines with 251 states and one arrow between them that differs. The
shortest word they disagree on is `1010110110001011`, and the table shows
where the two paths part.</sup>

### Grammars
The grammar workbench has 25 tools for inspecting, normalising, parsing, deciding and
converting grammars. They include FIRST/FOLLOW, Chomsky classification, CNF and GNF,
removal of ε, unit, useless and left-recursive rules, left factoring, CYK, parse trees,
derivations, ambiguity witnesses, LL(1) tables, and conversion to and from the canvas.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/grammar-ambiguity-dark.webp">
  <img src="docs/media/grammar-ambiguity-light.webp" alt="An expression grammar and two different parse trees for id+id*id">
</picture>

<sup>The grammar is checked as you type it, with its tests under the rules. *Look for
ambiguity* has found two different parse trees for `id+id*id`, which proves the grammar is
ambiguous.</sup>

More in [the grammar workbench guide](docs/grammar.md).

### Import, export and sharing
- **Import:** JFLAP `.jff` (including 6.1 blocks), XState, SCXML, and machine codes.
- **Share** has all the ways out: copy a link, or download the machine, a picture, or code
  and other formats.
- **Diagrams:** PNG and SVG, with text converted to outlines. Either can embed the
  workspace, so dropping it back on the canvas resumes editing.
- **Interchange:** Graphviz DOT, TikZ/LaTeX, CSV and Markdown transition tables, and
  workspace JSON.
- **Code generation:** JavaScript, Python, Java, C, XState and SCXML, with Jest and
  pytest suites. A Minsky machine becomes a `run()` that returns its verdict and output
  registers.
- **Share links:** the whole workspace is compressed into a URL and never sent to a
  server.
- **Exercises:** sealed reference solutions with exact or bounded grading, for teaching.
  A Minsky machine is graded on its inputs: the same verdict, and the same outputs.

### StateMate (optional AI assistant)
StateMate builds and edits machines from a prompt and answers questions about the one
on screen. It works with Anthropic, OpenAI, Mistral AI, Google AI Studio, Cohere,
OpenRouter, or any OpenAI-compatible local server. You supply your own key, and it is
never written to a saved file. Every candidate machine is run on the real simulator
before you see it, and you choose whether StateMate asks, proposes or applies changes
automatically.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/statemate-dark.webp">
  <img src="docs/media/statemate-light.webp" alt="StateMate proposing a change to a DFA, drawn dashed over the diagram, with the list of what changes">
</picture>

<sup>Asked to *make it reject the empty word*, StateMate proposes a new start state, drawn
dashed until you apply it, and says that all five of the machine's own tests still pass.
The model's answer in this picture was supplied by hand; everything after it is the app.</sup>

More in [the StateMate guide](docs/statemate.md).

### The machine library
A public catalogue of machines you can search (by name, type, size, or by a word they
accept), run in place, open on your canvas, save for offline use, remix, and add to.
Every badge on a listing (tests pass, deterministic, minimal, halts, never halts) comes
from the library's CI running the machine, not from its author.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/library-dark.webp">
  <img src="docs/media/library-light.webp" alt="The Library, with a sliding puzzle picked and described beside the list">
</picture>

**Babel**, beside it, numbers every machine of nine kinds, so any machine has an address
and any list of words has a smallest DFA you can open.

More in [the library guide](docs/library.md).

## Algorithms and theory

The app has 35 interactive constructions from the standard textbooks (Hopcroft &
Ullman, Sipser). Each one shows its working beside your machine, and opens
its result in a new tab or on the canvas:

- **Conversions:** subset construction, ε-NFA → NFA, regex ↔ NFA, DFA ↔ regular
  grammar, TM → grammar, Moore ↔ Mealy
- **Analysis:** minimisation (table-filling and visual), equivalence with a
  distinguishing word, ε-closure, dead states, computation trees
- **Closure:** union, intersection, concatenation, star, complement, reversal, product
- **Decision procedures:** emptiness, finiteness, universality
- **A universal Turing machine** visualiser, and a **lexer generator** that compiles
  token rules into one minimal DFA and emits it as JavaScript, Python or C

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/algorithms-dark.webp">
  <img src="docs/media/algorithms-light.webp" alt="The subset construction part-way through: an NFA with five states on the left, the DFA being built on the right">
</picture>

<sup>The subset construction on *1 in the fourth place from the end*, at step 19 of 34. The
move it reads is lit on the left and what it makes on the right. The NFA has 5 states and
the DFA will have 16. More in [the Algorithms guide](docs/algorithms.md).</sup>

A built-in **reference** has a page for every machine type, covering its formal
definition and what it can and cannot recognise. It also has sections on decidability
(Rice's theorem, reductions, diagonalisation) and on language classes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/reference-dark.webp">
  <img src="docs/media/reference-light.webp" alt="The reference page for an NPDA, with the parts of the open machine beside it">
</picture>

More in [the reference guide](docs/reference.md).

## Command line

`automata` runs the same engine from a terminal. You can use it to run, test, trace and
animate machines, compare and convert them, grade a class, learn a DFA from examples,
serve machines over MCP, and prove whether Turing machines halt.

```sh
automata run machine.automaton 0110 101          # ✔ accept / ✘ reject / ? unknown
automata play machine.automaton 0110 --history   # animated run in the terminal
automata from-regex "(a|b)*abb" | automata minimize - | automata codegen - --lang py
automata grade exercise.automaton submissions/ --csv grades.csv
automata halts machines.txt --proof proofs/      # halting proofs, checkable with check-proof
```

![automata halts classifying nine Turing machines, one per proof method, then check-proof verifying the proofs](docs/media/cli-halts.webp)

<sup>`automata halts` on nine machines: the BB(2), BB(2,4) and BB(5) champions halt
(BB(5) after 47,176,870 steps), five machines are proved never to halt by five different
methods, and the last, Antihydra, is reported as unknown: whether it halts is an open
problem. `check-proof` then
re-checks every proof file with code that shares nothing with the provers.</sup>

It also reads and writes HOA, BA and JFLAP. To install it, install the
desktop app, which carries it, and add the app's `resources/cli` directory to your `PATH`
if the installer has not. Read the [CLI guide](docs/cli.md) for task-by-task instructions, or the
[command reference](docs/cli-reference.md) for every option.

## Development

```bash
npm run dev               # Vite dev server
npm test                  # node:test suite (tests/*.test.js)
npm run build             # production web build -> dist/
npm run electron:dev      # the desktop shell against the dev server
npm run electron:build    # installers -> release/
npm run cli -- --help     # the CLI, from source
npm run bench             # engine and renderer timings vs. bench/baseline.json
```

The code is organised as follows:

```
js/              the app: plain ES modules, SVG rendering, Solid signals for derived panels
  main.js        the entry point index.html loads
  core/          state, the change store, undo, actions, boot
  canvas/        the diagram: rendering, geometry, camera, notes
  editor/        editing a machine: states, transitions, alphabets, blocks
  simulation/    the player, tapes, space-time diagrams, complexity, behaviour
  algorithms/    the Algorithms view's constructions and the Language panel
  statemate/     the AI assist
  io/            saving, loading, export, import, code generation
  ui/            application chrome: tabs, views, dialogs, panels, themes
  reference/     the in-app guide
  text/          escaped markup, Markdown, math
  machines/      one module per machine family, behind a registry (DOM-free)
  grammar/       the grammar workbench
  library/ exercise/ lexer/ interop/ parallel/   their features, UI included
cli/             the `automata` command line
electron/      the desktop shell
wasm/          the label-placement kernel (AssemblyScript)
tests/         node:test, with a DOM stub
docs/          user documentation and media
```

CLAUDE.md holds the architecture notes: the module layout, the change
notification store, the renderer, and how to add a machine type (one row in
`MachineTypes` and one `defineMachine` call).

## Known issues

- Regular-expression derivation stops at 120 states, or at an expression of 200,000
  characters. Past either, the machine's language class is shown instead.
- An exported SVG inlines the whole application stylesheet, which makes the file larger
  than it needs to be.
- Pushdown automata accept by final state, or by empty stack if Settings says so. A
  JFLAP file that accepts by empty stack is imported as final-state acceptance and
  flagged.

Bug reports and feature requests go to the
[issue tracker](https://github.com/thethinkmachine/AutomataStudio/issues). If the
desktop updater reports an error, the code is explained in
[docs/update-error-codes.md](docs/update-error-codes.md).

## Contributing

The source code is private, so code contributions are by arrangement: open an issue
first. Anyone can report bugs and request features on the
[issue tracker](https://github.com/thethinkmachine/AutomataStudio/issues), and
contribute machines to the
[machine library](https://github.com/thethinkmachine/automata-library), either from
the app's Library view or through the library's issue form.

Code contributions must be signed off (`git commit -s`).
[CONTRIBUTING.md](CONTRIBUTING.md) explains why the licence requires it.

## Citation

If you use AutomataStudio in your research, teaching materials or a publication,
please cite it. GitHub's **"Cite this repository"** button (from
[CITATION.cff](CITATION.cff)) produces APA and BibTeX, or you can copy these:

```bibtex
@software{chaubey_automatastudio_2026,
  author  = {Chaubey, Shreyan},
  title   = {{AutomataStudio}: An {IDE} for Designing, Simulating and Analysing Automata},
  year    = {2026},
  version = {4.2.0},
  url     = {https://github.com/thethinkmachine/AutomataStudio},
  note    = {Software}
}
```

> Chaubey, S. (2026). *AutomataStudio: An IDE for designing, simulating and analysing
> automata* (Version 4.2.0) [Computer software].
> https://github.com/thethinkmachine/AutomataStudio

Cite the version you actually used, so that others can reproduce your results. If you
have a paper, course or project that uses AutomataStudio, please open an issue to let
me know.

## License

AutomataStudio is released under the
**[PolyForm Noncommercial License 1.0.0](LICENSE)**. Under a supplemental grant, each
release converts to **AGPL-3.0-or-later** four years after it is published. Academic
research, teaching and personal use are noncommercial uses under the licence. See
[NOTICE](NOTICE) for the required notice.

Releases published before the licence change remain available under CC BY-NC-SA 4.0
([LICENSE-PRIOR-VERSIONS.txt](LICENSE-PRIOR-VERSIONS.txt)). That grant is irrevocable.

© 2026 Shreyan Chaubey
