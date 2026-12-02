# runner-image-enum

People pinning a CI runner image instead of latest.

The runner is ubuntu-24.04 or ubuntu-22.04.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/runner-image-enum
```

Manual:

```bash
cp -r skills/runner-image-enum ~/.claude/skills/runner-image-enum
```

## Command

```bash
python skills/runner-image-enum/scripts/check.py check skills/runner-image-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
