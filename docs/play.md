# Make a machine you can play

A Turing machine has tapes, a head on each, and rules. That is enough for a game. This guide goes from an empty page to one in five steps, and each step is a whole machine you can run.

For each one, press **Source** at the top right of the canvas, take out what is there and paste the machine in. Then open the **Run** tab. You do not have to understand every line to go on to the next step.

## 1. Draw a line

```
mtm "A line"
alphabet a
tapes 2
tape a * > blank

show tape 2 as "Page", a drawing, "*" yellow

start draw
  a blank -> step, write a *, move stay right
  blank blank -> done

state step
  a blank -> draw, write a >, move right right

accept done

test accept aaaa
```

Press **Tests** under the canvas, and then the word `aaaa`: it goes into the run box and starts to run. Step through it and watch the page: a square for each letter.

How to read it:

- `tapes 2` gives the machine two tapes. The word is on tape 1, and tape 2 is empty.
- `show tape 2 as "Page", a drawing` has the app draw what is written there. `*` colours a square, and `>`, `<`, `^` and `v` move the pen one square. So `*>*>*` is three squares in a row.
- `a blank -> step, write a *, move stay right` is one rule. When tape 1 has an `a` and tape 2 is blank, write `a` and `*`, let the first head stay and move the second right, and go to `step`. Reads, writes and moves always come one for each tape, in order.

**Try it:** give it a longer word. Then change `write a >` to `write a v`.

## 2. Draw a shape

One letter can only mean one thing. With four, the word can be a path.

```
mtm "Follow the arrows"
alphabet > < ^ v
tapes 2
tape > < ^ v * blank

show tape 2 as "Page", a drawing, "*" yellow

start dot
  > blank, < blank, ^ blank, v blank, blank blank -> look, write any *, move stay right

state look
  > blank -> dot, write > >, move right right
  < blank -> dot, write < <, move right right
  ^ blank -> dot, write ^ ^, move right right
  v blank -> dot, write v v, move right right
  blank blank -> done

accept done

test accept ">>>vvv<<<^^"
```

The machine colours the square it is on, looks at the next arrow, and passes it to the pen. The word `>>>vvv<<<^^` draws a box.

`any` in `write any *` leaves a cell as it was, whatever that is.

**Try it:** write a word that draws the first letter of your name.

## 3. Move it with the keys

The machine from step 2 needs one more line to be a sketch pad:

```
mtm "Sketch pad"
alphabet > < ^ v
tapes 2
tape > < ^ v * blank

show tape 2 as "Page", a drawing, "*" yellow
keys to tape 1 at look, up as "^", down as "v", left as "<", right as ">"

start dot
  > blank, < blank, ^ blank, v blank, blank blank -> look, write any *, move stay right

state look
  > blank -> dot, write > >, move right right
  < blank -> dot, write < <, move right right
  ^ blank -> dot, write ^ ^, move right right
  v blank -> dot, write v v, move right right
  blank blank -> done

accept done

test accept ">>>vvv<<<^^"
```

Clear the run box and press **Play**. The arrow keys draw.

`keys to tape 1 at look, up as "^"` says that pressing Up writes `^` on tape 1. The machine did not change at all: it reads its word as before, and now you are typing the word while it runs. When it wants the next letter and there is none, it waits.

**`at look` matters.** It names the state that reads the keys. Without it the machine waits in whichever state finds nothing new on tape 1. Here that is also `dot`, so each square would only appear with the key after it. **Problems**, under the canvas, says so when it is missing.

This one comes with the app: open the examples of a multi-tape machine and choose **Sketch pad**.

## 4. A game that goes on by itself

A dot falls, and you steer it onto the green pad.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/falling-dot-dark.webp">
  <img src="media/falling-dot-light.webp" alt="The game won: the dot has landed on the pad, beside the machine as a diagram and as text">
</picture>

<sup>The game won, beside the machine that is playing it.</sup>

```
mtm "Falling dot"
about "Steer the dot onto the green pad. The arrow keys move it, and it falls by itself."
alphabet 0 1 ";" ":" v ^ < > * . W P -
tapes 4
tape 0 1 ";" ":" v ^ < > * . W P - blank

show tape 2 as "Screen", a drawing, "*" yellow, P green
keys to tape 1 at wait, left as "<", right as ">", nothing as "."

# The word begins with the picture of the level. It is copied to the screen, up to the ":".
start copy
  0 blank W - -> copy, write 0 0 any any, move right right stay stay
  1 blank W - -> copy, write 1 1 any any, move right right stay stay
  ";" blank W - -> copy, write ";" ";" any any, move right right stay stay
  * blank W - -> copy, write * * any any, move right right stay stay
  P blank W - -> copy, write P P any any, move right right stay stay
  > blank W - -> copy, write > > any any, move right right stay stay
  < blank W - -> copy, write < < any any, move right right stay stay
  ^ blank W - -> copy, write ^ ^ any any, move right right stay stay
  v blank W - -> copy, write v v any any, move right right stay stay
  ":" blank W - -> wait, move right stay right stay

# One key: which way does the dot go? Tape 3 is the floor under it, and goes the same way.
state wait
  < blank . -, < blank P - -> fall, write any < any any, move right right left stay
  > blank . -, > blank P - -> fall, write any > any any, move right right right stay
  . blank . -, . blank P - -> fall, move right stay stay stay

# One row down, and a mark off tape 4.
state fall
  any blank any - -> dot, write any v any any, move stay right stay right

state dot
  any blank any any -> show, write any * any any, move stay right stay stay

# "0;" shows the picture, and the pace holds it there.
state show
  any blank any any -> shown, write any 0 any any, move stay right stay stay
state shown
  any blank any any -> check, write any ";" any any, move stay right stay stay

# A wall has no rule here, and nor has the floor beside the pad: the run ends, and the dot is lost.
state check
  any blank . -, any blank P - -> wait
  any blank P blank -> landed

accept landed

test reject "10000;1;11111010;vvvvvvvvvvvvv>>>>>>P>P>P<<<<<<<<^^^^^^^^^^^^^*0;:,,W......PPPW,------------" as "The level, with nobody steering"
test accept "10000;1;11111010;vvvvvvvvvvvvv>>>>>>P>P>P<<<<<<<<^^^^^^^^^^^^^*0;:>>>.>>>.....,,W......PPPW,------------" as "Onto the pad"
test reject "10000;1;11111010;vvvvvvvvvvvvv>>>>>>P>P>P<<<<<<<<^^^^^^^^^^^^^*0;:>>..........,,W......PPPW,------------" as "Beside it"
test reject "10000;1;11111010;vvvvvvvvvvvvv>>>>>>P>P>P<<<<<<<<^^^^^^^^^^^^^*0;:>>>>>>>>>>,,W......PPPW,------------" as "Into the wall"
```

Press the first word in **Tests** and then **Play**. Hold the right arrow. It also comes with the app, as **Falling dot**.

Three things are new.

**The level is the word.** It has a part for each tape, with commas between:

| Tape | In this level | It is |
| --- | --- | --- |
| 1 | `10000;1;11111010;vvvvvvvvvvvvv>>>>>>P>P>P<<<<<<<<^^^^^^^^^^^^^*0;:` | the picture to start from, then the keys |
| 2 | | the screen, empty |
| 3 | `W......PPPW` | the floor: walls, air and a pad three wide |
| 4 | `------------` | how far there is to fall, a mark for each row |

**A head can count.** The machine never works out where the dot is. The head on tape 3 is always above the piece of floor the dot is above, and the head on tape 4 has a mark left for each row left.

**A pace makes it go on.** `10000;1;11111010;` is the command for a pace: number 16, with 1 number after it, 250 milliseconds. Each `0;` shows the picture, and the next one waits its time. Because the program has a pace, `nothing as "."` gives the machine a `.` whenever it wants a key and none is down. Without a pace it would wait for you. [All the commands](automasm.md#a-tape-as-a-drawing) are in the AutomASM guide.

And it is still an automaton. Landing is accepting, so **the words this machine accepts are exactly the ways to win**. The tests are four games.

**Try it:**

- Make it faster: `11111010` is 250. What is 125?
- Make a new level. Move the pad on tape 3, and in the picture on tape 1 too.
- Give the dot no trail. Before it moves, write `10;0;*10;110;`: colour 0 rubs out, and colour 6 is yellow.

## 5. The same game on a computer

Rubbing out, a score and a pad that moves would each take this machine many more states. That is what a computer is for, and a Turing machine can be one. [STRAND-15](https://github.com/thethinkmachine/strand-15) is a 15-tape machine with a processor in its rules, and it comes with a small C compiler.

```c
#width 16
word x, y, pad, key, score, seed;

void box(word colour, word left, word top, word wide, word high) {
    out(2); out(colour); out(6); out(left); out(top); out(wide); out(high);
}
void new_dot() {
    x = 9; y = 0;
    seed = seed * 25173 + 13849;                 // somewhere else for the pad
    pad = (seed >> 8) % 16;
}
void main() {
    seed = 7;
    out(1); out(20); out(24);                    // size: 20 wide, 24 high
    out(16); out(1); out(120);                   // pace: 120 milliseconds a picture
    new_dot();
    while (1) {
        out(4);                                  // clear
        box(7, pad, 23, 4, 1);                   // the pad, green
        box(6, x, y, 1, 1);                      // the dot, yellow
        out(8); out(1); out(1); out(score);      // the score, in small digits
        out(0);                                  // show it

        key = in();                              // 0 when no key is down
        if (key == EOF) return;
        if ((key & 1) && x > 0) x--;             // left
        if ((key & 2) && x < 19) x++;            // right
        y++;
        if (y == 23) {
            if (x >= pad && x < pad + 4) score++; else score = 0;
            new_dot();
        }
    }
}
```

`out` prints a number on the screen's tape, and the numbers are the commands from the table: 1 is the size, 2 a colour, 6 a box, 8 a number and 0 shows it. `in` asks for a key.

1. Get STRAND-15 and install it: `pip install .` in its folder.
2. Save the program as `dot.c`, and run `strand15 word dot.c > dot.word`. That file is the program as a word.
3. Open `machine/strand15.automasm` in AutomataStudio. If these two lines are not in it, add them in **Source**, under `tapes 15`:

```
show tape 10 as "Screen", a drawing
keys to tape 9 at "Input and Output/read", left as "1;", right as "10;", nothing as "0;"
```

4. Drop `dot.word` on the window, which puts the word in the run box, and press **Play**.

Each picture is about a hundred thousand moves of the machine.

**Draw little.** A box costs a machine about as much as one square, however big it is. So draw with boxes, and [shapes](automasm.md#a-tape-as-a-drawing) for what comes back often.

## When it does not work

| What you see | What it may be |
| --- | --- |
| Each square comes one key late | The `keys` line does not say which state reads them. Add `at` and the state |
| It waits for a key and should go on | There is no pace, or no `nothing as` in the `keys` line |
| It never waits, or stops at once | The state in `at` is not the one that reads tape 1 |
| Nothing is drawn | The first number has to be a command, and every number needs its `;` |
| "Each read tuple must be unique" | Two rules of a state read the same thing. `any` reads a blank cell too |
| It stops where it should not | No rule fits. Press **Run** in place of Play and step to the end: the state it stops in needs one |
