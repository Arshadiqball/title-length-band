---
name: title-length-band
description: "The title is 4 to 12 words. Use when writing this value."
license: MIT
---

# Title length

The title is 4 to 12 words.

This is for People writing a title that fits the field. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Stay inside the band.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "text": "Check the invoice total"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the value.

Ask: Ship it, or change it?
