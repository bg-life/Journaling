# Spreadsheet Schema

The Morning Journal works with any spreadsheet: Google Sheets, Excel, or a plain CSV file. Start from [`morning-journal-template.csv`](morning-journal-template.csv), which is blank except for the header row.

## Tab: `Morning Journal`

| Column | Header | What goes in it |
|---|---|---|
| A | `Question` | One journaling question per row, in the order they should be asked |
| B | `Date` | The date the question was asked (empty means not asked yet) |
| C | `Answer` | The person's answer, saved verbatim |

Rules:

- The next question to ask is the first row whose `Date` cell is empty.
- One row per question. If the person adds more to an answer later the same day, append to the same `Answer` cell.
- Some setups label column B `Date Asked`. Either label works, as long as it is used consistently.

To load the starter bank, copy the questions from [`../prompts/questions.md`](../prompts/questions.md) into column A, one per row.

## Optional companion tab: `<YYYY> Vision`

If you also use [bg-life/Year-In-A-Story](https://github.com/bg-life/Year-In-A-Story), add a tab named for the year, for example `2027 Vision`, to hold the Vision layer of the year plan:

| Column | Header | What goes in it |
|---|---|---|
| A | `Area` | Finances, Relationships, Health and fitness, Athletic endeavors, Career, or Other areas |
| B | `What I want to achieve` | A bullet-note goal |
| C | `By when (quarter)` | Q1, Q2, Q3, Q4, or Ongoing |

Add a short section at the bottom for the "relative vision" summary. Keep the tab private to you; never share spreadsheet links in the public repository.

## Local alternative

If you prefer files over a spreadsheet, keep entries in a local `entries/` folder (gitignored), for example `entries/morning-journal.csv` with the same three columns.
