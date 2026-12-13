# FAQ

## Why is there one package name for three languages?

`kirundi_text` is the same on PyPI, pub.dev and npm, so you search for one name. The command line tool installed by the Python package is `kirundi-text`. PyPI treats `kirundi_text` and `kirundi-text` as the same project.

## pip says `externally-managed-environment`

Debian, Ubuntu and Linux Mint protect their system Python. Install the command line with `pipx install kirundi_text`, or use a virtual environment for the library. Avoid `--break-system-packages`.

## Does the output match every speaker's usage?

The library produces one standard form per number and documents each choice on the [Number grammar](Number-Grammar) page. Where usage varies (for example `mirongo indwi` and `mirongo irindwi` for 70), the reader accepts both and the writer produces one. If your standard differs, see [Contributing](Contributing).

## What range of numbers is supported?

From -999,999,999,999 to 999,999,999,999.

## Do the three languages really behave the same?

They run the same test vectors (thousands of number cases plus decimals, fractions, ordinals, dates, money and text). The logic is written once in Python and ported by hand.

## Can it read a number out loud?

Not yet. It produces the words. Speech output is planned as a separate effort. The text tools (`expand_numbers`) prepare text for a speech engine.

## How do I report a wrong form?

Open an issue with the number or date, the output you got, and the form you expect: https://github.com/Blixy4/kirundi_text/issues

## Which Python versions work?

Python 3.8 and newer, with the standard library only.
