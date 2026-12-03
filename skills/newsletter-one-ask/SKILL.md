---
name: newsletter-one-ask
description: "One question, the issue name appears, and the letter stays under 90 words. Use when writing a newsletter close, a letter ask, or a one-click note."
license: MIT
---

# Newsletter one ask

One question. The named detail appears. The banned line is rejected.

This is for People sending a letter with a single action. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the detail you are allowed to mention. Write one question.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "detail": "April totals",
  "note": "April totals is out. Can you reply with the line that looks wrong?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note. Send it yourself.

Ask: Ship it, or change it?
