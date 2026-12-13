# Examples

All examples are Python. Dart and JavaScript have the same functions in camelCase (`toWords`, `fromWords`, ...).

## Write a number in words

```python
from kirundi_text import to_words

to_words(1500)    # "igihumbi n'amajana atanu"
to_words(2026)    # 'ibihumbi bibiri na mirongo ibiri na gatandatu'
to_words(-6)      # 'haze gatandatu'
```

## Count a noun (noun class agreement)

Kirundi numbers agree with the thing counted. Pass the class number.

```python
to_words(21, cls=2)    # "mirongo ibiri n'umwe"   (abantu mirongo ibiri n'umwe)
```

See [Number grammar](Number-Grammar) for the class table.

## Read words back into a number

```python
from kirundi_text import from_words

from_words("igihumbi n'amajana atanu")   # 1500
```

The reader is forgiving: any case, `na` or `n'`, curly apostrophes, and words joined without a space.

## Decimals, fractions, ordinals

```python
from kirundi_text import decimal_to_words, fraction_to_words, ordinal_to_words

decimal_to_words("1.05")      # "rimwe n'ivyijana bitanu"
fraction_to_words("13/454")   # "cumi na bitatu vy'amajana ane na mirongo itanu na bine"
ordinal_to_words(3)           # 'ica gatatu'
```

## Dates

```python
from kirundi_text import format_date

format_date((2026, 12, 3), "itariki")   # 'Itariki 3 Kigarama 2026'
```

Styles are `long` (with weekday), `short` and `itariki`, or pass your own pattern.

## Prepare text for search

```python
from kirundi_text import fold

fold("Éducation")   # 'education'
```

`fold` lowercases and removes accents and tone marks, so it works as a search key.

## Prepare text for speech or datasets (JavaScript)

```js
import { expandNumbers } from "kirundi_text";

expandNumbers("Nafashe 3 abantu");   // "Nafashe gatatu abantu"
```

A text-to-speech engine or a language model cannot read digits in Kirundi on its own, so expanding them first gives consistent text.

## On the command line

```bash
kirundi-text num 45.4          # mirongo ine na gatanu n'ibice bine
kirundi-text num -4/5          # haze bine vya gatanu
kirundi-text words "ibihumbi amajana abiri n'itatu"   # 200030
```
