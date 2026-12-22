# Tree Tabs

**Your Chrome tabs as a tree, in the browser's side panel.**

Tree Tabs is a Chrome extension (a small add-on for the Chrome browser). Tabs you open from a page sit under that page, so you can see where each one came from, and fold, move or close related tabs together.

> **Status: in development, not published yet.** The plan is to offer it on the Chrome Web Store. There is nothing to download here yet. "Tree Tabs" is a working name and may change.
>
> This page introduces the project. The source code is private and isn't in this repository.

![A Chrome window with the Tree Tabs panel on the left: a trip-planning tree, a folded tree, a tab group and two pinned tabs](tree.png)

*The websites and tabs in these pictures are made-up examples.*

## Why

With many tabs open, a flat row of them stops telling you anything: titles shrink, and you can't tell which tab came from which. A tree keeps each topic in one place, with the tabs in the order you explored them.

## What it does

- **Nests tabs where they came from.** Open a link in a new tab and it appears under the page you opened it from.
- **Folds away what you're not using.** Click the arrow beside a tab to hide everything under it. A small number shows how many tabs are hidden.
- **Moves whole trees by dragging.** Drag a tab and everything under it comes along. Drop it onto another tab to put it underneath, or between two tabs to reorder.
- **Finds any tab.** Type in Tab search and the tree filters as you go, with each match kept in its place.
- **Closes a whole topic, and undoes it.** Close a tab with everything under it from its right-click menu. Undo brings the tabs back in their places.
- **Works with Chrome's own features.** Tab groups, pinned tabs, multiple selection, and light and dark mode.
- **Works from the keyboard.** Move around, switch, reorder and search without the mouse.
- **Remembers the tree.** It comes back after Chrome restarts, and when you reopen a closed window.

| Drag to nest | Fold a tree |
|---|---|
| ![A tab being dragged onto another tab, to go underneath it](drag.png) | ![Folded trees showing how many tabs each one hides](folding.png) |
| **Tab search** | **Dark mode** |
| ![Tab search with the matching tabs kept in their branches](search.png) | ![The panel in dark mode](dark.png) |

## Privacy

**Tree Tabs sends nothing to the developer or to anyone else.** It has no accounts, no servers, no analytics and no ads.

- **What it reads:** the title, address and icon of each open tab, and which tab it was opened from. Chrome describes this access as "Read your browsing history". It doesn't read the contents of web pages.
- **What it keeps:** tab addresses, their arrangement and tab group names, on your own computer, so the tree can be rebuilt after a restart.
- **Settings:** if you use Chrome's sync, Chrome copies the extension's settings, such as colors, to your Google Account. Nothing about your tabs is included.
- **Incognito windows:** it works there only if you allow it, and it saves nothing about those tabs to your computer. The one exception is a tab you choose to add to Chrome's reading list.

A full privacy policy will be published with the extension.

## Questions

**Can I try it?** Not yet. A link will go here when it's on the Chrome Web Store.

**Which browsers will it work in?** Google Chrome 116 or newer, on Windows, Mac and Linux.

**Is it open source?** No.

**Does it replace Chrome's own tabs?** No. Chrome doesn't let extensions hide its tab strip, so the tree sits beside the page and your usual tabs stay where they are.

## Who makes it

Tree Tabs is an independent project by one developer. Much of the code and documentation is written with Claude Code, an AI coding tool made by Anthropic, under the developer's direction.

---

Copyright © 2026 johnjp15. All rights reserved.

Tree Tabs is not made by or affiliated with Google. Google Chrome is a trademark of Google LLC.
