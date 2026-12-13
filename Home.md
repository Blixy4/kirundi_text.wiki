# kirundi_text

Numbers, dates and text tools for **Kirundi** (Ikirundi), the language of Burundi.
One small library with identical behaviour in **Python**, **Dart** and **JavaScript**, plus a command line. No dependencies, MIT licensed.

```text
$ kirundi-text num 1500
igihumbi n'amajana atanu
$ kirundi-text num 200030
ibihumbi amajana abiri n'itatu
$ kirundi-text ordinal 100
ic'ijana
$ kirundi-text date 2026-12-03 --itariki
Itariki 3 Kigarama 2026
```

## Start here

| I want to... | Go to |
|---|---|
| Install it and run a first example | [Getting started](Getting-Started) |
| See what each function does | [Examples](Examples) |
| Understand the number rules | [Number grammar](Number-Grammar) |
| Answer common questions | [FAQ](FAQ) |
| Fix a form or add a feature | [Contributing](Contributing) |

## Install

| Language | Command |
|---|---|
| Python 3.8+ | `pip install kirundi_text` |
| Command line | `pipx install kirundi_text` |
| Dart / Flutter | `dart pub add kirundi_text` |
| JavaScript (Node 18+, browsers) | `npm install kirundi_text` |

## What it covers

- Numbers to words and back, from -999,999,999,999 to 999,999,999,999, with noun class agreement
- Decimals, fractions and ordinals
- Money amounts in words
- Dates with Kirundi month and weekday names
- Text tools for search and speech: normalize, fold, tokens, expand numbers

## Links

- Source: https://github.com/Blixy4/kirundi_text
- PyPI: https://pypi.org/project/kirundi-text/
- pub.dev: https://pub.dev/packages/kirundi_text
- npm: https://www.npmjs.com/package/kirundi_text
- Report a wrong form: https://github.com/Blixy4/kirundi_text/issues
