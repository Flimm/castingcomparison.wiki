Welcome to the phpstrictcasting wiki!



|                    | PHP 7 | Python 3 | Javascript |
| ------------------ | ----- | -------- | ---------- |
| Casting to integer | `(int) $eg_string`  | `int(eg_string)` | `parseInt(eg_string)` |
| Resulting type     | `int` | `int`    | `number`   |
| `"4"`      | `4` | `4` | `4` |
| `"4.0"`    | `4` | `ValueError` | `4` |
| `"4.5"`    | `4` | `ValueError` | `4` |
| `"4abc"`   | `4` | `ValueError` | `4` |
| `"abc4"`   | `0` | `ValueError` | `NaN` |
| `"nonsense"` | `0` | `ValueError` | `NaN` |
| `4` | `4` | `4` | `4` |
| `4.5` | `4` | `4` | `4` |


