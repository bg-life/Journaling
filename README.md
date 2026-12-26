# Journaling: The Morning Journal

A daily journaling practice from **Brian Grasso (BG)**, shared with the BGLife community so that anyone can adopt it, and so that any AI agent can run it for a person.

Each morning, the person receives **one journaling question**. They answer in their own words, by text or voice, and the answer is saved next to the question and the date. Over time the journal becomes a record of how they think, what matters to them, and how they are changing.

This repository is platform-agnostic: you can follow the practice by hand, or hand it to Grok, Muse, Claude, ChatGPT, Cursor, or any other AI agent and ask it to be your Morning Journal companion.

Companion repository: [bg-life/Year-In-A-Story](https://github.com/bg-life/Year-In-A-Story), Brian's year-planning method.

## How it works

1. Keep a bank of journaling questions (see [`prompts/questions.md`](prompts/questions.md)). The shared bank currently has 45 questions: the original 20 starter prompts, plus 25 wife and marriage questions from Brian Grasso's December 22, 2026 "Journal Questions" email.
2. Each morning, at a time you choose (for example 6:30 AM local time), receive **one question that has not been asked yet**.
3. Answer in your own words, typed or spoken.
4. Save the question, the date, and your answer together, for example in a spreadsheet with the columns `Question`, `Date`, `Answer`.
5. When the bank runs low, refresh it with new questions.

## How it pairs with Year-in-a-Story

The Morning Journal is a daily reflection habit. Year-in-a-Story is the yearly planning rhythm: Vision, Identity, Core Values, Daily Behaviors, and the story itself, revisited each quarter. Many people keep both in one spreadsheet: a `Morning Journal` tab for daily entries and a `<YYYY> Vision` tab for the year plan. See [`templates/spreadsheet-schema.md`](templates/spreadsheet-schema.md).

## Repository layout

```
.
├── README.md                  This overview
├── AGENTS.md                  Bootstrap guide for any AI agent running the Morning Journal
├── prompts/
│   ├── questions.json         Starter question bank (machine-readable)
│   └── questions.md           Starter question bank (readable)
├── templates/
│   ├── morning-journal-template.csv   Blank sheet: Question,Date,Answer
│   └── spreadsheet-schema.md          How to lay out the spreadsheet
└── .gitignore                 Keeps personal entries in entries/ out of version control
```

## Quick start for people

1. Copy [`templates/morning-journal-template.csv`](templates/morning-journal-template.csv) into Google Sheets or Excel, or start a local `entries/` folder.
2. Put the starter questions from [`prompts/questions.md`](prompts/questions.md) into the `Question` column, one per row.
3. Each morning, answer the next question whose `Date` cell is empty, and write the date and your answer on that row.

## Quick start for AI agents

Give your agent access to this repository (clone it, upload the files, or paste the link if your agent can browse) and say something like:

> Read the README.md and AGENTS.md in https://github.com/bg-life/Journaling. Set up Brian Grasso's Morning Journal for me and ask me one new question every morning.

- **Grok, ChatGPT, Claude (chat):** attach or upload the repository files, or paste the contents of `AGENTS.md`, then send the prompt above. If your assistant supports scheduled tasks, ask it to send the daily question at your chosen time.
- **Claude Code, Cursor, and other coding agents:** clone the repository and open it. The agent will pick up `AGENTS.md` automatically in most tools.
- **Muse and other agent platforms:** add this repository or `AGENTS.md` to the agent's knowledge or instructions, then ask it to begin.

## Credits

Methodology and community created by **Brian Grasso**. This repository shares the Morning Journal practice with the BGLife community.

## License

No license has been chosen yet. Licensing will be decided by the maintainers and Brian Grasso.
