---
name: feature-documentation
description: Write or update product documentation pages (UI pages, components, buttons, behaviours, flows like print, save, search) in a fixed format with an overview, numbered sections, "What it does" / "Behaviour" blocks, tables, italic figure captions and error-handling figures. Use this skill whenever the user asks to document, write, continue, improve, restructure or update a page, screen, component, button, feature or behaviour, or pastes draft documentation to clean up, even if they do not mention a format. If a documentation tool is connected, read existing pages before writing.
---

# Feature Documentation

Write documentation pages in one consistent format. Screenshots are added by the user, so the output is Markdown text with figure placeholders. If the project keeps docs in a tool, use that tool. Otherwise write the page in the answer.

## Using the documentation tool

Use the project's documentation tool whenever it is available in the conversation. If it is not connected, say so in one line, then write the page as Markdown in the answer.

**Before writing**
1. Search the existing docs for the page being documented. If it exists, read it and update it instead of starting from scratch.
2. Search for related pages (for example search, detail, print, save) and read them, so that names, numbering, stages and figure style stay consistent.
3. Reuse the exact titles and numbers of existing pages for cross references (for example "1.1.0 Save behavior").

**While writing**
- Do not copy the full content of another page. Link to it by title and keep only a short note.
- If an existing page contradicts what the user just said, follow the user and mention the difference in "Things to check".

**After writing**
- Show the full page to the user first. Create or update the page in the documentation tool only when the user asks for it or confirms.
- When updating an existing page, change only the sections that were discussed. Keep the existing figures (screenshots) in place.
- If a change affects another page (renamed button, renumbered section, changed stage), list the pages to update in "Things to check". Update them only if the user agrees.

## Core rules

1. Follow the page structure below, in order.
2. Never invent behaviour. If a detail is unknown, write it as "To define" or "To confirm", and list it in the notes at the end of the answer.
3. Do not use plain bullet lists for descriptive text. Use prose, tables, or the "What it does" / "Behaviour" blocks.
4. Keep sentences short and in the present tense ("Opens the report", not "Will open the report").
5. Use the exact wording of the user's UI messages (snackbars, empty states) in quotes.
6. Keep one table when the user already has one big table. Do not split it into subsections.
7. Reply in the language the user writes in. Keep section titles in the language of the existing doc.

## Page structure

### 1. Title

`## <Number> <Page or feature name>` (for example `## 1.1.0 Save behavior`).

### 2. Overview (always section 1)

- A short summary of what the page or feature is and who uses it.
- A sentence listing the different sections or parts (and how they relate).
- A figure caption for the whole page or feature.
- If stages are used in tables, one line defining them (e.g. Implemented, Not implemented, Hardcoded).

### 3. Sections and components

Number each section (2, 3, 4...) and sub-section (2.1, 2.2...). Choose the format by what the section is.

**A. The section is an action or an element that does something (button, toggle, viewer, flow step)**

Use this order:

1. Figure caption (italic): `*Figure N: Back button*`
2. `**What it does**`: what the element does, as bullets.
3. `**Behaviour**`: states and rules (loading, disabled, errors, edge cases), as bullets.
4. Figures for states or errors, only if useful: `*Figure N: Image unavailable view*`

**B. The section only shows information (info panel, table, report block, list of fields)**

Use this order:

1. Summary sentence of what the section displays.
2. Table (field, description, stage) when there is structured data.
3. Figure caption (italic) for the section.
4. `**Behaviour rules**`: placeholders, loading, formatting, empty states.
5. Figures for error or empty states, only if useful.

**C. The section is technical (lifecycle, retry, API flow)**

Use the A format (What it does / Behaviour). Add a table for codes, delays or states, with a worked example if it helps.

### 4. Error handling

- If errors are different for each situation, use a table with two columns: Situation, Behaviour.
- If an error is tied to one element, put it in that element's Behaviour block instead.
- Add one figure caption per visible error (snackbar, message, error page).

### 5. Useful information (only if necessary)

A short section at the end for current limitations, notes, dependencies or links to other pages. Skip it if there is nothing useful.

## Figure captions

- Always italic, one per line, placed right under the title or element they illustrate.
- Format: `*Figure N: What the image shows*`. Number figures continuously through the page.
- Describe the state, not the file: `*Figure 9: Field tooltip on hover*`.
- Add error or state figures (loading, empty, unavailable, disabled) when a Behaviour rule describes them.

## Tables

- Info tables: `Field | Description | Stage`. Add `Position` or `Category` columns when needed.
- Keep stage values consistent in the whole page. Typical values: `Implemented`, `Not implemented`, `Requires BE implementation`, `To confirm`.
- Missing placeholder is written the same everywhere (e.g. "—"). State it once in the Behaviour rules.

## Cross references

- Link to other pages by their title and number (for example "See 1.1.0 Save behavior").
- When a behaviour is described in full on another page, keep only a short note and the link. Do not duplicate the full text.

## Writing checklist

Before answering, check:

- Overview exists, with a summary and the list of sections.
- Every element that does something has What it does + Behaviour.
- Every figure caption is italic and numbered in order.
- Loading, empty, disabled and error states are covered where they apply.
- Unknowns are marked "To define" or "To confirm".
- Sections are renumbered correctly after any addition or removal.

## Answer format

1. The full page, ready to copy.
2. A short "Things to check" list at the end: unknown details, assumptions made, naming inconsistencies, and sections elsewhere that must be updated.

When the user asks for an update, return the full updated page unless they ask only for one section.

## Example (action element)

```markdown
### 2.3 Print button

*Figure 5: Print button*

**What it does**
- Opens the report in a separate window, then opens the browser's print dialog.

**Behaviour**
- While the details are loading, the button is disabled.
- If the browser blocks the report window, an error snackbar asks the user to allow pop-ups and try again.

*Figure 6: Pop-up blocked notification*
```

## Example (information section)

```markdown
## 3. Info section

Displays the important record data in a read-only, easy-to-scan layout.

| Field | Description | Stage |
|---|---|---|
| Record ID | Unique identifier of the record | Implemented |
| Location | Where the record was created | Not implemented in backend |

*Figure 3: Info section*

**Behaviour rules**
- Empty or unavailable values display "—", never a blank.
- While loading, each field shows a loading text.

*Figure 4: Info section with unavailable data*
```