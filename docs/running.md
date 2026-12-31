# Running a machine

This guide covers what you can do once a machine is drawn: play a word through it, stop
where it matters, test many words at once, and find out why a run went the way it did.

Everything about one run is in the **Run** tab on the right. The tabs along the bottom look
at the run, or at many runs, in more depth.

- [Running a word](#running-a-word)
- [How to type a word](#how-to-type-a-word)
- [Stopping where it matters](#stopping-where-it-matters)
- [Reading a run](#reading-a-run)
- [Testing many words](#testing-many-words)
- [When there is no verdict](#when-there-is-no-verdict)
- [Long runs](#long-runs)
- [How the cost grows](#how-the-cost-grows)
- [Comparing two machines](#comparing-two-machines)

---

## Running a word

Type a word in the box and press Enter. The word box under the canvas does the same from
any tab. An empty box runs the empty word.

The controls under the box go to the start, back a step, forward a step, or to the end, and
the slider goes anywhere. The dial sets the speed, up to **Max**. The canvas lights the
state the machine is in, and the tape or stack is drawn as it changes.

From the canvas, <kbd>→</kbd> and <kbd>←</kbd> step forward and back.

A nondeterministic machine can be in several states at once, and all of them are lit. It
accepts if any one of its runs does.

## How to type a word

| Machine | Type | Example |
| --- | --- | --- |
| Most machines | the symbols, one after another | `0110` |
| An alphabet with longer symbols | the symbols with spaces or commas between them | `open close open` |
| ω-automata | what comes once, then what repeats forever in brackets | `a(b)` |
| Multi-tape Turing machine | a word for each tape, separated by commas; `ε` for an empty one | `101, ε` |
| Register machine | a number for each input register | `3, 4` |

A very long word can be opened from a `.word` file. See
[the file format](file-format.md#a-word-in-a-file).

## Stopping where it matters

A **breakpoint** pauses playback when the machine enters a state. Right-click the state and
choose **Breakpoint**, or select it and press <kbd>F9</kbd>. Press play to carry on.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/running-breakpoint-dark.webp">
  <img src="media/running-breakpoint-light.webp" alt="A Turing machine paused at a breakpoint, with its tape and the share of steps spent in each state">
</picture>

<sup>Paused at the breakpoint on `back to #`. *Where the steps go* shows which states this run has spent its time in.</sup>

Breakpoints belong to you and not to the machine: they are not saved in its file.

**Make a step button**, in the same menu, adds a button that runs to the next time the
machine is in that state. On a machine built in stages, one press then goes through a whole
stage. On a CPU, that is an instruction.

If the machine has [building blocks](building-blocks.md), you can also run one block on its
own.

## Reading a run

| Tab | Shows | For |
| --- | --- | --- |
| **Trace** | every step in words. Click a row to go to that step. | every machine |
| **Tree** | every way a nondeterministic machine tried to read the word, and where each one ended | machines that can branch |
| **Space-time** | the whole run as one picture, a row for each step, with the path of the head | machines with a tape |

A tab appears only when the machine has something to show in it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/busy-beaver-dark.webp">
  <img src="media/busy-beaver-light.webp" alt="A space-time diagram of a busy beaver, with the whole run beside a close view of it">
</picture>

<sup>A space-time diagram of a busy beaver: 47,176,870 steps, with the whole run at the right.</sup>

## Testing many words

**Tests** is a list of words, each with the answer you expect. It is saved with the machine
and runs again after every edit, and the app counts the ones that fail.

- **Samples** adds every short word over the alphabet.
- **Expect these** fills in the answers you have not set, using what the machine says now.
  Do this once the machine is right, and later edits cannot break it without you noticing.
- **As text** shows the list as lines of text, to paste a long one.
- Press a word to step through it in the player.

## When there is no verdict

Some machines can run forever, so a run has a limit: 10,000 steps for a Turing machine and
2,000 for a pushdown machine, unless you change it in Settings. A run that reaches it has
**no verdict**. That is not a rejection. The app does not know the answer yet.

It can often do better than give up:

- **A repeated configuration.** A deterministic machine that comes back to exactly where it
  was will do so forever. The app stops there and says that the machine never halts.
- **Behaviour**, in the **Analyze** tab of a one-tape Turing machine. Press **Classify** and
  it looks for a proof that the machine halts, or that it never does, from a blank tape or on
  a word you give it, and says which proof it found. When it finds neither it says *unknown*.

The status bar says how much can be known about a machine: **Can be proved** for DFAs, NFAs
and ε-NFAs, and **Can only be tested** for the rest.

## Long runs

**Just run**, on one-tape and multi-tape Turing machines, goes at millions of steps a second and past the
limit. It keeps no steps, so you cannot go back through them, but it can reach the end of a
run of billions.

What makes it fast is a **compiler**, and Settings → Simulation has a choice of them. **Stable** is
the best all-rounder. **Long scans** is experimental, and is faster on machines that go over long
stretches of tape. **No compiler** works every step out the plain way, to check the others against.
The answer is always the same. Hold the pointer over the speed to see which one is running.

### Saving a point

Press **Save point** while it runs to keep where it is. The run carries on. The point is listed under
the player, and **Continue** goes on from it, today or another day.

- **You do not have to remember to.** A long run you stop, reset or close is kept as **Where you
  left off**. While it runs it is also kept about once a minute.
- **Points belong to the machine.** Open the same file again and they are there. If you have changed
  the machine since, the point says so, and continues by the new rules.
- **They stay in this browser**, or in the desktop app. They are not part of the file, so they do
  not go with it to another computer.

A machine that draws or reads keys as it runs is played this way too.
[Make a machine you can play](play.md) builds one.

If the tape holds more than symbols, such as numbers or a picture, you can have it shown as
what it means. See [What a tape means](automasm.md#what-a-tape-means).

## How the cost grows

**Complexity** runs a machine on longer and longer words and charts the steps it takes and
the cells it visits. Choose the lengths and press **Run**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/running-complexity-dark.webp">
  <img src="media/running-complexity-light.webp" alt="Two charts, of steps and of cells visited, against the length of the word">
</picture>

<sup>The steps this machine takes grow somewhere between *n* and *n*². The solid line is the worst case and the dashed one the mean.</sup>

The growth it names comes from the words it ran. It is evidence and not a proof.

## Comparing two machines

Open both machines, each in a workspace of its own, then open **Compare** and choose the
other one. It is drawn beside yours, and the app looks for a word they disagree on.

- For **finite automata** the answer is exact: the shortest word they disagree on, or a proof
  that there is none.
- For **other machines** it checks every short word and says how far it looked.
