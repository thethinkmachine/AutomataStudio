# Make it yours

This guide covers how to arrange the app and change how it looks and behaves. Nothing here
changes what a machine means, except where it says so.

**Settings** is in the **⋯** menu at the top right. Changes wait until you press **Apply
Settings**, and **Discard** drops them.

- [Arranging the window](#arranging-the-window)
- [Themes](#themes)
- [Shortcuts](#shortcuts)
- [The diagram](#the-diagram)
- [The Source editor](#the-source-editor)
- [Symbols and rules](#symbols-and-rules)
- [Taking your settings with you](#taking-your-settings-with-you)

---

## Arranging the window

- **Move a tab.** Drag it to the left, right or bottom panel.
- **Float a section.** Drag it out by its header, and it becomes a window over the canvas.
- **Fold a panel away.** Unpin it, and it opens when you point at the edge.
- **Resize a panel** by its edge.
- **Focus**, in the bar at the bottom of the canvas, hides everything but the machine.
- **Diagram, Table and Source**, at the top of the canvas, are three views of one machine. The
  button before them puts two side by side.

The layout is remembered in this browser.

## Themes

There are 35 themes, light and dark. Pick one from **Theme** in the **⋯** menu. The colours
of the diagram and of the pictures you export follow it.

## Shortcuts

Press <kbd>K</kbd> on the canvas to see every shortcut, or press
<kbd>Ctrl</kbd>+<kbd>K</kbd> to find a command by name.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/settings-shortcuts-dark.webp">
  <img src="media/settings-shortcuts-light.webp" alt="The Shortcuts settings, with the keys for running a machine and a Change button beside each">
</picture>

In **Settings → Shortcuts**, press **Change** beside a command and then the keys you want. If
something else already has them, the app says so. You can start from the keys of
**VS Code** or **Notepad++**.

A browser keeps a few keys for itself, such as <kbd>Ctrl</kbd>+<kbd>T</kbd> and
<kbd>Ctrl</kbd>+<kbd>W</kbd>. On the website, use <kbd>Alt</kbd> in their place. The desktop
app can use both.

## The diagram

The gear in the canvas's bar has the settings you will change most: how a move is labelled,
whether states snap to the grid, and how **Auto-layout** arranges them.

| In Settings | You can change |
| --- | --- |
| **Editing** | the names new states get, the grid, and what the scroll wheel does |
| **Diagram** | the size of a state, and how moves are labelled. *Beginner-friendly* labels say each part in words. |
| **Layout** | layered or circular, the space between states, and how arrows keep clear of each other |
| **Performance** | what is simplified on a crowded or very large machine, so that it stays clear and smooth |

## The Source editor

**Settings → Editor** changes the text view alone: its font, spacing, caret and colours, when
suggestions appear, and snippets of your own. The sample beside the settings shows each change
before you apply it. Vim keys are here too.

## Symbols and rules

Books don't all write things the same way, so match yours:

- **Notation** sets the symbols for the empty word, a blank cell, the bottom of a stack and
  the others.
- **Machine Types** sets rules that do change what a machine accepts, such as whether a
  pushdown automaton accepts by final state or by empty stack.
- **Simulation** sets how fast a run plays and how many steps it may take before the app
  stops it.

Settings marked *This workspace* belong to the machine, are saved with it, and are the same
for whoever opens it. The rest are yours alone.

## Taking your settings with you

Settings are kept on this device. **Export Profile**, at the bottom of the Settings window,
saves them to a file, and **Import Profile** reads one on another computer. It is also a quick
way to give a whole class the same setup.

Your StateMate key is never in that file.
