# Your first machine

This guide builds a small machine from nothing, tests it, finds a mistake in it and fixes
it. It takes about five minutes and you need no experience with the app.

The machine is a DFA that accepts binary words with an **even number of 1s**: `11` and
`1010` are accepted, `1` and `111` are not. It needs two states, because the only thing to
remember is whether the number of 1s so far is even or odd.

1. [Place two states](#1-place-two-states)
2. [Say what it reads](#2-say-what-it-reads)
3. [Mark where it accepts](#3-mark-where-it-accepts)
4. [Add the moves](#4-add-the-moves)
5. [Write the tests](#5-write-the-tests)
6. [Find the mistake](#6-find-the-mistake)
7. [Run a word](#7-run-a-word)
8. [See what it means](#8-see-what-it-means)

> The app can also teach this itself. On an empty canvas, **Build your first DFA** asks for
> one thing at a time, and does any step for you.

---

## 1. Place two states

Open [automatastudio.pages.dev](https://automatastudio.pages.dev/). The box at the top
right says which kind of machine you are building. It says **DFA** to begin with, unless you
chose another kind when you first opened the app.

Press **Start blank**, then pick the **State** tool from the toolbar on the left and click
the canvas twice, a little apart. You have `q0` and `q1`. The first state you place is the
**start**, which the green arrow points at.

`q0` will mean *an even number of 1s so far*, and `q1` *an odd number*.

## 2. Say what it reads

In the **Machine** tab on the right, type `0, 1` in the box under **Alphabet** and press
Enter. These are the symbols a word can be made of.

## 3. Mark where it accepts

Pick the **Select** tool and click `q0`. The **Selection** tab opens with everything about
that state. Under **Role**, press **Accepting**. A second ring appears around it.

No 1s at all is an even number, so the empty word is accepted, and the start state is the
right one to mark.

## 4. Add the moves

Pick the **Transition** tool. Click the state a move starts from, then the state it goes
to. The Selection tab asks which symbol it reads: choose it and press **Add**.

| From | Reads | To |
| --- | --- | --- |
| `q0` | `0` | `q0` |
| `q0` | `1` | `q1` |
| `q1` | `1` | `q0` |

For the first one, click `q0` twice: it goes back to itself.

There should be a fourth move. Leave it out for now, and let the app find it.

## 5. Write the tests

Open **Tests** along the bottom. Type a word, choose what the machine should answer, and
press **Add test**:

| Word | Expected |
| --- | --- |
| *(leave the box empty)* | Accept |
| `11` | Accept |
| `1010` | Accept |
| `1` | Reject |
| `111` | Reject |

The tests are saved with the machine and run again after every edit. Four pass, and
`1010` fails: it should be accepted, and the machine rejects it.

## 6. Find the mistake

Open **Problems**, beside Tests. It says that `q1` has **no move on 0**, and the missing
move is drawn on the canvas as a dashed loop.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/first-machine-problem-dark.webp">
  <img src="media/first-machine-problem-light.webp" alt="The machine with its missing move drawn as a dashed loop on q1, and the problem named in the list below">
</picture>

<sup>The canvas shows where the move is missing. A DFA that reads a symbol it has no move for rejects the word.</sup>

A `0` does not change how many 1s there are, so the move goes from `q1` back to `q1`. Add
it as you did the others, or press **Add a move…** in the list. All five tests pass.

## 7. Run a word

Open the **Run** tab, type `1010` and press Enter. The machine reads it a symbol at a time:
the state it is in lights up, and the word box marks the symbol being read. When the word
ends in `q0`, it is **Accepted**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/first-machine-run-dark.webp">
  <img src="media/first-machine-run-light.webp" alt="The finished machine after running 1010, which it accepts, with all five tests passing">
</picture>

<sup>The word has been read, the run ended in `q0`, and every test passes.</sup>

Drag the slider to go to any step, or use the arrows beside it.

## 8. See what it means

Open **Analyze**. The app has worked out what your machine means:

- a **regular expression** for the same language, `(0 | 1·0*·1)*`;
- whether it is **deterministic**, **complete** and has no **unreachable** states;
- **Words by length**, a square for every short word, filled where it is accepted;
- the **formal definition**, *M = (Q, Σ, δ, q₀, F)*, filled in for your machine.

Your work is kept in this browser as you go. To give the machine to someone, press
**Share** and **Copy link**.

## Where to go next

- [Running a machine](running.md): breakpoints, traces, and machines that never stop.
- [Save, share and export](sharing.md): files, links, pictures and code.
- [Algorithms](algorithms.md): minimise this machine, or turn it into a grammar.
- [Make a machine you can play](play.md): the same idea with a tape and arrow keys.
