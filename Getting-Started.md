# Getting started

## Command line

```bash
pipx install kirundi_text
kirundi-text num 1500        # igihumbi n'amajana atanu
```

If you do not have pipx yet:

| System | Install pipx |
|---|---|
| Windows | `py -m pip install --user pipx` then `py -m pipx ensurepath` |
| macOS | `brew install pipx` then `pipx ensurepath` |
| Ubuntu, Debian, Linux Mint | `sudo apt install pipx` then `pipx ensurepath` |

Close and reopen the terminal after `ensurepath`.

Commands: `num`, `words`, `ordinal`, `money`, `date`, `month`, `norm`, `fold`, `tokens`, `expand`, `interactive`.

## Python

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install kirundi_text
```

On Debian, Ubuntu and Linux Mint, `pip install` outside a virtual environment can stop with `externally-managed-environment`. That is the system protecting its own Python. Use a virtual environment or pipx.

```python
from kirundi_text import to_words, from_words, ordinal_to_words, format_date

to_words(2026)                          # 'ibihumbi bibiri na mirongo ibiri na gatandatu'
from_words("igihumbi n'amajana atanu")  # 1500
ordinal_to_words(3)                     # 'ica gatatu'
format_date((2026, 12, 3), "itariki")   # 'Itariki 3 Kigarama 2026'
```

## Dart and Flutter

```bash
dart pub add kirundi_text
```

```dart
import 'package:kirundi_text/kirundi_text.dart';

toWords(1500);                       // igihumbi n'amajana atanu
formatDate(2026, 12, 3, style: 'itariki');  // Itariki 3 Kigarama 2026
```

## JavaScript

```bash
npm install kirundi_text
```

```js
import { toWords, fromWords } from "kirundi_text";

toWords(1500);                        // "igihumbi n'amajana atanu"
fromWords("mirongo ibiri n'icenda");   // 29
```

## Next

- [Examples](Examples) for common tasks
- [Number grammar](Number-Grammar) for the rules behind the output
