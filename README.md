# title-length-band

People writing a title that fits the field.

The title is 4 to 12 words.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/title-length-band
```

Manual:

```bash
cp -r skills/title-length-band ~/.claude/skills/title-length-band
```

## Command

```bash
python skills/title-length-band/scripts/check.py check skills/title-length-band/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
