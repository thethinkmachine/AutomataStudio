# Algorithms

The Algorithms view holds the textbook constructions of automata theory as
interactive pages. Each one works on the machine on your canvas, shows its working
step by step, and can put its result back on the canvas as an ordinary machine you can
edit, run or export.

Open it with **Algorithms** in the bar on the left, or <kbd>4</kbd> on the canvas.
Your machine is drawn at the top, and the list on the right starts with what works on it as
it is. The search box filters the list, by plain name or by the textbook's.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/algorithms-dark.webp">
  <img src="media/algorithms-light.webp" alt="The subset construction part-way through: an NFA with five states on the left, the DFA being built on the right">
</picture>

<sup>*Make it deterministic* on an NFA for "1 in the fourth place from the end", at step 19
of 34. The move it reads is lit on the left and what it makes on the right.</sup>

- [How a page works](#how-a-page-works)
- [The catalogue](#the-catalogue)
- [Two-machine operations](#two-machine-operations)
- [The lexer generator](#the-lexer-generator)
- [Grammars](#grammars)

---

## How a page works

Most tools compute from the machine on the canvas as soon as you pick them. Some take an
input first: a regular expression, a word to trace, or a second machine.

- **Step by step.** A construction is told a step at a time with **Back** and **Next**. The
  part of your machine a step reads is lit, and what it adds is lit in the machine being
  built beside it. **All steps**, underneath, lists them, and pressing one goes to it.
- **Open in a new tab** puts what was built in a workspace of its own, so yours stays open.
- **Put it on this canvas** replaces the machine on the canvas instead. One
  <kbd>Ctrl</kbd>+<kbd>Z</kbd> brings back what was there.

The list has four parts: **for your machine**, **after one step first**, those that start
from text, and those for other types of machine. A tool in the second part reads a DFA and
you have an NFA. Pick it and the app makes the DFA in a tab of its own first, then runs it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/algorithms-tree-dark.webp">
  <img src="media/algorithms-tree-light.webp" alt="An NFA and the tree of every path it takes on a word">
</picture>

## The catalogue

Each tool is listed under what it does, with the textbook's name beneath.

**Finite automata**

| Tool | Textbook name | What it does |
| --- | --- | --- |
| Make it deterministic | Subset construction | an NFA or ε-NFA to a DFA, from ε-closure(q₀) |
| Make it as small as possible | Minimisation, by table filling | distinguishable pairs, equivalence classes, the minimal DFA |
| Watch it shrink, pair by pair | Myhill–Nerode table | the same, a marking round at a time |
| Remove the ε-moves | ε-elimination | adds the moves the ε-moves stood for |
| Turn it into a regular expression | State elimination | on a generalised NFA |
| Turn it into a grammar | Right-linear rules | states become variables, moves become rules |
| Which states do nothing? | Dead and unreachable states | which can be reached, which can still accept, and which are neither |
| Every path on a word | Computation tree | every branch on a word, level by level |
| Where ε-moves lead | ε-closure table | the ε-closure of every state |
| Its moves as a table | δ, the transition function | a row a state, a column a symbol |

**New machines from old**

| Tool | Textbook name | What it does |
| --- | --- | --- |
| Accept everything else | Complement | completes the DFA with a trap state, then swaps accepting and not |
| Reverse it | Reversal | Lᴿ |
| Repeat it | Kleene star | L\* |
| Either machine | Union with M₂ | L(M₁) ∪ L(M₂) |
| Both machines at once | Intersection with M₂ | L(M₁) ∩ L(M₂), by the product construction |
| One after the other | Concatenation with M₂ | L(M₁) · L(M₂) |

**Questions with an answer**

| Tool | Textbook name | What it does |
| --- | --- | --- |
| Is anything accepted? | Emptiness | whether an accepting state can be reached |
| Is the list of words finite? | Finiteness | whether there is a cycle among useful states |
| Is every word accepted? | Universality | whether the complement is empty |
| Same language as M₂? | Equivalence, by the symmetric difference | decides it |
| Same answer on a word? | Equivalence, by testing | runs one word, or checks the product with M₂ |

**Pushdown automata, Turing machines and transducers**

| Tool | Reads | What it does |
| --- | --- | --- |
| Every path on a word | NPDA, NDTM | breadth-first search over its branches, each with its stack or tape |
| Turn it into a grammar | one-tape Turing machines | an unrestricted (type 0) grammar for the same language |
| Its moves as a table | MTM | δ over several tapes, a row a move |
| Its moves and outputs as a table | Moore, Mealy | δ and λ |
| Move outputs onto the arrows | Moore | Moore to Mealy |
| Move outputs into the states | Mealy | Mealy to Moore: each state split once per output that enters it |

**From text**

| Tool | Textbook name | What it does |
| --- | --- | --- |
| A machine from a regular expression | Thompson's construction | a fragment for each operator, joined by ε-moves |
| Watch it built, piece by piece | Thompson's construction, in steps | the same, a fragment at a time |
| A machine from a regular grammar | Linear rules to an NFA | right- or left-linear |
| A tokenizer from patterns | Lexer generator | token rules to one minimal DFA and a working tokenizer |
| Two machines run as one | The product construction, explained | pairs of states, for ∩ and ∪ |
| A machine that runs machines | Universal Turing machine | describe a machine in JSON and run it on a word |

The regex syntax is `|` (union), concatenation, `*`, `+`, `?`, `()`, `[abc]`, `[a-z]`,
`{n,m}` and `ε`.

## Two-machine operations

The tools that name M₂ need a second machine. To set
one:

1. Draw (or open) the machine you want as M₂.
2. On the tool's page, press **Save Current as M₂**.
3. Open or draw M₁ on the canvas, and run the page.

**Restore M₂ to Canvas** brings the saved M₂ back.

To compare two machines you have open, the **Compare** tab under the canvas is quicker. It
needs no M₂. For finite automata it finds the shortest word they disagree on, or proves there is
none. For every other type it checks short words, so finding no difference is not a proof.

## The lexer generator

**A tokenizer from patterns** takes the constructions above to their practical end. Each rule
is a token name and a pattern:

```text
NUMBER   \d+(\.\d+)?
IDENT    [A-Za-z_]\w*
STRING   "([^"\\]|\\.)*"
skip WS  \s+
```

The patterns are compiled together, by Thompson's construction and the subset
construction, into one DFA whose accepting states name a token, and then minimised.
The tokenizer takes the longest match, and when two rules match the same text, the one
listed first wins. A rule prefixed with `skip` is matched and dropped.

- **Try it** tokenises text as you type.
- The two most common lexer bugs are caught as you write the rules. A rule that matches
  the empty string is refused, since it would produce empty tokens forever. A rule that
  can never win, because an earlier one always matches first, is named in a warning
  along with the rules that shadow it (an `IDENT` listed above the keywords, say).
- Anchors, lazy quantifiers, backreferences and lookaround are refused, each with the
  reason it has no meaning in a lexer.
- **Generated code** is the same tokenizer in JavaScript, Python or C. It is the same
  program the page runs, and the tests check that all three produce the same tokens.
- **Load DFA onto canvas** opens the DFA in a new tab, so the machine you were working
  on is left alone.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/algorithms-lexer-dark.webp">
  <img src="media/algorithms-lexer-light.webp" alt="The lexer generator: rules at the top, a line of code split into tokens, and the DFA they compile to">
</picture>

## Grammars

Constructions on context-free grammars (CNF, GNF, CYK, LL(1), grammar ↔ PDA) live in
the [grammar workbench](grammar.md).
