# Compatibility

Python68K is a restricted Python-compatible language, not CPython. Language Levels 0.1–0.8 implement the documented subset in `docs/language-reference.md`. Level 0.8 adds user classes with single inheritance and catchable user exception subclasses; multiple inheritance, metaclasses, and descriptors remain unsupported. No CPython `.pyc` compatibility is claimed.

Differential behavior against desktop Python is intentional only for the documented subset:
- **Floor division and modulo**: Follow Python 3 semantics for negative operands.
- **Boolean and integer equality**: `True == 1` and `False == 0`.
- **True division**: `/` always returns a float.
- **Exception names**: Use CPython names (e.g., `ValueError`, `IndexError`).
- **Sibling imports**: Scripts can import modules next to their own file before searching `sys.path`.
- **Comprehension target leakage**: Loop variables from comprehensions leak into the enclosing scope, matching `for` loops (Python 3 uses nested scopes for comprehensions).
- **Fixed-count unpacking**: `a, b = seq` requires exactly 2 items; starred unpacking is not supported.
- **Identity `is` for numbers**: All ints and floats with the same tagged payload are identical, which is broader than CPython's small-int interning.
- **Conditional expressions**: Value-level `a if cond else b` accepts an unparenthesized ternary in statement `if`/`while` conditions (CPython requires parentheses).
- **Unpacking restrictions**: Stars, nested targets (`(a, b), c = …`), and dict/set/range sources are not supported.

**Unicode handling:**
On full-Unicode builds (host and `make amiga-unicode`), source identifiers use valid UTF-8 characters selected by the CPython Unicode 16.0.0 `str.isidentifier()` profile. ASCII keywords are recognized only by exact ASCII spelling before identifier normalization. Thus a Unicode spelling that normalizes to a keyword remains an identifier, not a keyword. Unicode whitespace is not accepted in source code (including NBSP), but `strip`/`lstrip`/`rstrip`, default `split`/`rsplit`, and `splitlines` use Unicode code-point boundaries and reject malformed UTF-8 explicitly. The default Amiga slim build keeps UTF-8 code-point `str` primitives but restricts identifiers and table-backed string methods to ASCII. This does not add `bytes`/`bytearray`/encoding or Unicode whitespace to the source grammar.

**Generators:**
Follow CPython for lazy production, `for`/`iter`/`next`, `StopIteration`, one-shot exhaustion, and `ValueError` when a running generator is resumed again, but are deliberately narrower:
- `yield` is a statement, not an expression.
- A `return` value inside a generator is discarded (not stored in `StopIteration.value`).
- No `send`/`throw`/`close()`/`yield from`.
- Dropping the last reference to an unfinished generator frees it without running its `finally` blocks.
- Generators have no `str`/`print` form.

Generator expressions snapshot the free variables of an enclosing function when the generator is created, so later rebinding is not observed. Their loop targets do not bind in the enclosing scope, while comprehension targets do. Only `list`, `tuple`, `set`, `sorted`, `sum`, `all`, and `any` consume a generator argument; `min`, `max`, `len`, and `in` raise `TypeError` for one.

**Imports:**
Limited to single-level `.py` modules. The importing script directory has precedence over `sys.path`. On Amiga, volume paths keep the trailing `:` so `PROGDIR:script.py` imports `PROGDIR:sibling.py`. Host paths use `/`; the platform path abstraction also accepts Amiga-style `:` and `\\` separators when supplied by a script. Packages, dotted names, relative imports, and native ABI imports are not supported.

On Amiga only, `load_library(path)` loads a relocatable `*.py68k` LoadSeg plugin and returns a module of native exports. This is not an `import` path and is unavailable on the host build. See `docs/amiga-extensions.md`.

**Command execution:**
Currently limited to synchronous `os.system(command)` and `os.popen(command)`. Both require a non-empty string without an embedded NUL. `os.system` executes with inherited standard handles and returns the platform command status directly. `os.popen` returns captured stdout as a `str`, not a file object, and discards the return code. The host uses a temporary file and combines stderr; Amiga uses an asynchronously produced `PIPE:` stream and captures stdout only. Amiga error output is shell/OS-version dependent. `subprocess`, argument-list commands, per-child directories/environments, timeouts, and `Popen` are not implemented.
