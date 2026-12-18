---
title: "Homer Skills"
subtitle: "A Directory of 24 Skills for AI Agents from the Homer Development Kit"
description: "Free skills that teach AI agents to build accessible Windows programs, documents, books, databases, installers and spoken tutorials for screen reader users, each ready to download for Claude, ChatGPT, Codex, Copilot, Gemini, Grok and other agents."
author: "Jamal Mazrui"
lang: en-US
license: "CC BY-SA 4.0"
license_url: "https://creativecommons.org/licenses/by-sa/4.0/"
keywords:
  - accessibility
  - agent skills
  - AI agents
  - screen readers
  - SKILL.md
---

24 skills that teach an AI agent how Homer work is done, in 3 groups, each ready to download.

## Contents {#contents}

- [Introduction](#introduction)
- [By the Numbers](#by-the-numbers)
- [Getting the Skills](#getting-the-skills)
- [Building Apps](#g-building-apps)
    - [homer-build-release](#homer-build-release)
    - [homer-code](#homer-code)
    - [homer-elevate](#homer-elevate)
    - [homer-gui-test](#homer-gui-test)
    - [homer-installer](#homer-installer)
    - [homer-launch-dialog](#homer-launch-dialog)
    - [homer-migrate](#homer-migrate)
    - [homer-new-app](#homer-new-app)
    - [homer-screen-reader](#homer-screen-reader)
    - [homer-ui](#homer-ui)
- [Data and Directories](#g-data-and-directories)
    - [blind-creators](#blind-creators)
    - [convention-database](#convention-database)
    - [homer-db](#homer-db)
    - [homer-library-source](#homer-library-source)
    - [homer-page](#homer-page)
    - [podcast-directory](#podcast-directory)
- [Documents, Books and Media](#g-documents-books-and-media)
    - [app-help-guide](#app-help-guide)
    - [convention-walking-guide](#convention-walking-guide)
    - [homer-books](#homer-books)
    - [homer-convert](#homer-convert)
    - [homer-docs](#homer-docs)
    - [homer-quality](#homer-quality)
    - [homer-tutorial](#homer-tutorial)
    - [readable-text](#readable-text)
- [Appendix: Skills by Name](#appendix-skills-by-name)

## Introduction {#introduction}

A skill is a folder of instructions that an AI agent reads before it does one kind of work. Its file SKILL.md says what the skill is for and the steps to follow; notes and scripts may sit beside it. The agent reads only a skill's short description until a task calls for it, then reads the rest.

These skills come from the [Homer Development Kit][kit], the shared code and rules behind the Homer Tools: free Windows programs, documents, books and databases made for people who work by keyboard and screen reader. Each skill holds what was learned the hard way about one kind of that work, so an agent does it the Homer way the first time. Some are useful well beyond the kit, such as making machine text readable, writing a help guide from a publisher's pages, or a walking guide to a convention hotel.

Every skill follows the open [Agent Skills standard][standard], so the same folder works in Claude, ChatGPT, Codex, GitHub Copilot, Gemini, Grok Build and many other agents. Skills are grouped by kind of work, under a heading at level 2 for each group, in alphabetical order. Each skill's name is a heading at level 3 and a link straight to its download. Under it come what it does, a link to its source, and what it holds, in alphabetical order. An appendix lists the skills again by name.

Every skill is free under the [MIT license][mit]. This page's own text is available under [CC BY-SA 4.0][cc-by-sa]. It is made from the skills themselves each time it is posted, so it always shows the kit's current set.

## By the Numbers {#by-the-numbers}

- 24 skills in 3 groups: Building Apps, 10; Data and Directories, 6; Documents, Books and Media, 8.
- 157 files in all; 9 of the skills carry scripts that do the work, and 15 carry reference notes to read first.
- The skill with the most files is [app-help-guide](#app-help-guide), with 18; the longest SKILL.md is [homer-tutorial](#homer-tutorial)'s, at 3,335 words.
- All 24 download as one zip of 1.3 MB.

## Getting the Skills {#getting-the-skills}

Each skill's heading downloads a zip that holds its folder. [One zip holds them all][all], a folder for each, ready to unzip into an agent's skills folder.

On Windows, the kit's installer, [HomerDev_setup.exe][setup], does this for every agent it finds: it links each skill into that agent's folder, so an updated kit updates them all at once.

Each agent takes a skill its own way, listed here in alphabetical order. In the folder names, `~` means your home folder, such as `C:\Users\YourName` on Windows.

- **ChatGPT**, in a workspace where skills are turned on: choose Skills, then Create, then Upload from your computer, and pick the skill's zip.
- **Claude**, on the web or desktop: open Customize, then Skills, press the plus button, choose Create skill, then Upload a skill, and pick the skill's zip. Code execution must be on in Settings, Capabilities. A skill added there also loads in Claude Code and the Office add-ins under the same account.
- **Claude Code**: add the whole kit as a plugin with `/plugin marketplace add JamalMazrui/HomerDev`, then `/plugin install homer-dev@homer-dev-kit`; or unzip skills into `~/.claude/skills`.
- **Codex**: unzip skills into `~/.agents/skills`, or into a project's `.agents/skills`.
- **GitHub Copilot**: unzip skills into `~/.copilot/skills` or `~/.agents/skills`, or into a project's `.github/skills`.
- **Gemini CLI and Antigravity**: unzip skills into `~/.agents/skills`.
- **Grok Build**: unzip skills into `~/.grok/skills` or `~/.agents/skills`.
- **Other agents**: most agents that follow the standard read `~/.agents/skills`. An installer that reads a site's skills index, such as `npx skills add`, can be given this page's address; the index is at [.well-known/agent-skills/index.json][index].

## Building Apps (10) {#g-building-apps}

Making, testing, installing and releasing Windows programs for keyboard and screen reader users.

### [homer-build-release][zip-homer-build-release] {#homer-build-release}

Run or troubleshoot build, tidy, push and release, with the checks inside them, and read their logs.

[Source page][src-homer-build-release]{: aria-label="Source page for homer-build-release"}

**Contents:** SKILL.md, 1 file in agents, 3 reference notes, and 2 scripts

**Download size:** 18 KB

### [homer-code][zip-homer-code] {#homer-code}

Write or review code in Camel Type with the kit's shared classes.

[Source page][src-homer-code]{: aria-label="Source page for homer-code"}

**Contents:** SKILL.md, 1 file in agents, and 10 reference notes

**Download size:** 36 KB

### [homer-elevate][zip-homer-elevate] {#homer-elevate}

Add or fix F11, Elevate Version, the update check.

[Source page][src-homer-elevate]{: aria-label="Source page for homer-elevate"}

**Contents:** SKILL.md and 1 file in agents

**Download size:** 3 KB

### [homer-gui-test][zip-homer-gui-test] {#homer-gui-test}

Test a running app the way a screen reader user meets it: uiCheck reads the accessibility tree, recordWalk records what the screen reader said for each step, whoOpens finds a stray open-with prompt's source.

[Source page][src-homer-gui-test]{: aria-label="Source page for homer-gui-test"}

**Contents:** SKILL.md and 1 file in agents

**Download size:** 5 KB

### [homer-installer][zip-homer-installer] {#homer-installer}

Write or fix an Inno Setup installer and its finish page.

[Source page][src-homer-installer]{: aria-label="Source page for homer-installer"}

**Contents:** SKILL.md, 1 file in agents, and 2 reference notes

**Download size:** 12 KB

### [homer-launch-dialog][zip-homer-launch-dialog] {#homer-launch-dialog}

Build or check the one dialog, command line and Results box of a launch app such as 2htm or BatCon.

[Source page][src-homer-launch-dialog]{: aria-label="Source page for homer-launch-dialog"}

**Contents:** SKILL.md, 1 file in agents, and 2 scripts

**Download size:** 5 KB

### [homer-migrate][zip-homer-migrate] {#homer-migrate}

Bring an existing app onto the kit, or audit one that has drifted.

[Source page][src-homer-migrate]{: aria-label="Source page for homer-migrate"}

**Contents:** SKILL.md, 1 file in agents, and 1 reference note

**Download size:** 4 KB

### [homer-new-app][zip-homer-new-app] {#homer-new-app}

Start a new app from the kit's templates.

[Source page][src-homer-new-app]{: aria-label="Source page for homer-new-app"}

**Contents:** SKILL.md and 1 file in agents

**Download size:** 4 KB

### [homer-screen-reader][zip-homer-screen-reader] {#homer-screen-reader}

Write or install JAWS scripts and NVDA add-ons.

[Source page][src-homer-screen-reader]{: aria-label="Source page for homer-screen-reader"}

**Contents:** SKILL.md, 1 file in agents, and 5 reference notes

**Download size:** 714 KB

### [homer-ui][zip-homer-ui] {#homer-ui}

Design dialogs, menus, keys and speech for screen reader users.

[Source page][src-homer-ui]{: aria-label="Source page for homer-ui"}

**Contents:** SKILL.md, 1 file in agents, and 2 reference notes

**Download size:** 16 KB

## Data and Directories (6) {#g-data-and-directories}

Databases and one-page directories that gather what is worth finding in one place.

### [blind-creators][zip-blind-creators] {#blind-creators}

Add, verify or remove a person or work in the Blind Authors, Developers, Presenters, Creators, Apps, Books or Skills directories, rebuild BlindCreations.db, or screen a newsletter issue for candidates.

[Source page][src-blind-creators]{: aria-label="Source page for blind-creators"}

**Contents:** SKILL.md, 1 file in agents, 4 reference notes, and 11 scripts

**Download size:** 61 KB

### [convention-database][zip-convention-database] {#convention-database}

Build a DbDo database of any organization's convention or conference from its agenda: sessions, rooms, speakers and sponsors, linked.

[Source page][src-convention-database]{: aria-label="Source page for convention-database"}

**Contents:** SKILL.md, 1 file in agents, and 15 templates

**Download size:** 25 KB

### [homer-db][zip-homer-db] {#homer-db}

Design or check a SQLite database the way DbDo opens it.

[Source page][src-homer-db]{: aria-label="Source page for homer-db"}

**Contents:** SKILL.md, 1 file in agents, 2 reference notes, and 3 scripts

**Download size:** 27 KB

### [homer-library-source][zip-homer-library-source] {#homer-library-source}

Add a book library, such as Apple Books, to bookFido, or a source to any harvester.

[Source page][src-homer-library-source]{: aria-label="Source page for homer-library-source"}

**Contents:** SKILL.md and 1 file in agents

**Download size:** 4 KB

### [homer-page][zip-homer-page] {#homer-page}

Publish a document as an accessible GitHub Page.

[Source page][src-homer-page]{: aria-label="Source page for homer-page"}

**Contents:** SKILL.md, 1 file in agents, 3 reference notes, and 2 templates

**Download size:** 12 KB

### [podcast-directory][zip-podcast-directory] {#podcast-directory}

Build a screen-reader-friendly directory of a podcast from its RSS feed.

[Source page][src-podcast-directory]{: aria-label="Source page for podcast-directory"}

**Contents:** SKILL.md, 1 file in agents, and 4 scripts

**Download size:** 18 KB

## Documents, Books and Media (8) {#g-documents-books-and-media}

Writing, converting and checking documents, books, guides and spoken tutorials.

### [app-help-guide][zip-app-help-guide] {#app-help-guide}

Build a screen-reader-friendly help guide for a product from the publisher's own help pages.

[Source page][src-app-help-guide]{: aria-label="Source page for app-help-guide"}

**Contents:** SKILL.md, 1 file in agents, 3 reference notes, and 13 scripts

**Download size:** 300 KB

### [convention-walking-guide][zip-convention-walking-guide] {#convention-walking-guide}

Research and write a convention walking guide for blind white cane and guide dog users, organized by the tasks a traveler sets out to do, with a separate organizer worksheet; two 2026 Virginia conventions are its worked examples.

[Source page][src-convention-walking-guide]{: aria-label="Source page for convention-walking-guide"}

**Contents:** SKILL.md, 1 file in agents, 1 asset, and 8 reference notes

**Download size:** 39 KB

### [homer-books][zip-homer-books] {#homer-books}

Build, audit and publish Kindle books with the kit's book tools.

[Source page][src-homer-books]{: aria-label="Source page for homer-books"}

**Contents:** SKILL.md and 1 file in agents

**Download size:** 2 KB

### [homer-convert][zip-homer-convert] {#homer-convert}

Convert between any two types through the kit's one Conversion: documents, tables, media and records such as contact cards and calendars.

[Source page][src-homer-convert]{: aria-label="Source page for homer-convert"}

**Contents:** SKILL.md, 1 file in agents, 1 reference note, and 2 scripts

**Download size:** 8 KB

### [homer-docs][zip-homer-docs] {#homer-docs}

Write or review an app's documents at a ninth-grade reading level.

[Source page][src-homer-docs]{: aria-label="Source page for homer-docs"}

**Contents:** SKILL.md, 1 file in agents, 1 reference note, and 2 scripts

**Download size:** 8 KB

### [homer-quality][zip-homer-quality] {#homer-quality}

Check any document for accessibility and quality by extCheck's rules and the kit's finishing checks, and say what to fix.

[Source page][src-homer-quality]{: aria-label="Source page for homer-quality"}

**Contents:** SKILL.md, 1 file in agents, and 2 scripts

**Download size:** 5 KB

### [homer-tutorial][zip-homer-tutorial] {#homer-tutorial}

Write or check the spoken walkthroughs, where a host works and a screen reader answers.

[Source page][src-homer-tutorial]{: aria-label="Source page for homer-tutorial"}

**Contents:** SKILL.md, 1 file in agents, and 1 reference note

**Download size:** 36 KB

### [readable-text][zip-readable-text] {#readable-text}

Edit machine text -- captions, transcripts, OCR output, hard-wrapped or escaped text -- into readable, faithful prose, marking doubt rather than guessing and saying where the words came from.

[Source page][src-readable-text]{: aria-label="Source page for readable-text"}

**Contents:** SKILL.md, 1 file in agents, and 2 reference notes

**Download size:** 8 KB

## Appendix: Skills by Name {#appendix-skills-by-name}

- [app-help-guide](#app-help-guide): Build a screen-reader-friendly help guide for a product from the publisher's own help pages.
- [blind-creators](#blind-creators): Add, verify or remove a person or work in the Blind Authors, Developers, Presenters, Creators, Apps, Books or Skills directories, rebuild BlindCreations.db, or screen a newsletter issue for candidates.
- [convention-database](#convention-database): Build a DbDo database of any organization's convention or conference from its agenda: sessions, rooms, speakers and sponsors, linked.
- [convention-walking-guide](#convention-walking-guide): Research and write a convention walking guide for blind white cane and guide dog users, organized by the tasks a traveler sets out to do, with a separate organizer worksheet; two 2026 Virginia conventions are its worked examples.
- [homer-books](#homer-books): Build, audit and publish Kindle books with the kit's book tools.
- [homer-build-release](#homer-build-release): Run or troubleshoot build, tidy, push and release, with the checks inside them, and read their logs.
- [homer-code](#homer-code): Write or review code in Camel Type with the kit's shared classes.
- [homer-convert](#homer-convert): Convert between any two types through the kit's one Conversion: documents, tables, media and records such as contact cards and calendars.
- [homer-db](#homer-db): Design or check a SQLite database the way DbDo opens it.
- [homer-docs](#homer-docs): Write or review an app's documents at a ninth-grade reading level.
- [homer-elevate](#homer-elevate): Add or fix F11, Elevate Version, the update check.
- [homer-gui-test](#homer-gui-test): Test a running app the way a screen reader user meets it: uiCheck reads the accessibility tree, recordWalk records what the screen reader said for each step, whoOpens finds a stray open-with prompt's source.
- [homer-installer](#homer-installer): Write or fix an Inno Setup installer and its finish page.
- [homer-launch-dialog](#homer-launch-dialog): Build or check the one dialog, command line and Results box of a launch app such as 2htm or BatCon.
- [homer-library-source](#homer-library-source): Add a book library, such as Apple Books, to bookFido, or a source to any harvester.
- [homer-migrate](#homer-migrate): Bring an existing app onto the kit, or audit one that has drifted.
- [homer-new-app](#homer-new-app): Start a new app from the kit's templates.
- [homer-page](#homer-page): Publish a document as an accessible GitHub Page.
- [homer-quality](#homer-quality): Check any document for accessibility and quality by extCheck's rules and the kit's finishing checks, and say what to fix.
- [homer-screen-reader](#homer-screen-reader): Write or install JAWS scripts and NVDA add-ons.
- [homer-tutorial](#homer-tutorial): Write or check the spoken walkthroughs, where a host works and a screen reader answers.
- [homer-ui](#homer-ui): Design dialogs, menus, keys and speech for screen reader users.
- [podcast-directory](#podcast-directory): Build a screen-reader-friendly directory of a podcast from its RSS feed.
- [readable-text](#readable-text): Edit machine text -- captions, transcripts, OCR output, hard-wrapped or escaped text -- into readable, faithful prose, marking doubt rather than guessing and saying where the words came from.

<!-- Link definitions: kept here, so no address is read aloud in the text above. -->

[kit]: https://github.com/JamalMazrui/HomerDev
[standard]: https://agentskills.io/
[mit]: https://github.com/JamalMazrui/HomerDev/blob/main/License.md
[cc-by-sa]: https://creativecommons.org/licenses/by-sa/4.0/
[all]: skills/HomerSkills.zip
[setup]: https://github.com/JamalMazrui/HomerDev/releases/latest/download/HomerDev_setup.exe
[index]: .well-known/agent-skills/index.json
[zip-homer-build-release]: skills/homer-build-release.zip
[src-homer-build-release]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-build-release
[zip-homer-code]: skills/homer-code.zip
[src-homer-code]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-code
[zip-homer-elevate]: skills/homer-elevate.zip
[src-homer-elevate]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-elevate
[zip-homer-gui-test]: skills/homer-gui-test.zip
[src-homer-gui-test]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-gui-test
[zip-homer-installer]: skills/homer-installer.zip
[src-homer-installer]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-installer
[zip-homer-launch-dialog]: skills/homer-launch-dialog.zip
[src-homer-launch-dialog]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-launch-dialog
[zip-homer-migrate]: skills/homer-migrate.zip
[src-homer-migrate]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-migrate
[zip-homer-new-app]: skills/homer-new-app.zip
[src-homer-new-app]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-new-app
[zip-homer-screen-reader]: skills/homer-screen-reader.zip
[src-homer-screen-reader]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-screen-reader
[zip-homer-ui]: skills/homer-ui.zip
[src-homer-ui]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-ui
[zip-blind-creators]: skills/blind-creators.zip
[src-blind-creators]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/blind-creators
[zip-convention-database]: skills/convention-database.zip
[src-convention-database]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/convention-database
[zip-homer-db]: skills/homer-db.zip
[src-homer-db]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-db
[zip-homer-library-source]: skills/homer-library-source.zip
[src-homer-library-source]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-library-source
[zip-homer-page]: skills/homer-page.zip
[src-homer-page]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-page
[zip-podcast-directory]: skills/podcast-directory.zip
[src-podcast-directory]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/podcast-directory
[zip-app-help-guide]: skills/app-help-guide.zip
[src-app-help-guide]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/app-help-guide
[zip-convention-walking-guide]: skills/convention-walking-guide.zip
[src-convention-walking-guide]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/convention-walking-guide
[zip-homer-books]: skills/homer-books.zip
[src-homer-books]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-books
[zip-homer-convert]: skills/homer-convert.zip
[src-homer-convert]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-convert
[zip-homer-docs]: skills/homer-docs.zip
[src-homer-docs]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-docs
[zip-homer-quality]: skills/homer-quality.zip
[src-homer-quality]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-quality
[zip-homer-tutorial]: skills/homer-tutorial.zip
[src-homer-tutorial]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/homer-tutorial
[zip-readable-text]: skills/readable-text.zip
[src-readable-text]: https://github.com/JamalMazrui/HomerDev/tree/main/.claude/skills/readable-text
