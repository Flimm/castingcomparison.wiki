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
| `"0x10"` | `0` | `0` | `ValueError` | `16` |
| `"010"` | `10` | `10` | `10` | `10` or `8` |



|   | PHP 7 | Python 3 | Javascript |
| - | ------| -------- | ---------- |
| Casting to boolean | `(bool) $foobar` | `bool(foobar)` | `Boolean(foobar)` |
| Resulting type | `bool` | `bool` | `boolean` |
| `""` | `false` | `False` | `false` |
| `"0"` | `false` | `True` | `true` |
| `"abc"` | `true` | `True` | `true` |
| `null`/`None`/`null` | `false` | `False` | `false` |
| `undefined` | | | `false` |
| `0` | `false` | `False` | `false` |
| `1` | `true` | `True` | `true` |