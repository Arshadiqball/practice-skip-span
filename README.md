# practice-skip-span

Parents telling a coach which practices a child will miss.

The last missed practice is after the first, and both dates are in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/practice-skip-span
```

Manual:

```bash
cp -r skills/practice-skip-span ~/.claude/skills/practice-skip-span
```

## Command

```bash
python skills/practice-skip-span/scripts/check.py check skills/practice-skip-span/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
