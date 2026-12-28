# 420-1C7 – Python standards, commands seen and refused commands

*(English translation of [normes.md](../normes.md))*

General rule (TP0 and TP1): any instruction not seen in class is removed from the code before grading.

## 1. Programming standards

### Files

- Extension `.py`
- Module and data file names in snake case: lowercase, no accents, words separated by `_`
- A test file is named after its module followed by `_test.py`
- Structure: code in `src`, tests in `tests`, `pytest.ini` at the root
- A secondary module contains only functions, constants or types, with no other global code (exception in TP2: a private list in a module)

### Order in a file

1. Imports
2. Constants
3. Functions
4. Variables
5. Logic

Inside a function: constants, variables, logic, then `print` and `return`, if any.

### Language

- Code in French or in English, but consistent
- Documentation, comments and terminal output in French

### Imports

- Only what is used in the file

### Identifiers

- Meaningful, concise and explicit
- Start with a letter or `_`, contain only unaccented letters, digits and `_`
- Not a reserved word

| Element | Notation | Example |
|---|---|---|
| Constant | screaming snake case | `VALEUR_MAXIMALE` |
| Variable, parameter | camel case | `nombreJoueurs` |
| Function | camel case, verb in the infinitive | `calculerSomme` |
| Module, file | snake case | `mathematique_tableau.py` |
| Named or created type | starts with an uppercase letter | `ListeNotes` |
| Private function | `_` prefix | `_calculerTotal` |

### Typing

- All variables, constants, parameters and return types are typed
- numpy arrays typed with `numpy.typing`: `npt.NDArray[np.int_]`
- Function without `return`: return type `None`
- Lists, arrays and sets: a single element type
- Dictionaries: a single key type, several value types allowed with `|`
- A type alias and a `TypedDict` are not typed themselves

### Functions

- At most about thirty lines (warning only)
- Declared together, at the same level, before the variables and the global code
- No `input` or `print`, unless that is the function's purpose
- All needed data is received as arguments (global constants are allowed)
- A single `return`, on the last line
- Parameters with a default value at the end of the signature
- 2 blank lines after a function

### Comments

- Google-style docstring for every function, without empty `Args` and `Returns` sections
- Otherwise, comment only non-trivial code
- No useless commented-out code, no debugging code, no dead code

### Spacing and indentation

- Paragraphs separated by a blank line, at most 2 consecutive line breaks
- Blank line between constants, variables and functions
- 4 spaces per level, no tabs
- No space inside brackets: `[7, 42]`
- Unary operator attached, binary operator surrounded by spaces: `-a / b * 42`

### Elegance

- No redundancy: `if estValide:` and not `if estValide == True:`
- `if compte:` instead of `if compte != 0:`
- Two opposite `if`s become an `if`/`else`
- Assign a boolean directly: `majeur = age >= AGE_MAJEUR`
- Move repeated instructions out of the `if`/`else`
- No empty block (`pass`): invert the condition
- Limit nesting, combine conditions with `and`
- Minimal `try`/`except`/`else`
- `match` if at least 4 cases, exact values and the same variable (3 cases: your choice)
- `for` if the number of repetitions is known, otherwise `while`

## 2. Commands seen in class

### Types and operators

- Types: `int`, `float`, `bool`, `str`, `None`, `complex` and `bytes` (mentioned)
- Arithmetic: `+ - * / // % **`
- Comparison: `== != < > <= >=`, chaining `1 <= nb <= 3`
- Logical: `not and or`
- Strings: `+` (concatenate), `*` (repeat)
- Assignment: `= += -= *= /= //= %= **=`
- Membership: `in`, `not in`
- *Truthy* and *falsy*

### Control structures

- `if`, `elif`, `else`, ternary operator `a if condition else b`
- `match`, `case`, `case _`, `case 1 | 2`, guard `case nb if ...`
- `for ... in`, `range(end)`, `range(start, end)`, `range(start, end, step)`
- `while`
- `try`, `except`, `except (A, B)`, `else`
- `with`

### Exceptions seen

- To catch: `ValueError`, `ZeroDivisionError`, `FileNotFoundError`
- Mentioned: `KeyError`, `IndexError`, `TypeError`, `RuntimeError`, `NameError`, `UnboundLocalError`, `EOFError`, `StopIteration`

### Functions and modules

- `def`, `return`, default values, `-> type`
- `import m`, `import a.b`, `import m as x`, `from m import f`, `from m import f as g`, `from m import *` (constant or type modules only)
- Private function or data with `_`
- `sys.path` (mentioned)

### Console

- `print` with `sep`, `end` and `flush`
- `input`
- f-strings and format codes: `:<8 :>8 :^8 :*>8 :02d :=8 :+ :- : :, :_ :b :c :d :e :E :.2f :.2F :g :G :o :x :X :%`
- `"...".format(...)`, `"..." % (...)`

### Built-in functions

- Conversion: `bool`, `int`, `float`, `str`
- `type`, `abs`, `bin`, `chr`, `format`, `hex`, `max`, `min`, `oct`, `pow`, `round`, `ord`, `len`
- Creating structures: `dict(a=1)`, `set(...)`

### Strings

- Case: `capitalize`, `upper`, `lower`, `casefold`, `swapcase`, `title`
- Alignment: `center`, `ljust`, `rjust`, `expandtabs`
- Cleanup: `strip`, `lstrip`, `rstrip`, `removeprefix`, `removesuffix`, `replace`
- Search: `count`, `startswith`, `endswith`, `find`, `rfind`
- Checks: `isalnum`, `isalpha`, `isascii`, `isdecimal`, `isdigit`, `isnumeric`, `islower`, `isupper`, `istitle`, `isspace`
- Split and join: `split()`, `split(sep)`, `join`
- `s[i]`, looping character by character or by index

### math

- Constants: `pi`, `e`
- Rounding: `ceil`, `floor`, `trunc`
- `comb`, `perm`, `factorial`, `gcd`, `lcm`
- `copysign`, `fabs`, `fmod`
- `isclose`, `isfinite`, `isinf`, `isnan`
- `isqrt`, `sqrt`, `cbrt`, `pow`, `exp`, `exp2`
- `log`, `log2`, `log10`
- Mentioned: trigonometry, `degrees`, `radians`, hyperbolic functions

### random and time

- `random.random`, `randint`, `randrange`, `uniform`, `seed`
- `time.sleep`

### numpy arrays

- `np.array(values)`, `np.array(values, type)`, `np.empty`, `np.zeros`, `np.full`
- Types: `np.int_`, `np.str_`, `"U20"`, `np.uint8` (mentioned)
- `tab[i]`, `len(tab)`, looping by index or *foreach*
- `tab.tolist()`
- `np.random.shuffle(tab)`: only in workshop 16, optional

### Lists

- `[]`, `lst[i]`, negative indexes
- `append`, `insert`, `pop()`, `pop(i)`, `remove`, `clear`
- `+` (join end to end), `*` (repeat)
- Slicing `[start:end:step]`, copy `[:]`
- List comprehension, with `if` or ternary
- `len`, `for`, `in`

### Tuples

- `(1, 2)`, `t[0]`, unpacking `x, y = t`
- `len`, `for`, `in`, slicing

### Sets

- `{1, 2}`, `set()`, `set([1, 2])`
- Modify: `add`, `remove`, `discard`, `pop`, `clear`, `update`, `intersection_update`, `difference_update`, `symmetric_difference_update`, `|= &= -= ^=`
- Combine: `union`, `intersection`, `difference`, `symmetric_difference`, `| & - ^`
- Compare: `isdisjoint`, `issubset`, `issuperset`, `< <= > >= ==`
- `len`, `for`, `in`

### Dictionaries

- `{'a': 1}`, `dict(a=1)`, `{}`
- `d[key]`, `get`, `d[key] = value`, `del d[key]`, `pop(key)`, `pop(key, default)`, `popitem`, `clear`
- `len`, `for key in d`, `in` (on keys)

### Named and created types

- Alias: `Point = tuple[int, int]`
- `typing.NewType`
- `typing.TypedDict`, functional syntax
- Union of types: `str | int`

### Files

- `open(name, mode, encoding='utf-8')`, modes `'r'`, `'w'`, `'a'`, always with `with`
- `file.read()`, `file.write()`
- `pathlib.Path`: `read_text`, `write_text`, `exists`

### Regex (`re`)

- `findall`, `search`, `fullmatch`, `finditer`, `split`, `sub`
- `group()`, `group(n)`, `span()`
- `flags=re.IGNORECASE`, `re.MULTILINE` (mentioned)
- *Raw* string `r"..."`

### Tests (pytest)

- `assert`
- `pytest.approx`
- `np.testing.assert_array_equal`
- `capsys.readouterr().out`, `monkeypatch.setattr`, `io.StringIO`
- `random.seed`
- `unittest.mock.Mock(side_effect=...)`: outside the course material, but allowed
- `# pyright: reportPrivateUsage=false`

### Algorithms

- Sequential search, bubble sort, selection sort

### Console appendix (optional)

- ANSI codes `\033[...`: style, colors, cursor position, clearing
- `blessed.Terminal`: `bold`, `italic`, `underline`, colors (`red`, `on_red`, `bold_red_on_blue`, etc.), `color`, `color_rgb`, `clear`, `home`, `move_xy`, `location`, `hide_cursor`, `normal_cursor`, `fullscreen`, `cbreak`, `inkey`, `width`, `height`
- Only in the A1 answer key: `term.reverse`, `time.time`

## 3. Explicitly refused commands

### Forbidden in the whole course

- `break`, `continue`
- `raise`
- `exit()`, `quit()`, `sys.exit()`, `os._exit()`
- More than one `return`, or a `return` anywhere other than the last line
- `return` inside a loop or a condition
- Any other way to bypass a loop, leave a function or end the program
- `global`
- Global variable used in a function
- Function declared inside another function
- Keyword arguments when calling a function written by the student: `saluer(nom="Phil")` (allowed for other functions, for example `print(sep='')`)
- Global code in a secondary module, other than constants and types
- `pass` for an empty block

### Allowed only in a specific context

| Command | Context |
|---|---|
| `assert` | Test files only |
| `# pyright: reportPrivateUsage=false` | Test files only |
| `is None` | Exceptionally, with the result of `re.search` and `re.fullmatch` |
| List functions | Only those from the Lists section plus `remove`, in TP2 (so not `sort`, `reverse`, `index`, `count`, `extend`, `copy`) |
| `from m import *` | Constant or type modules only, refused for function modules |
| `blessed` | Only interface library accepted in TP1 (`curses`, `rich`, `colorama`, etc. refused) |

### Not recommended

- `:=` ("we will avoid this operator")
- Bitwise operators on numbers: `& | ^ ~ << >>` and their assignments ("we will not use them")
- `else` after a `for` or a `while` ("will not be useful")
- Lists with mixed types
- Tuple without parentheses `1, 2`, and `tuple([1, 2])`
- `{}` for an empty set
- `open` without `with` or without `encoding`
