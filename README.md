# data-class

People labeling how sensitive a dataset is.

Every class is on the classification list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/data-class
```

Manual:

```bash
cp -r skills/data-class ~/.claude/skills/data-class
```

## Command

```bash
python skills/data-class/scripts/check.py check skills/data-class/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
