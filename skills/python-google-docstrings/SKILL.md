---
name: "python-google-docstrings"
description: "Write or review Python docstrings, comments and docs in Google style per Real Python's conventions. Use whenever documenting Python code, even if the user just says 'add docs'."
---

# Python documentation in Google style

This skill covers documenting Python code: docstrings, comments, and
(when asked) project-level docs. It combines two sources:

- **Real Python, "Documenting Python Code"**: what each kind of
  docstring must contain, how comments differ from docstrings, and how
  to structure project docs.
- **Google docstring format**: the section names and layout (`Args:`,
  `Returns:`, `Raises:` and so on), as rendered by Sphinx's napoleon
  extension.

Real Python decides *what* goes in a docstring. Google format decides
*how* it is laid out.

## Before you write anything

1. **Read the code first.** Look at the signature, type hints, every
   return path, every `raise`, anything mutated or written, and any
   precondition. A docstring is a promise about behavior. An invented
   default or an exception that is never raised is worse than no
   docstring, because readers trust it.
2. **Check the project's existing style.** Real Python's main rule on
   formats is to pick one and use it everywhere. If the codebase
   already uses NumPy or reST docstrings throughout, ask before
   converting. Mixed styles are worse than either style used
   consistently. If the project is mixed or has no docstrings, use
   Google style.
3. **Keep what's already right.** When improving existing docs, keep
   accurate content and existing `TODO`/`FIXME`/`BUG` tags. Fix the
   format and fill gaps. Don't rewrite text that is already correct.

## Fundamentals (PEP 257, as Real Python summarizes it)

- **Always use triple double quotes** (`"""`), even for one-liners.
- **Placement:**
  - Function, method or class: directly under the `def`/`class` line,
    indented one level.
  - Module: at the very top of the file, before the imports.
  - Package: at the top of `__init__.py`.
- **Keep docstring lines to 72 characters or fewer**, the same limit
  as comments.
- **One-line docstring:** the opening quotes, the text and the closing
  quotes all go on one line, with no blank line before or after.
  ```python
  def is_empty(self) -> bool:
      """Returns True if the queue holds no items."""
  ```
- **Multi-line docstring layout:**
  1. A summary line.
  2. A blank line.
  3. Further explanation, if it adds anything.
  4. The Google sections.
  5. The closing `"""` on its own line. Real Python's layout puts a
     blank line before it. Follow that unless the project's existing
     docstrings or linter config leave it out.
- **Summary line rules:**
  - Keep it to one line and end it with a period.
  - Write it in descriptive style, as in Real Python's and Google's
    examples: `"""Gets the header row..."""`, not
    `"""Get the header row..."""`. If the project already uses the
    imperative mood throughout, match it.
  - Don't restate the signature. Don't open with "This function..."
    or "Class that...". The reader already knows what kind of object
    it is.

## Google sections

Each section header ends with a colon. Indent its entries 4 spaces,
and indent continuation lines 4 more.

| Section | Use for |
|---|---|
| `Args:` | Every parameter except `self`/`cls` |
| `Returns:` | The return value (leave it out for functions that return `None`) |
| `Yields:` | Generators, instead of `Returns:` |
| `Raises:` | Exceptions a caller should know about |
| `Attributes:` | Public attributes (class or module) |
| `Methods:` | Public methods, in a class docstring |
| `Example:` / `Examples:` | Usage, preferably as `>>>` doctest lines |
| `Note:` | Side effects, restrictions, caveats worth calling out |
| `Todo:` | Known gaps, in module docstrings |

### Args

- Write each entry as `name (type): Description.`
- **Leave out `(type)` when the signature has type hints.** The hint
  already documents the type, and keeping a second copy in the
  docstring means it will drift out of date. Real Python makes the
  same point: type hints reduce the documentation you need to write.
- **Mark optional arguments and state their defaults.** Real Python
  asks for this explicitly.
  - With type hints, end the description with `Defaults to X.`
  - Without type hints, write `name (type, optional): ... Defaults to
    X.`
  - Real Python's own sample phrases it as `(default is X)`. Either
    wording is fine, but use only one within a project.
- List variadic parameters with their stars, as `*args:` and
  `**kwargs:`. Name the keys that `**kwargs` accepts if they are known.
- Document keyword-only arguments like any other argument.

### Returns and Yields

- With type hints, describe only the meaning: `The column names, in
  file order.` Without hints, start with the type: `list[str]: The
  column names...`.
- Say what comes back in edge cases, such as an empty result or
  `None` on a miss. Those are the cases readers check the docstring
  for.
- For a tuple, describe each element.

### Raises

- Write each entry as `ExceptionName: When it happens.`
- List exceptions the function raises on purpose or deliberately lets
  propagate, meaning ones a caller might reasonably catch. Don't list
  every exception that could possibly occur.

## What each docstring must cover (Real Python's checklists)

### Functions and methods

Cover each of these items when it applies:

- What the function does and what it is for.
- Every argument, both required and optional, including keyword
  arguments.
- Which arguments are optional, and their defaults.
- **Side effects**, such as writing files, mutating an argument,
  network or database calls, printing, or global state. Put them in
  the body or a `Note:` section.
- Exceptions raised.
- **Restrictions on when it can be called**, for example "must call
  `connect()` first", "not thread-safe", or "only valid after
  `fit()`".

```python
def read_header(path: str, print_cols: bool = False) -> list[str]:
    """Gets the header row of a spreadsheet.

    Reads only the first row, so it is cheap to call on large files.

    Args:
        path: Location of the CSV or XLSX file.
        print_cols: If True, also prints each column name to stdout.
            Defaults to False.

    Returns:
        The column names, in file order. Empty if the file has no
        rows.

    Raises:
        FileNotFoundError: If no file exists at `path`.
        UnsupportedFormatError: If the file is not CSV or XLSX.

    """
```

The same `Args:` section without type hints:

```python
    Args:
        path (str): Location of the CSV or XLSX file.
        print_cols (bool, optional): If True, also prints each column
            name to stdout. Defaults to False.
```

A generator uses `Yields:`:

```python
def iter_batches(items: list[str], size: int) -> Iterator[list[str]]:
    """Splits items into consecutive batches.

    Args:
        items: The items to split.
        size: Maximum batch length. Must be positive.

    Yields:
        The next batch. The last batch may be shorter than `size`.

    Raises:
        ValueError: If `size` is less than 1.

    """
```

### Classes

The class docstring goes right under the `class` line. It covers:

- A short summary of the class's purpose and behavior.
- Its **public methods**, each with a one-line description, in a
  `Methods:` section.
- Its **public attributes**, in an `Attributes:` section formatted
  like `Args:`. Leave properties out, because they carry their own
  docstrings.
- If the class is meant to be subclassed, the **subclassing
  interface**: which methods to override and what they must do.

Document the constructor's parameters in the **`__init__`
docstring**, not in the class docstring. That is Real Python's rule,
and keeping it consistent means readers always know where to look.

Document a property like an attribute:
`"""The number of queries run so far."""`.

```python
class PooledConnection:
    """A database connection borrowed from a shared pool.

    Opens lazily on first query and returns itself to the pool when
    closed. Subclasses can override `_on_checkout` to run setup
    statements each time the connection is borrowed.

    Attributes:
        dsn (str): Data source name used to connect.
        retries (int): Times a failed query is retried.

    Methods:
        query: Runs a read-only SQL query and returns all rows.
        close: Returns the connection to its pool.

    """

    def __init__(self, dsn: str, retries: int = 3) -> None:
        """Initializes the connection without opening it.

        Args:
            dsn: Data source name, e.g. "postgresql://host/db".
            retries: Times to retry a failed query. Defaults to 3.

        """

    @property
    def query_count(self) -> int:
        """The number of queries run on this connection."""

    def query(self, sql: str, *params: object) -> list[tuple]:
        """Runs a read-only SQL query and returns all rows.

        Opens the underlying connection on first use. Must not be
        called after `close`.

        Args:
            sql: The query, with `%s` placeholders.
            *params: Values bound to the placeholders, in order.

        Returns:
            Every row of the result set. Empty if nothing matches.

        Raises:
            ConnectionClosedError: If `close` was already called.

        """
```

### Modules

The module docstring goes at the top of the file, before the imports.
It covers:

- A short description of the module and its purpose.
- The classes, exceptions, functions and other objects it exports,
  each with a one-line description.

Module-level functions follow the function checklist above.

```python
"""Readers for spreadsheet headers.

Loads CSV and XLSX files and exposes their header row without
reading the full file.

Classes:
    HeaderCache: Caches header rows by file path and mtime.

Exceptions:
    UnsupportedFormatError: Raised for file types other than CSV/XLSX.

Functions:
    read_header: Gets the header row of a spreadsheet.

Attributes:
    SUPPORTED_SUFFIXES (tuple[str, ...]): File suffixes accepted.

"""
```

Whenever you add, rename or remove an export, update this list too.
A stale list misleads more than a missing one.

### Packages

The package docstring goes at the top of `__init__.py`. It lists the
modules and subpackages the package exports, each with a one-line
description.

### Scripts

A script's top-of-file docstring doubles as its **usage message**, the
text a user sees with `-h` or after passing bad arguments. It should
cover:

- What the script does and how to run it.
- Its command-line arguments. With `argparse`, skip per-argument detail
  here and put it in each argument's `help=` text, so it isn't written
  twice.
- Any **custom or third-party imports**, so users know what to install.

Pass `__doc__` as the parser's description. Add
`RawDescriptionHelpFormatter` so the docstring keeps its line breaks.

```python
"""Prints the header columns of a spreadsheet.

Usage:
    python print_header.py PATH [--sep SEP]

Requires pandas and openpyxl (pip install pandas openpyxl).

"""
import argparse

parser = argparse.ArgumentParser(
    description=__doc__,
    formatter_class=argparse.RawDescriptionHelpFormatter,
)
parser.add_argument("path", help="CSV or XLSX file to read")
parser.add_argument("--sep", default=",", help="CSV delimiter")
```

## Comments

Comments and docstrings serve different readers:

- **Docstrings** are for *users*. They say what the code does and how
  to use it.
- **Comments** (`#`) are for *maintainers*. They say *why* the code is
  the way it is.

Use comments for four things:

- Planning
- Describing intent that the code can't show
- Explaining a non-obvious algorithm
- Tagging known issues with `TODO`, `FIXME` or `BUG`

Rules for writing them:

- Put the comment right next to the code it describes.
- Avoid complex formatting such as tables or ASCII figures. They are
  hard to maintain and get mangled in diffs.
- Don't repeat the code. `x += 1  # increment x` adds nothing.
- Prefer clearer names or a small helper function over a comment
  explaining confusing code. Self-explanatory code is the goal.
- Express types with type hints, not comments.
- Keep comment lines to 72 characters or fewer.

## Project-level docs (only when asked, or when scaffolding a project)

Scale the documentation to the project's audience:

- **Private project:** a light README (summary, purpose, any special
  install or run requirements) and an `examples.py`.
- **Shared project:** add a How to Contribute file. The README also
  notes major changes since the previous version.
- **Public or open-source project:** also add a Code of Conduct, a
  License file, and a `docs/` folder. The README links to the full
  docs and says how to report bugs.

Organize `docs/` into four kinds of page, after Daniele Procida's
framework:

- **Tutorials:** step-by-step lessons for newcomers.
- **How-to guides:** recipes for specific tasks.
- **Reference:** technical descriptions of the API (much of it can be
  generated from the docstrings).
- **Explanation:** background on design and concepts.

## Checking your work

Before finishing, run through this list:

- Every public module, class, function and method has a docstring.
  Private helpers need one only when their behavior isn't obvious.
- Each docstring matches the current code: parameter names and order,
  defaults, return values on every path, and exceptions actually
  raised.
- Optional arguments are marked and their defaults stated.
- Side effects and calling restrictions are mentioned wherever they
  exist.
- `self` and `cls` don't appear in `Args:`.
- No docstring line is longer than 72 characters.
- Summary lines are one line and end with a period.
- The whole project uses one docstring style.

If `ruff` or `pydocstyle` is available, run it with the Google
convention to catch format slips. For example:
`ruff check --select D --config 'lint.pydocstyle.convention="google"' <path>`.

When the task is a **review** rather than writing, report findings
grouped by object (`module.Class.method`). Give each finding as the
problem plus the corrected docstring text, so the user can apply it
directly.