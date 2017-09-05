Welcome to the phpstrictcasting wiki!



|                    | PHP 7 |   | Python 3 | Javascript |
| ------------------ | ----- | - | -------- | ---------- |
| Casting to integer | `(int) $foobar` | `intval($foobar)` | `int(foobar)` | `parseInt(foobar)` |
| Resulting type     | `int` | `int` | `int` | `number`   |
| `"4"`      | `4` | `4` | `4` | `4` |
| `"4.0"`    | `4` | `4` | `ValueError` | `4` |
| `"4.5"`    | `4` | `4` | `ValueError` | `4` |
| `"4abc"`   | `4` | `4` | `ValueError` | `4` |
| `"abc4"`   | `0` | `0` | `ValueError` | `NaN` |
| `"nonsense"` | `0` | `0` | `ValueError` | `NaN` |
| `4` | `4` | `4` | `4` | `4` |
| `4.5` | `4` | `4` | `4` | `4` |
| `null`/`None`/`null` | `0` | `0` | `TypeError` | `NaN` |
| `undefined` | | | | `NaN` |
