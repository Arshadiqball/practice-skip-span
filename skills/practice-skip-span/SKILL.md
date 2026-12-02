---
name: practice-skip-span
description: "Checks a coach note against the away dates. Use when writing a practice absence note."
license: MIT
---

# Practice absence

The last missed practice is after the first, and both dates are in the note.

This is for Parents telling a coach which practices a child will miss. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the start date, the end date, and the note that names both.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "start": "2026-10-02",
  "end": "2026-10-04",
  "note": "Cam will miss practice 2026-10-02 through 2026-10-04."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the two dates and the note. Do not send it.

Ask: Ship it, or change it?
