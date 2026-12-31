# AutomASM: a machine as text

Every machine in AutomataStudio can be read and edited as text, a line per move. In the app it is the **Source** view, beside Diagram and Table. On disk it is an `.automasm` file, which the app opens and the [command line](cli.md) reads and writes, so a machine can live in Git and two versions of it can be compared line by line.

This is **AutomASM 1.0**. A file written for it means the same in every later version.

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
- `alphabet` lists the symbols it reads. Every machine has this line, before its first state, and every symbol a move uses is listed there or in the lines for what it stores and prints.
- A state opens with `state` and its name, or with `start`, `accept`, or both in that order. Its moves are the lines under it, all indented the same.
- A move is what it reads, an arrow, and where it goes: `0 -> r1`. Several symbols share a line with commas between them, `0, 1 -> r1`, and several states with spaces, `0 -> r0 r1`.
- A name or a symbol that is not one plain word goes in quotes: `state "count a"`. So does one of [the words kept for the language](#words-kept-for-the-language): `start "start"`.
- `#` starts a comment, with a space before it, and is saved with the machine. The symbol # is written `"#"`.
- Where states stand is not in the text. On the diagram each keeps its place, and a new one is placed for you.

These symbols are spelled out: `eps` for the empty word ε, `any` for Σ, any symbol at all, on a tape a blank too, `blank` for an empty tape cell, `leftend` and `rightend` for the ends of a bounded tape. No letter is special: `ε`, `*` and `_` are symbols like any other.

**When a machine can make only one move.** In a deterministic machine two moves that could both be made are a mistake, and it is not run until one goes. A move on a symbol and one on `any` can stand together: the one on the symbol is made, and `any` is for the rest.

## Each kind of machine

| First word | Machine |
| --- | --- |
| `dfa` `nfa` `enfa` `2dfa` `2nfa` `pfa` | finite automata, two-way ones and the probabilistic one |
| `dba` `dcoba` `dpa` `dwa` `nba` `ncoba` `npa` `nwa` | automata on infinite words |
| `dpda` `npda` `2pda` `queue` `counter` `epda` | automata with a stack, two stacks, a queue, a counter, or a stack of stacks |
| `tm` `ndtm` `mtm` `lba` `itm` `minsky` | Turing machines and the register machine. `itm` is short for a `tm` with a `two-way tape`, and the app writes it as that |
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

What is empty is left out: a move that pops nothing has no `pop`, and one that prints nothing has no `print`. A Turing move with no `write` leaves the cell as it is, and one with no `move` stays. A two-way machine always says where its head goes.

There is no plain `pda`, since the name is used for both kinds: a file says `dpda` when only one move can be made at a time, and `npda` when there is a choice.

A Moore state prints, `state q1 prints 0`, and a parity state has a priority, `state q1 priority 2`.

Lines at the top say what else the machine has, when it has it:

| Line | Says |
| --- | --- |
| `stack Z A B`, `queue A B`, `tape 0 1 blank` | the symbols it stores |
| `output 0 1` | the symbols it prints |
| `tapes 3`, `two-way tape` | how many tapes, and that they run on to the left |
| `registers x in, y in, z out, t` | its registers, and which hold the input and the answer |
| `accepts by empty stack` | a stack with nothing on it but the bottom symbol accepts, not a state. A queue says `empty queue` |
| `ends by empty stack` | the same for a pushdown transducer that only prints |
| `accepts above 1/2` | the chance a probabilistic machine must be above. It always says one |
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

- `as a picture` makes the tape a screen, a square of colour for each cell. See below.
- The name is optional: `show tape 2, number`. Blanks and end markers around what is written are left out.
- `show tape 1 I as "load"` is what an item of a list is called, the first in each row when there are several. Write as many on a line, and as many lines, as you like.
- While the machine is in the middle of writing, a tape may say nothing. Its last value stays, faded.
- In the app, the `…` beside a tape sets the same things, and **Meaning | Cells** switches between the two.

`step to` works on any machine. It adds a button to the Run panel that goes on to the next time the machine is in that state, and back to the last. Right-click a state and choose **Make a step button** to add one from the diagram.


### A tape as a picture

```
show tape 3 as a picture, 64 in a row, 0 black, 1 white, 2 red
show tape 10 as "Maze", a picture, new line "/", "." "#1b2440", "+" blue
```

- **`64 in a row`** reads the tape as a screen: the first 64 cells are the top row. Every cell has its place, so a blank is an empty square.
- **`new line "/"`** reads it as something printed, a row at a time. An empty row ends the picture, and the last one that was ended is what you see, so you never see one half drawn.
- **A colour** is `black`, `white`, `gray`, `red`, `orange`, `yellow`, `green`, `cyan`, `blue`, `purple`, `pink` or `brown`, or six digits in quotes like `"#ff8800"`. With none given, the app picks some.
- **`drawn at the step`** takes the picture only when the machine is in the state the `step to` line names, for a screen that is redrawn in place.

In the app the picture can fill the screen or be saved as a PNG, and pointing at it shows the symbol on each square, where the squares are big enough to read one. The example **Sierpinski's triangle** (multi-tape machines) draws one.

### A tape as a drawing

A picture is every square of it, in order. A drawing is what to draw: the machine writes that on a tape, and the app draws it. There are two ways to write it, and one tape can use both.

**With a pen**, for a machine built by hand. Each symbol does one thing:

| Symbol | What the pen does |
| --- | --- |
| `*` | colours the square it is on |
| `>` `<` `^` `v` | moves one square |

So `*>*>*` is three squares in a row. A symbol you give a colour does what `*` does, in that colour:

```
show tape 2 as a drawing, "*" yellow
show tape 3 as "Curve", a drawing, "-" orange, "|" cyan
```

The examples **A spiral** and **Dragon curve** (multi-tape machines) draw this way.

**With commands**, for a program that has numbers to hand, on a machine that is a computer. Each is a few binary numbers with a mark after every one, `;` unless the line says `numbers end` something else. The first says which command it is:

| | Command | Numbers after it |
| --- | --- | --- |
| 0 | **Show** what has been drawn. Once a drawing says this, it is only seen as it was then, never half done | |
| 1 | **Size** of the drawing. Without one it is as big as what is on it | width, height |
| 2 | **Colour** to draw with from now on | which |
| 3 | **Mix** a colour | which, red, green, blue, each to 255 |
| 4 | **Clear** everything | |
| 5 | **Dot** | x, y |
| 6 | **Box** | x, y, width, height |
| 7 | **Line** | from x, y, to x, y |
| 8 | **Number**, written small | x, y, the number |
| 9 | **Letter**, written small | x, y, its character code |
| 10 | **Shape**: what is drawn from here is kept as one, and not drawn yet | which, width, height |
| 11 | **End** of the shape | |
| 12 | **Place** a shape | which, x, y, and 0 as it is, 1 mirrored, 2 upside down or 3 both |
| 13 | **View**: what is at the top left, for a scene bigger than the drawing | x, y |

`x` counts from the left and `y` from the top, both from 0. The colours are 1 black, 2 white, 3 gray, 4 red, 5 orange, 6 yellow, 7 green, 8 cyan, 9 blue, 10 purple, 11 pink and 12 brown; **mix** changes one or makes a new one, and 0 rubs out. Inside a shape, 0 is the colour it is placed in, and so is no colour at all. A pen draws in a shape too, starting at its top left. A shape can place other shapes, and is looked up when it is placed, so changing one changes everything made of it.

A box 16 wide and 8 high at 120, 58 is `110;1111000;111010;10000;1000;`. In a language for your machine that is a print of 6, 120, 58, 16 and 8.

These fourteen will always mean this. **Every command from 14 on says how many numbers it has**, right after which command it is: `10100;11;111;111;111;` is command 20 with three numbers, each 7. The app steps over one it does not know, so a program made for a later version still draws everything else here. These are the ones there are:

| | Command | Numbers after it, once it has said how many |
| --- | --- | --- |
| 14 | **Pixels**, a colour for each square of a box | x, y, width, height, 0 by rows or 1 by columns, then the colours |
| 15 | **Text**, onto a page under the picture | a code for each letter |
| 16 | **Pace**, how long each picture stays before the next **show** | milliseconds, up to 10,000, or 0 for no wait |
| 17 | **Mouse**, to be told of [the mouse](#the-mouse) on the picture | 1 to be told, 0 no longer |

- **A pixel's colour** is one number, 5 bits of red, 6 of green and 5 of blue: `63488` is red, `2016` green, `31` blue and `65535` white. With fewer colours than squares, the rest stay as they were. A box costs a machine far fewer moves than the same squares one by one.
- **The page** has no x and y. Each **text** goes on where the last stopped; 10 is a new line, 12 starts an empty page, and 8 rubs out the last letter but never a new line. A letter is its Unicode number, all of it in one: 128512 is 😀. It is seen with the picture, or alone if there is none.
- **A machine that is ahead of its pace waits for it**, so no picture is missed and an animation is as fast on every computer that can keep up. Only **Play** and **Just run** keep a pace.

Commands from 1000 on are yours: no version will give them a meaning.

**Letters and nothing else.** No command is a number from 32 to 126, so a tape whose first number is one of those is not a drawing but a page of text, all of it: `1001000;1001001;` is HI. In it 10, 12 and 8 mean what they do on the page, nothing is a command, and the pen does not draw. Such a text cannot begin with a new line, since 10 is **shape**.

A drawing can be 1024 by 1024, and one with no size goes 512 squares from where the pen starts. A shape can have 20,000 parts, and there can be 4096 shapes, one inside another six deep. One command can do 4,194,304 of work, where each part it draws counts as 8 and each square a part fills as 1; what it has not begun by then is not drawn. Like every way of showing a tape, a drawing only reads: the machine runs the same with the line and without it.

### Bigger, or in a window

Point at a picture or a drawing for its buttons. One saves it as a PNG, one fills the screen with it, and one opens it in a window that floats over the app. The window stays up while you look at Source, the table or another tab, keeps the picture's shape when you resize it, and opens where you left it. Closing it puts the picture back in the panel; a run is not stopped. If the machine reads keys, a line under the picture says what the run is doing; the arrow at its end brings up the keys.

In Chrome and Edge a fourth button keeps it on top of your other apps. A phone has no windows, so there it fills the screen.

### Keys the machine can read

[Make a machine you can play](play.md) builds a game with these, a step at a time.

```
keys to tape 9 at "Input/read", up as "1;", left as "10;", right as "11;"
```

With this line, **Play** runs the machine without a step limit, and pressing Up writes `1;` on tape 9. A key is `up`, `down`, `left`, `right`, `space`, `enter`, `backspace`, `escape`, `tab`, `nothing`, [`mouse`](#the-mouse) or one character. The Escape and Tab of your keyboard stay the app's, to stop listening and to go to the next button; press theirs under the picture.

The machine waits for a key when its head is on the blank after everything written so far. **`at` names the state that reads the input.** Without it the machine waits in any state that is on that blank, and one still busy with the last key then stops for the next too soon. Leave it out only if the machine is never there but to read. So the run is the one it would have made with all the keys typed first: **Same keys again** repeats it exactly, and a machine that already reads its input to the end can be played as it is. **End the input** lets it read the blank as the end.

A game that goes on by itself also says what no key is, `nothing as "0;"`. The machine is given that whenever it wants a key and none is down, and an arrow or Space each time it asks for as long as it is held. Any other key is given once for each press. **Keep going** switches it off and on. On a machine whose screen is a drawing, that is only once the program has set a **pace**: one `keys` line can then serve every program, and one with no pace, such as chess, waits for its key.

With more than ten keys beside the arrows, the letters and digits come up with the arrow at the end of the line over them, **All keys**.

Tests, grading and an ordinary run never use keys.

#### The mouse

A drawing with a size can be pressed with the mouse or a finger, once its program asks with command 17:

```
keys to tape 9 at "Input/read", enter as "100000;", mouse as "10000010;"
```

What `mouse` writes is followed by three numbers, written as the drawing's own are: `x`, `y`, and 1 while the button is down or 0 when it is let go. So a press on the square at 5, 3 writes `10000010;101;11;1;` here. `x` and `y` count from the top left of the picture, whatever its **view**.

The machine is given one when the button goes down on the picture, one for each new square the mouse is pulled to, and one when it is let go, wherever that is. If it is too busy for every square it gets the newest, but always the end of a press. While a program wants the mouse, a picture in a window is moved by its title.

## Tests

`test accept` and `test reject` list words, with spaces between them; `eps` is the empty one. A test on its own line can say more:

```
test accept 1011 gives 1110        # what a transducer prints, or a register machine answers
test accept 1011 leaves 1100       # what is on the tape at the end
test accept 1011 as "11 + 1"       # a name for it
test accept 3, 4 gives 12          # a register machine's input
```

A word has to be one the machine can be given. `leaves` is not for an `ndtm`, whose runs can each leave something else, and a transducer with several outputs passes when it can print what the test says.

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

## Versions

`automasm 1` on the first line says which version a file needs. It can be left out, which means 1.0. An app that is too old for a file says so instead of reading it wrong.

**Files from before 1.0.** AutomataStudio 4.0 wrote a few things that 1.0 does not allow, such as a block called `Start` without quotes, or `leftend` on a tape that has no ends. The app brings such a file up to date when you open it and tells you, and `automata convert old.automasm -o new.automasm` does the same.

### Words kept for the language

As names or symbols these go in quotes, in small letters or capitals:

`about` `accept` `accepts` `alphabet` `any` `as` `at` `automasm` `blank` `block` `bottom` `ends` `eps` `exit` `gives` `leaves` `leftend` `output` `prints` `priority` `queue` `registers` `reject` `rightend` `stack` `start` `starts` `state` `tape` `tapes` `test` `two-way`

These mean nothing yet, and are kept for later versions: `always` `assert` `define` `each` `else` `except` `expect` `export` `for` `from` `if` `import` `include` `let` `macro` `never` `not` `param` `repeat` `template` `type` `unless` `use` `version` `when` `where` `with`

The list never grows in version 1. Other words, such as `write`, `push` and `in`, are free.

## In the app

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/cpu-source-dark.webp">
  <img src="media/cpu-source-light.webp" alt="A CPU as text: blocks inside blocks, some folded, one open, with a minimap of the whole file">
</picture>

The text and the diagram are one machine. A line that reads is applied as soon as you stop typing, as one undo step. A line that does not is marked with what is wrong and often a fix to press, and the diagram stays as it last read. A machine that can be drawn but not run yet, such as one with no start state, is drawn, and says why it cannot run. What the checks find is on the lines too.

The text can stand beside the diagram, on either side of it. A− and A+ over it change its size, and Settings → Editor has the rest: line numbers, wrapping, suggestions, and whether it follows a run.

**How it looks and types.** Settings → Editor has the font (any on your computer, by name), size, weight and spacing, a colour theme of its own and a colour for each part, the caret, relative line numbers, a ruler, indent guides, and which key takes a suggestion. A sample beside them shows each change before you apply it. All of it stays on your device and is in no file.

**The minimap.** When the text is longer than the view, a small picture of all of it stands down the right side, with each block's name on it. Press it to go there, or drag to scroll. Problems, search matches, what is selected and where a run is are marked on it, and the edge shows them for the whole text. Settings → Editor → Minimap shows it always, or never, and the button beside A+ hides and shows it.

**Folding.** The arrow beside a block folds it to one line, which says what is in it; Alt+click takes every block inside it along. The buttons over the text collapse and expand all of them (Ctrl+Alt+[ and ]), and where blocks are inside blocks a menu shows the text down to a chosen level. Opening a block after collapsing all shows the ones inside it still closed. When a block's first line has scrolled away, the path of names around you stays at the top; press one to go to it.

The ⋯ button has the rest: find and replace, go to a line, format, wrapping, line numbers and what is shown on the lines. Each workspace's text keeps its folds and its place while you are in another.

**Names.** F2 on a state, a block or a register renames it everywhere it is meant, in moves, exits and tests, as one undo step. It goes by meaning: a block's own `done` is not the machine's, and a name that would then mean something else is refused. F12, or Ctrl+click (⌘ on a Mac), goes to where a name is made, and from there to each place it is used.

**Typing in several places.** Ctrl+D adds the next word like the one selected and Ctrl+Shift+L every one; Alt+click adds a caret, and Shift+Alt+drag selects a column. Ctrl+/ comments lines out and back in.

**Snippets.** In an empty document, `dfa`, `npda`, `tm` and `mtm` are offered as whole machines; at the start of any line, `state` and `test` are a few lines each. Take one and Tab goes from place to place, with every place of the same name filled in together. Settings → Editor → Snippets shows them and holds your own: a word, and what it becomes, with `${name}` for each place.

**Other keys.** These are the keys the app comes with. Settings → Shortcuts changes any of them, can start from VS Code's or Notepad++'s, and has a switch for Vim keys, where `:w` saves.

**Format.** Shift+Alt+F sets the indents, the spaces and the blank lines the way the app writes them. It changes no word and no order, and waits until every line reads.
