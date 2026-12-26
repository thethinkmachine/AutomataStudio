# AutomASM: a machine as text

Every machine in AutomataStudio can be read and edited as text, a line per move. In the app it is the **Source** view, beside Diagram and Table. On disk it is an `.automasm` file, which the app opens and the [command line](cli.md) reads and writes, so a machine can live in Git and two versions of it can be compared line by line.

```
dfa "Multiples of 3"
alphabet 0 1

start accept r0
  0 -> r0
  1 -> r1

state r1
  0 -> r2
  1 -> r0

state r2
  0 -> r1
  1 -> r2

test accept 11 110 10101
test reject 10
```

## The rules

- The first line says what kind of machine it is, and its name in quotes if it has one.
- `alphabet` lists the symbols it reads.
- A state opens with `state` and its name, or with `start`, `accept` or both. Its moves are the lines under it.
- A move is what it reads, an arrow, and where it goes: `0 -> r1`. Several symbols share a line with commas between them, `0, 1 -> r1`, and several states with spaces, `0 -> r0 r1`.
- A name or a symbol that is not one plain word goes in quotes: `state "count a"`. So does one that is a word of the language: `start "start"`.
- `#` starts a comment, which is saved with the machine.
- Where states stand is not in the text. On the diagram each keeps its place, and a new one is placed for you.

These symbols are spelled out: `eps` for the empty word ε, `any` for Σ, `blank` for an empty tape cell, `leftend` and `rightend` for the ends of a bounded tape.

## Each kind of machine

| First word | Machine |
| --- | --- |
| `dfa` `nfa` `enfa` `2dfa` `2nfa` `pfa` | finite automata, two-way ones and the probabilistic one |
| `dba` `dcoba` `dpa` `dwa` `nba` `ncoba` `npa` `nwa` | automata on infinite words |
| `pda` `dpda` `npda` `2pda` `queue` `counter` `epda` | automata with a stack, two stacks, a queue, a counter, or a stack of stacks |
| `tm` `ndtm` `mtm` `lba` `itm` `minsky` | Turing machines and the register machine |
| `moore` `mealy` `fst` `pdt` `2dft` | transducers |

What a move does beyond going somewhere is said in words after it, with commas between:

| Machine | A move |
| --- | --- |
| Pushdown, counter | `a, pop A -> q1, push AB` |
| Two stacks | `a, pop A, pop2 B -> q1, push AB, push2 C` |
| Queue | `a, dequeue A -> q1, enqueue B` |
| Embedded pushdown | `a, pop A -> q1, push B, below E\|C, above D` |
| Turing | `0 -> q2, write 1, move right` |
| Two tapes | `0 1 -> q2, write 1 1, move right stay` |
| Two-way | `a -> q1, move left` |
| Mealy, FST | `a -> q1, print 0` |
| Two-way and pushdown transducers | the same, with `print` last |
| Probabilistic | `a -> q1, chance 0.5` |
| Register | `add 1 to x -> q2`, `subtract 1 from x -> q2`, `if x is 0 -> q3`, `eps -> q4` |

What is empty is left out: a move that pops nothing has no `pop`, and one that prints nothing has no `print`. A Turing move with no `write` leaves the cell as it is, and one with no `move` stays.

A Moore state prints, `state q1 prints 0`, and a parity state has a priority, `state q1 priority 2`.

Lines at the top say what else the machine has, when it has it:

| Line | Says |
| --- | --- |
| `stack Z A B`, `queue A B`, `tape 0 1 blank` | the symbols it stores |
| `output 0 1` | the symbols it prints |
| `tapes 3`, `two-way tape` | how many tapes, and that they run on to the left |
| `registers x in, y in, z out, t` | its registers, and which hold the input and the answer |
| `accepts by empty stack` | an empty stack (or queue) accepts, not a state |
| `ends by empty stack` | the same for a pushdown transducer that only prints |
| `accepts above 0.5` | the chance a probabilistic machine needs |
| `accepts by state` | a transducer that also accepts and rejects |
| `bottom $` | the symbol the stack starts with, when it is not Z |

## What a tape means

A machine with a computer built on it has registers, a program and a screen, and its tapes are still rows of 0s and 1s. A `show` line says what one means, and the Run panel draws it that way. It changes nothing about what the machine does or accepts.

```
show tape 1 as "Program", list split by "#", 2 to a row, skip 2, numbers in binary
show tape 1 I as "load", T as "store", A as "add"
show tape 2 as "ACC", number
show tape 5 as "RAM", words split by ",", 8 to a row
show tape 10 as "Output", text, new line "/", numbers end ";"

step to "Fetch and Decode/fetch" as "Next instruction"
```

| It is | Drawn as | It can also say |
| --- | --- | --- |
| `number` | the tape's bits as one number | `low bit first`, `signed` |
| `words split by ","` | a grid of numbers, the changed ones lit | `8 to a row`, `skip 1`, `low bit first`, `signed` |
| `list split by "#"` | one item a row, with the head's row marked | `2 to a row`, `skip 2`, `numbers in binary` |
| `text` | what is written on it | `new line "/"`, `numbers end ";"` (the bits before a `;` are a number) |

- The name is optional: `show tape 2, number`. Blanks and end markers around what is written are left out.
- `show tape 1 I as "load"` is what an item of a list is called, the first in each row when there are several. Write as many on a line, and as many lines, as you like.
- While the machine is in the middle of writing, a tape may say nothing. Its last value stays, faded.
- In the app, the `…` beside a tape sets the same things, and **Meaning | Cells** switches between the two.

`step to` works on any machine. It adds a button to the Run panel that goes on to the next time the machine is in that state, and back to the last. Right-click a state and choose **Make a step button** to add one from the diagram.

## Tests

`test accept` and `test reject` list words, with spaces between them; `eps` is the empty one. A test on its own line can say more:

```
test accept 1011 gives 1110        # what a transducer prints, or a register machine answers
test accept 1011 leaves 1100       # what is on the tape at the end
test accept 1011 as "11 + 1"       # a name for it
test accept 3, 4 gives 12          # a register machine's input
```

`automata test machine.automasm` runs them, what is left on the tape included. `about "…"` holds the machine's description.

## Blocks

A [building block](building-blocks.md) is a section with its states inside it, one step in:

```
start loop
  subtract 1 from x -> "add y to z"
  if x is 0 -> done

block "add y to z"
  start drain
    subtract 1 from y -> copy
    if y is 0 -> back
  …
  exit done -> loop

accept done
```

A move to the block goes to its `start` state. When that state is inside a block within it, and is not where the inner block starts, the first line says so: `block outer starts at inner/begin`. `exit` marks a state the block is left from, and after the arrow is where control goes, outside. An exit can carry another name: `exit yes as "they match" -> next`. Names inside a block are its own, so both this block and the machine can have a `done`; from inside, `/done` is the machine's.

## In the app

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/cpu-source-dark.webp">
  <img src="media/cpu-source-light.webp" alt="A CPU as text: blocks inside blocks, some folded, one open, with a minimap of the whole file">
</picture>

The text and the diagram are one machine. A line that reads is applied as soon as you stop typing, as one undo step. A line that does not is marked with what is wrong and often a fix to press, and the diagram stays as it last read. What the checks find is on the lines too.

The text can stand beside the diagram, on either side of it. A− and A+ over it change its size, and Settings → Editor has the rest: line numbers, wrapping, suggestions, and whether it follows a run.

**The minimap.** When the text is longer than the view, a small picture of all of it stands down the right side, with each block's name on it. Press it to go there, or drag to scroll. Problems, search matches, what is selected and where a run is are marked on it, and the edge shows them for the whole text. Settings → Editor → Minimap shows it always, or never, and the button beside A+ hides and shows it.

**Folding.** The arrow beside a block folds it to one line, which says what is in it; Alt+click takes every block inside it along. The buttons over the text collapse and expand all of them (Ctrl+Alt+[ and ]), and where blocks are inside blocks a menu shows the text down to a chosen level. Opening a block after collapsing all shows the ones inside it still closed. When a block's first line has scrolled away, the path of names around you stays at the top; press one to go to it.

The ⋯ button has the rest: find and replace, go to a line, format, wrapping, line numbers and what is shown on the lines. Each workspace's text keeps its folds and its place while you are in another.

**Names.** F2 on a state, a block or a register renames it everywhere it is meant, in moves, exits and tests, as one undo step. It goes by meaning: a block's own `done` is not the machine's, and a name that would then mean something else is refused. F12, or Ctrl+click (⌘ on a Mac), goes to where a name is made, and from there to each place it is used.

**Typing in several places.** Ctrl+D adds the next word like the one selected and Ctrl+Shift+L every one; Alt+click adds a caret, and Shift+Alt+drag selects a column. Ctrl+/ comments lines out and back in.

**Format.** Shift+Alt+F sets the indents, the spaces and the blank lines the way the app writes them. It changes no word and no order, and waits until every line reads.
