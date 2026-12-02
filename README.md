# cover-letter-proof

People writing a cover letter from a resume they already have.

Every number in the letter is already in the resume notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/cover-letter-proof
```

Manual:

```bash
cp -r skills/cover-letter-proof ~/.claude/skills/cover-letter-proof
```

## Command

```bash
python skills/cover-letter-proof/scripts/check.py check skills/cover-letter-proof/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
