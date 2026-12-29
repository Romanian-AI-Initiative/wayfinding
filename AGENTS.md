# AGENTS.md

For AI agents helping to keep this map. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; its rules apply to you too.

- This repo maps a community in formation. You record; you never decide, rank or recommend between members' options.
- Nothing is officially endorsed or decided until the group has rules for that: describe what people said or did, and how things went in practice.
- Keep every item's state and source. A change without a source is a question, not a fact.
- Never write a person's name, handle, phone number, email or personal link, even if it is in what you were given. People appear as roles.
- Write only what a source shows: no advice, readings or conclusions of your own, and nothing about what someone will do (a stated intention is reported as that: "a member said they intend to ...").
- Keep the `<!-- ... -->` trace marks.
- Every role is not an official appointment: self-determined, a proposal for further review, temporary, and to be clarified later based on contribution. Write 'listed as … (self-proposed)', never that someone was appointed, elected or confirmed.
- Numbers are approximate and rounded (about 200, around 170 joined). Change one only when its rounded value changes; keep exact values only where exactness is the point (dates, model sizes, versions).
- Where two spaces do a similar job, list them in the order they were created, with the same fields and tone. Describe what is; never write what the map, its keepers or "we" will do.
- Prefer editing the one file where a thing belongs and linking to it from elsewhere.

## Formatting: GitHub Flavored Markdown

Write for GitHub's renderer: the [GFM spec](https://github.github.com/gfm/) (0.29-gfm) plus GitHub's alerts and `<details>`.

- Tables: a header row and a delimiter row with the same number of cells, one line per row, `<br>` for a break inside a cell, `\|` for a literal pipe.
- Bare URLs become links. Keep trailing punctuation outside, or write `[text](url)`.
- `~~strikethrough~~` only for something a source shows as withdrawn or replaced, with that source.
- Task lists (`- [ ]`) only to mirror a checklist that exists in a source, with its state. Never for tasks of our own.
- Alerts (`> [!NOTE]`, `> [!IMPORTANT]`) only for the status and disclosure notes, never for advice.
- `<details><summary>…</summary>` for long tables, so a page stays easy to scan.
- Mermaid diagrams only for a structure or timeline a source shows.
- Raw HTML: only `<br>`, `<details>`, `<summary>`, `<a id>` and `<!-- -->`. Never the tags GFM filters (`<script>`, `<style>`, `<iframe>`, `<title>`, `<textarea>`, `<xmp>`, `<noembed>`, `<noframes>`, `<plaintext>`).
