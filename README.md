# Exam Cheat Sheets

Quick-reference notes for a practical software dev exam covering C#, SQL, JS, and HTML/CSS.

## Files

- [`csharp-cheatsheet.md`](./csharp-cheatsheet.md) — console apps, file I/O, classes, LINQ
- [`sql-cheatsheet.md`](./sql-cheatsheet.md) — SELECT, JOIN, GROUP BY, UPDATE, DELETE
- [`javascript-cheatsheet.md`](./javascript-cheatsheet.md) — DOM, events, forms
- [`html-css-cheatsheet.md`](./html-css-cheatsheet.md) — forms, tables, flexbox

## How to use on the exam

1. Push these to a GitHub repo.
2. Open the repo on github.com in a browser tab during the exam.
3. Use the **`t`** keyboard shortcut on GitHub to jump-search filenames, or `Ctrl+F` inside a file to find a specific pattern.
4. Each file has a "Quick reference" table at the bottom — scan that first.

## Exam-day reminders

**General**
- Read the whole task before writing any code.
- Make a checklist of every sub-requirement so nothing is missed at the end.
- Save / commit often.

**C#**
- Use `Encoding.UTF8` when reading/writing Hungarian text files.
- Use `CultureInfo.InvariantCulture` when parsing `"3.14"` style decimals.
- LINQ (`Where`, `OrderBy`, `Count`, `Average`) is faster to write than manual loops.
- Override `ToString()` on classes so `Console.WriteLine(obj)` looks nice.

**SQL**
- **Always** put a WHERE on `UPDATE` and `DELETE` — without it, you wipe the whole table.
- Aliases (`s.name`) make multi-table queries readable.
- `WHERE` filters rows, `HAVING` filters groups.
- Test SELECT version of a query first, then convert to UPDATE/DELETE if the row set looks right.

**JavaScript**
- Put `<script>` at the **end of `<body>`**, or wrap in `DOMContentLoaded`, otherwise `getElementById` returns `null`.
- On form submit handlers, `e.preventDefault()` or the page reloads.
- Use `===` not `==`.
- `parseInt(input.value)` — input values are always strings.

**HTML/CSS**
- Always set `<meta charset="UTF-8">` for Hungarian characters.
- `<label for="id">` should match the input's `id`.
- `box-sizing: border-box;` saves you from width math.
- Flexbox = the universal "I need to center / lay out / space these" tool.
