# Contributing

A wrong form or a missing rule is usually a small fix.

## Fix a form

1. Edit the table in `kirundi_text/nums.py` (the reference), then the matching table in `js/kirundi.mjs` and `dart/lib/kirundi_text.dart`.
2. Add a case to `tools/gen_vectors.py`. Expected words from a fluent speaker go in the golden lists, which are checked before the vectors are written.
3. Run `python tools/gen_vectors.py` to regenerate `vectors.json` for all three languages.
4. Run the tests:

```bash
python -m unittest discover -s tests
cd js && npm test
cd dart && dart pub get && dart analyze && dart test
```

## Open an issue

Useful details: the input, the output you got, and the form you expect. A sentence about where the form is used helps when usage varies by region.

## Principles

- Python is the reference. The other two are line-for-line ports.
- Every number must round-trip: `from_words(to_words(n)) == n`.
- One standard output form per number. The reader can be more forgiving than the writer.
- No dependencies.

## Releasing

All three packages share a version number. See `docs/development.md` in the repository.
