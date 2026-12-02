---
name: cover-letter-proof
description: "Checks a cover letter against the resume notes. Use when drafting a cover letter or a job application blurb."
license: MIT
---

# Cover letter proof

Every number in the letter is already in the resume notes.

This is for People writing a cover letter from a resume they already have. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Editor role. Edited the weekly ops report for 4 years.",
  "anchor": "editor role",
  "fact": "weekly ops report",
  "draft": "I am applying for the editor role. I edited the weekly ops report for 4 years."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
