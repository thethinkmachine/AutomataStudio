# Setting and solving exercises

An exercise is a task with an answer the app can check. You draw the right machine once, and
every student who opens the exercise can check their own as often as they like. A wrong
answer comes back with a word that shows why.

There is no account and no server. An exercise is a file or a link.

- [Making one](#making-one)
- [Sending it](#sending-it)
- [What a student sees](#what-a-student-sees)
- [How an answer is checked](#how-an-answer-is-checked)
- [Asking for the smallest machine](#asking-for-the-smallest-machine)
- [Grading a class](#grading-a-class)
- [What it does not protect against](#what-it-does-not-protect-against)

---

## Making one

1. **Draw the answer**, or open one from the [library](library.md). Test it well, since every
   student is compared with it.
2. Open the **⋯** menu at the top right and choose **Create Exercise from This Machine…**.
3. Write the task and choose the rules, then press **Open as exercise** to see it as a
   student will.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/exercise-create-dark.webp">
  <img src="media/exercise-create-light.webp" alt="The Create Exercise window, with a title, a task and the machine types a student may use">
</picture>

| Setting | What it does |
| --- | --- |
| **Task** | what the student should build. Markdown and math work. |
| **Reference answer** | the machine on your canvas, or the grammar in the Grammar view |
| **The student answers with** | a machine, or a context-free grammar |
| **Allowed machine types** | which kinds of machine count as an answer |
| **Most states allowed** | the largest machine you will take |
| **Check words up to length** | how far to check when the answer cannot be compared exactly |
| **Hints** | one on each line. A student sees them one at a time, when they ask. |
| **StateMate during this exercise** | the [AI assistant](statemate.md): off, hints only, or full help |
| **Let students open the reference answer** | off unless you turn it on |

The answer can be any machine that reads a finite word, a register machine or a context-free
grammar. ω-automata and multi-tape machines cannot be exercises yet.

The task is not filled in from your machine's description, because that usually says how the
machine works.

## Sending it

- **Copy link** puts the whole exercise in one link. Paste it in an email or a course page.
- **Download** saves it as a file, which suits a course site or the command line.

The student's copy opens on a blank canvas. Your drawing, your notes and your description are
not in it, only the answer the app checks against, and that is scrambled.

## What a student sees

A blank canvas with the alphabet filled in, and the task at the top of the **Machine** tab.
They build a machine as usual and press **Check answer**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/exercise-check-dark.webp">
  <img src="media/exercise-check-light.webp" alt="A wrong answer: the app says that 101 should be rejected but the machine accepts it">
</picture>

<sup>A machine that only counts 1s, handed in for *multiples of 3*. The app names the shortest word that shows it is wrong.</sup>

**Run this word** plays that word through their machine, so they can watch it go wrong.
They can check as often as they like, and the attempts are counted.

To hand it in, they download their workspace with **Share → Machine file**.

## How an answer is checked

What the app can promise depends on the machines, and the result says which of these it did:

| Both answers are | It checks | A pass means |
| --- | --- | --- |
| DFAs, NFAs or ε-NFAs | the two languages, exactly | **proved** correct |
| anything else, such as a PDA, a Turing machine or a grammar | every word up to the length you set | correct on every word checked |

The second kind of pass is not a proof. A longer word could still tell the two apart, so
choose a length that reaches the interesting cases. For *aⁿbⁿ* with a mistake at *n* = 5,
a limit of 8 would miss it, because `aaaaabbbbb` has ten symbols.

A transducer is compared on what it prints, and a register machine on its output registers.

## Asking for the smallest machine

Draw the minimal DFA as your answer, allow only **DFA**, and set **Most states allowed** to
its number of states. A correct machine with more states is refused.

**Make it as small as possible**, in [Algorithms](algorithms.md), builds the minimal DFA from
yours.

## Grading a class

The [command line](cli.md) grades a folder of submissions at once:

```sh
automata grade exercise.automaton submissions/ --csv grades.csv
```

It gives each wrong answer the word it gets wrong. `automata similar` groups submissions that
accept the same language, `automata generate` writes exercises with their answers, and there
is an output for Gradescope. See [the command-line guide](cli.md).

## What it does not protect against

Your answer travels inside the exercise so that it can be checked with no server. It is
scrambled, so nobody reads it by accident, but it is **not encrypted**, and a determined
student could recover it. The StateMate setting is the same: it applies in the exercise's own
tab and nowhere else.

That suits practice and homework. Do not use it for an exam that has to be secure. Grading
the submissions yourself does at least mean that nobody can fake a result.
