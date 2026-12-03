---
name: launch-checklist
description: "The link, the price, and the contact check are done. Use when launching a page, a campaign, or an offer."
license: MIT
---

# Launch checklist

Every required check is marked done.

This is for People launching a page or a campaign. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Mark each required check done only after you did it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "checks": [
    {
      "id": "link",
      "done": true
    },
    {
      "id": "price",
      "done": true
    },
    {
      "id": "contact",
      "done": true
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the checks. Do not deploy from this note.

Ask: Ship it, or change it?
