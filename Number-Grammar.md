# Number grammar

A short guide. The full rules, with every convention the library chooses, are in [docs/grammar.md](https://github.com/Blixy4/kirundi_text/blob/main/docs/grammar.md).

## Counting forms

| n | word | n | word |
|---|---|---|---|
| 0 | ubusa | 6 | gatandatu |
| 1 | rimwe | 7 | indwi |
| 2 | kabiri | 8 | umunani |
| 3 | gatatu | 9 | icenda |
| 4 | kane | 10 | icumi |
| 5 | gatanu | | |

## Bigger numbers

| Range | Rule | Example |
|---|---|---|
| 11 to 19 | `cumi` + join + unit | 11 `cumi na rimwe` |
| 20 to 90 | `mirongo` + tens digit | 21 `mirongo ibiri na rimwe` |
| 100 | `ijana` | 101 `ijana na rimwe` |
| 200 to 900 | `amajana` + digit | 250 `amajana abiri na mirongo itanu` |
| 1,000 | `igihumbi` | 1,500 `igihumbi n'amajana atanu` |
| 2,000 and up | `ibihumbi` + class 8 number | 2,000 `ibihumbi bibiri` |
| millions | `miliyoni` | 2,000,000 `miliyoni zibiri` |
| billions | `miliyari` | 3,000,000,000 `miliyari zitatu` |

Parts are joined with `na`, which becomes `n'` before a vowel.

## Noun class agreement

The number after a noun takes the noun's class: `abantu batatu` (people), `ibintu bitatu` (things), `inzu zitatu` (houses). In the library: `to_words(3, cls=2)` gives `batatu`.

| Class | Example noun | Forms of 2, 3 |
|---|---|---|
| 2 | abantu | babiri, batatu |
| 4 | imiti | ibiri, itatu |
| 6 | amajambo | abiri, atatu |
| 8 | ibitabo | bibiri, bitatu |
| 10 | inzu | zibiri, zitatu |
| 13 | utuntu | tubiri, tutatu |

Exactly one uses a singular class (`umwe`, `kimwe`, `imwe`, ...). Only the last unit agrees with the noun.

## Hundreds followed by tens

After plain hundreds the word `mirongo` is dropped and the tens digit keeps its agreeing form: 200,030 is `ibihumbi amajana abiri n'itatu`. Nine hundred becomes `cenda` in this form: 900,099 is `ibihumbi amajana cenda n'icenda n'icenda`. The rule exists so that numbers like 225,000 and 220,005 cannot be confused.

## Ordinals

`ica mbere` (first), `ica kabiri`, `ica gatatu`, then `ica` plus the counting number. Before a vowel `ica` becomes `ic'`: `ic'ijana` (100th), `ic'amajana abiri` (200th).

## Dates

Months: Nzero, Ruhuhuma, Ntwarante, Ndamukiza, Rusama, Ruheshi, Mukakaro, Myandagaro, Nyakanga, Gitugutu, Munyonyo, Kigarama.

Weekdays, Monday first: kuwa mbere, kuwa kabiri, kuwa gatatu, kuwa kane, kuwa gatanu, kuwa gatandatu, ku wamungu.
