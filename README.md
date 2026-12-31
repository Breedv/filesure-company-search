# FileSure Company Search

A fuzzy search page over 600 fictional Indian companies, built for the FileSure hiring project.

## Live Demo

🔗 **[Open the search page](https://breedv.github.io/filesure-company-search/)**

## Features

- **Fuzzy search** — finds companies even with typos (powered by Fuse.js)
- **Multi-field search** — searches across company name, old/former name, and CIN
- **Filters** — filter by state (10 states) and status (Active, Strike Off, Amalgamated, Under Liquidation)
- **Match highlighting** — shows exactly which part of the name matched
- **Responsive design** — works on mobile and desktop
- **Clear empty states** — tells users what to try when nothing matches
- **Keyboard shortcut** — press `/` to focus the search box

## Tech Stack

- **HTML/CSS/JS** — single static page, no build step
- **Fuse.js** — client-side fuzzy search library
- **GitHub Pages** — hosting
- **Inter** — typography (Google Fonts)

## Architecture

The 600 companies are embedded as JSON directly in the HTML file. At ~103 KB total, this loads instantly and needs no backend. Fuse.js handles fuzzy matching with configurable thresholds and weighted keys (name > old name > CIN).

## How it handles edge cases

| Input                                | Behaviour                                               |
| ------------------------------------ | ------------------------------------------------------- |
| Empty search box                     | Shows helpful prompt, try-chips for quick examples      |
| Misspelt name ("Kaveria" → Kaveriya) | Fuzzy match finds it                                    |
| Old/former name ("Everline Foods")   | Searches old_name field, shows "Formerly: ..."          |
| CIN number                           | Exact or partial match on company number                |
| Very long input                      | Search still works, no layout break                     |
| No results                           | Clear message with suggestions on what to try           |
| Filters only (no text)               | Shows all companies matching the filter, alphabetically |

## AI Chats

All AI conversations used to build this project are saved in the `ai-chats/` folder.
