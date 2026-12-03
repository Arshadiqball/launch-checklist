# launch-checklist

People launching a page or a campaign.

Every required check is marked done.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/launch-checklist
```

Manual:

```bash
cp -r skills/launch-checklist ~/.claude/skills/launch-checklist
```

## Command

```bash
python skills/launch-checklist/scripts/check.py check skills/launch-checklist/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
