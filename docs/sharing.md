# Save, share and export

This guide covers where your work is kept, how to give a machine to someone, and how to move
machines between AutomataStudio and other tools.

Everything that leaves the app is under **Share** at the top right.

- [Where your work is kept](#where-your-work-is-kept)
- [Send a link](#send-a-link)
- [Save a file](#save-a-file)
- [A picture](#a-picture)
- [LaTeX, code and other formats](#latex-code-and-other-formats)
- [Opening machines](#opening-machines)

---

## Where your work is kept

**On the website**, every workspace is kept in your browser and saved as you work, every 15
seconds unless you change it in Settings. <kbd>Ctrl</kbd>+<kbd>S</kbd> saves at once. Nothing
is uploaded.

That means your work is on this device and in this browser only. Clearing the browser's data
for the site removes it, and a private window forgets it when it closes. **Download a file of
anything you want to be sure of.**

**In the desktop app**, workspaces are kept between sessions as well, and a workspace can have
a file on your computer that Save writes to.

## Send a link

**Share → Copy link** puts the whole workspace in the link itself: the machine, its layout,
its notes and its tests. Whoever opens it gets a copy, as you see it now.

- The link is not updated when you change the machine. Send a new one.
- Nothing is stored on a server, so there is nothing to delete and nothing to expire.
- A big machine makes a long link, and some chat apps cut long links short. Send a file
  instead.

For a small machine there is also a **Short link**, under **Code and other formats**. It
carries the machine without its layout.

## Save a file

**Share → Machine file** downloads an `.automaton` file with everything in it. It opens in
the app, the desktop app and the [command line](cli.md).

To keep a machine in Git, use **AutomASM** instead, under **Code and other formats**. It is
the machine as text, a line for each move, so two versions can be compared line by line. See
[AutomASM](automasm.md).

## A picture

**Share → Picture…** makes a PNG or an SVG.

| Option | Use it to |
| --- | --- |
| **Resolution** | make a PNG larger, up to 4×. An SVG is sharp at any size. |
| **Framing** | keep the whole machine, or only what is on screen |
| **Background** | make it transparent, or use the theme's colour or one of your own |
| **Include** | leave out notes, or dividers and regions |
| **Workspace data** | put the machine inside the picture |

With **Workspace data** on, the picture is also the machine: open it in AutomataStudio and
the machine comes back, ready to edit. Turn it off if you don't want to give the machine
away with its picture, such as the answer to an exercise.

For a printed page, switch to a light theme first.

## LaTeX, code and other formats

**Share → Code and other formats…** shows each one before you copy or download it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/sharing-formats-dark.webp">
  <img src="media/sharing-formats-light.webp" alt="The list of formats, with the TikZ version of a machine ready to copy">
</picture>

<sup>A machine as TikZ, ready to paste into a LaTeX document.</sup>

| You want | Choose |
| --- | --- |
| a figure in a paper | **TikZ / LaTeX** |
| a diagram drawn by another tool | **Graphviz DOT** |
| the transition table | **CSV** or **Markdown** |
| words the machine accepts and rejects | **Language samples** |
| the machine as a program | **JavaScript**, **Python**, **Java** or **C** |
| tests for that program | **Jest** or **pytest** |
| a statechart | **XState** or **SCXML** |
| one line for a chat or a forum | **Machine code** |

Some formats fit only some machines. The list leaves out the ones that don't fit yours.

## Opening machines

Press the folder at the top right, or drop a file on the window.

| File | From |
| --- | --- |
| `.automaton`, `.automasm`, `.json` | AutomataStudio |
| `.png`, `.svg` | a picture exported with its workspace data |
| `.jff` | JFLAP |
| `.scxml`, XState | statecharts |
| `.word` | a word to run, and not a machine |

<kbd>Ctrl</kbd>+<kbd>V</kbd> on the canvas opens a machine from the clipboard: the text of a
file, a link, or a machine code.

A JFLAP machine can behave a little differently here, because the two apps have different
rules in places. When something was changed on the way in, the app says what.

To write a machine by hand or from a script, see [the file format](file-format.md).
