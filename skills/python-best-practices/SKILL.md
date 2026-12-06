---
name: "python-best-practices"
description: "Use when writing, refactoring, reviewing or testing Python code, or setting up a Python project: PEP 8, type hints, docstrings, error handling, TDD, and tooling (uv, Ruff, Black, Mypy)."
---

# Python Best Practices Skill

This skill provides expert guidance for writing professional, maintainable Python code that follows industry best practices and standards.

## When to Use This Skill

Use this skill when:
- Writing new Python functions, classes, or modules
- Refactoring existing Python code for better quality
- Setting up a new Python project with proper structure
- Implementing unit tests or adopting TDD
- Adding type hints for better code clarity
- Configuring linting, formatting, and type checking tools
- Managing dependencies and virtual environments
- Improving code readability and maintainability
- Following PEP 8 style guidelines

## Core Principles

### 1. PEP 8: Style Guide for Python Code

**Key Guidelines:**
- **Indentation**: Use 4 spaces per indentation level (never tabs)
- **Line Length**: 79 characters for code and 72 for docstrings and comments by default. PEP 8 lets a team agree on up to 99 for code (docstrings and comments stay at 72). If the project configures a limit (e.g. 88, the Black/Ruff default), follow the project.
- **Blank Lines**: 2 blank lines between top-level functions/classes, 1 within classes
- **Imports**:
  - One import per line
  - Order: standard library, third-party, local (each group separated by blank line)
  - Avoid wildcard imports (`from module import *`)
- **Naming Conventions**:
  - `snake_case` for functions, variables, methods
  - `PascalCase` for classes
  - `UPPER_CASE` for constants
  - Leading underscore `_private` for internal use
- **Whitespace**:
  - No trailing whitespace
  - One space around operators: `x = 1`, not `x=1`
  - No space before function parentheses: `func(x)`, not `func (x)`

**Example:**
```python
"""Module docstring describing purpose."""

import os
import sys
from pathlib import Path

import numpy as np
import pandas as pd

from mypackage.module import MyClass

# Constants
MAX_RETRIES = 3
DEFAULT_TIMEOUT = 30


class DataProcessor:
    """Process and analyze data sets.

    Attributes:
        name: Processor name
        threshold: Minimum value threshold
    """

    def __init__(self, name: str, threshold: float = 0.5) -> None:
        """Initialize processor.

        Args:
            name: Name of the processor
            threshold: Threshold value for filtering (default: 0.5)
        """
        self.name = name
        self.threshold = threshold

    def process_data(self, data: list[float]) -> list[float]:
        """Process data by filtering values below threshold.

        Args:
            data: List of numeric values to process

        Returns:
            Filtered list containing only values >= threshold

        Raises:
            ValueError: If data is empty
        """
        if not data:
            raise ValueError("Data cannot be empty")

        return [x for x in data if x >= self.threshold]
```

### 2. Readability and Clarity

**Write Self-Documenting Code:**
```python
# Bad: unclear variable names
def calc(x, y, z):
    return x * y / z


# Good: descriptive names
def calculate_unit_price(
    total_cost: float, quantity: int, tax_rate: float
) -> float:
    """Calculate price per unit including tax."""
    return total_cost * (1 + tax_rate) / quantity
```

**Use Docstrings:**
```python
def fetch_user_data(user_id: int, include_history: bool = False) -> dict:
    """Fetch user data from the database.

    Args:
        user_id: Unique identifier for the user
        include_history: Whether to include transaction history

    Returns:
        Dictionary containing user information with keys:
            - 'name': User's full name
            - 'email': User's email address
            - 'history': List of transactions (if include_history=True)

    Raises:
        UserNotFoundError: If user_id doesn't exist
        DatabaseError: If connection fails

    Example:
        >>> user = fetch_user_data(123, include_history=True)
        >>> user['name']
        'John Doe'
    """
    raise NotImplementedError  # Implementation goes here
```

**Prefer Explicit Over Implicit:**
```python
# Bad: implicit behavior
def process(items):
    return [x for x in items if x]


# Good: explicit intention
def filter_non_empty_items(items: list) -> list:
    """Remove None and empty string values from items."""
    return [item for item in items if item is not None and item != ""]
```

### 3. Modularity and Reusability (DRY Principle)

**Single Responsibility Principle:**
```python
from pathlib import Path


# Bad: function does too much
def process_and_save_report(data):
    # Process data
    cleaned = [x.strip() for x in data]
    filtered = [x for x in cleaned if len(x) > 0]

    # Calculate statistics
    total = sum(len(x) for x in filtered)
    avg = total / len(filtered)

    # Format report
    report = f"Total: {total}, Average: {avg}"

    # Save to file
    with open('report.txt', 'w') as f:
        f.write(report)

    return report


# Good: separate concerns
def clean_data(data: list[str]) -> list[str]:
    """Remove whitespace and empty strings."""
    cleaned = [item.strip() for item in data]
    return [item for item in cleaned if item]


def calculate_statistics(data: list[str]) -> dict:
    """Calculate length statistics for strings."""
    lengths = [len(item) for item in data]
    return {
        'total': sum(lengths),
        'average': sum(lengths) / len(lengths) if lengths else 0,
        'count': len(lengths)
    }


def format_report(stats: dict) -> str:
    """Format statistics as a readable report."""
    return f"Total: {stats['total']}, Average: {stats['average']:.2f}"


def save_report(content: str, filepath: Path) -> None:
    """Save report content to file."""
    filepath.write_text(content)


# Usage
cleaned = clean_data(data)
stats = calculate_statistics(cleaned)
report = format_report(stats)
save_report(report, Path('report.txt'))
```

**Avoid Duplication:**
```python
import math


# Bad: repeated logic
def calculate_circle_area(radius):
    return 3.14159 * radius * radius


def calculate_circle_circumference(radius):
    return 2 * 3.14159 * radius


# Good: reusable constants and functions
def calculate_circle_area(radius: float) -> float:
    """Calculate area of circle."""
    return math.pi * radius ** 2


def calculate_circle_circumference(radius: float) -> float:
    """Calculate circumference of circle."""
    return 2 * math.pi * radius


def calculate_circle_properties(radius: float) -> dict:
    """Calculate all circle properties."""
    return {
        'area': calculate_circle_area(radius),
        'circumference': calculate_circle_circumference(radius)
    }
```

**Use Classes for Related Functionality:**
```python
class DataValidator:
    """Validate data according to defined rules."""

    def __init__(self, min_length: int = 0, max_length: int = 100) -> None:
        """Initialize validator with length bounds."""
        self.min_length = min_length
        self.max_length = max_length

    def validate_length(self, value: str) -> bool:
        """Check if string length is within bounds."""
        return self.min_length <= len(value) <= self.max_length

    def validate_email(self, email: str) -> bool:
        """Check if email format is valid."""
        return '@' in email and '.' in email.split('@')[1]

    def validate_all(self, data: dict) -> dict[str, bool]:
        """Validate all fields in data dictionary."""
        return {
            'email': self.validate_email(data.get('email', '')),
            'name': self.validate_length(data.get('name', ''))
        }
```

### 4. Testing and TDD

**Write Testable Code:**
```python
from pathlib import Path


# Bad: hard to test (depends on external state)
def get_config_value(key):
    with open('/etc/myapp/config.ini') as f:
        for line in f:
            if line.startswith(key):
                return line.split('=')[1].strip()


# Good: testable with dependency injection
def get_config_value(key: str, config_path: Path) -> str:
    """Get configuration value from file."""
    content = config_path.read_text()
    for line in content.splitlines():
        if line.startswith(key):
            return line.split('=')[1].strip()
    raise KeyError(f"Config key '{key}' not found")
```

**Unit Test Structure:**
```python
import pytest

from mymodule import calculate_unit_price


class TestCalculateUnitPrice:
    """Test suite for calculate_unit_price function."""

    def test_basic_calculation(self) -> None:
        """Test basic price calculation without tax."""
        result = calculate_unit_price(100.0, 10, 0.0)
        assert result == 10.0

    def test_with_tax(self) -> None:
        """Test price calculation with tax included."""
        result = calculate_unit_price(100.0, 10, 0.2)
        assert result == 12.0

    def test_zero_quantity_raises_error(self) -> None:
        """Test that zero quantity raises ZeroDivisionError."""
        with pytest.raises(ZeroDivisionError):
            calculate_unit_price(100.0, 0, 0.1)

    @pytest.mark.parametrize("total,qty,tax,expected", [
        (100, 10, 0.0, 10.0),
        (100, 10, 0.1, 11.0),
        (50, 5, 0.2, 12.0),
    ])
    def test_multiple_scenarios(
        self, total: float, qty: int, tax: float, expected: float
    ) -> None:
        """Test multiple calculation scenarios."""
        assert calculate_unit_price(total, qty, tax) == pytest.approx(expected)
```

**TDD Approach:**
```python
# Step 1: Write the test first
def test_parse_csv_line() -> None:
    """Test CSV line parsing."""
    result = parse_csv_line('John,Doe,30')
    assert result == {'first': 'John', 'last': 'Doe', 'age': 30}


# Step 2: Implement minimal code to pass
def parse_csv_line(line: str) -> dict[str, str | int]:
    """Parse CSV line into dictionary."""
    parts = line.split(',')
    return {
        'first': parts[0],
        'last': parts[1],
        'age': int(parts[2])
    }


# Step 3: Refactor while keeping tests green
def parse_csv_line(
    line: str, headers: list[str] | None = None
) -> dict[str, str | int]:
    """Parse CSV line into dictionary with optional headers."""
    if headers is None:
        headers = ['first', 'last', 'age']

    parts = line.split(',')
    result: dict[str, str | int] = {}

    for i, header in enumerate(headers):
        value = parts[i].strip()
        # Convert to int if header is 'age'
        result[header] = int(value) if header == 'age' else value

    return result
```

### 5. Error Handling

**Use Specific Exceptions:**
```python
# Bad: generic exceptions
def divide(a, b):
    if b == 0:
        raise Exception("Can't divide by zero")
    return a / b


# Good: specific exceptions
class DivisionByZeroError(ValueError):
    """Raised when attempting to divide by zero."""


def divide(a: float, b: float) -> float:
    """Divide two numbers.

    Args:
        a: Numerator
        b: Denominator

    Returns:
        Result of division

    Raises:
        DivisionByZeroError: If denominator is zero
    """
    if b == 0:
        raise DivisionByZeroError(f"Cannot divide {a} by zero")
    return a / b
```

**Proper Exception Handling:**
```python
import logging
from pathlib import Path

logger = logging.getLogger(__name__)

# Bad: bare except
try:
    result = risky_operation()
except:
    print("Error occurred")


# Good: specific exceptions with context
def process_file(filepath: Path) -> dict:
    """Process file and return parsed data."""
    try:
        content = filepath.read_text()
        return parse_content(content)
    except FileNotFoundError:
        logger.error("File not found: %s", filepath)
        raise
    except PermissionError:
        logger.error("Permission denied: %s", filepath)
        raise
    except ValueError as e:
        logger.error("Invalid content in %s: %s", filepath, e)
        raise
    except Exception:
        logger.exception("Unexpected error processing %s", filepath)
        raise
```

**Context Managers for Resource Management:**
```python
# Good: automatic cleanup
import sqlite3
from collections.abc import Iterator
from contextlib import contextmanager
from pathlib import Path


@contextmanager
def open_database(db_path: Path) -> Iterator[sqlite3.Connection]:
    """Context manager for database connections."""
    conn = sqlite3.connect(db_path)
    try:
        yield conn
    finally:
        conn.close()


# Usage
with open_database(Path('data.db')) as db:
    results = db.execute('SELECT * FROM users').fetchall()
```



## Best Practices Workflow

### When Writing New Code:

1. **Start with type hints and docstrings**
2. **Write tests first (TDD)** - define expected behavior
3. **Implement minimal code** to pass tests
4. **Refactor** while keeping tests green
5. **Format only files changed for the task**, using the project's existing formatter and configuration (in a new project with no formatter set up, use Ruff)
6. **Check types** (`mypy`)
7. **Run tests** (`pytest`)

### When Refactoring Existing Code:

1. **Add tests** if they don't exist
2. **Run existing tests** to establish baseline
3. **Refactor incrementally** (small changes)
4. **Run tests after each change**
5. **Improve type coverage**
6. **Apply linter fixes only to code changed for the task**, respecting the project's existing configuration
7. **Update documentation**

## Common Patterns

### Logging:
```python
import logging
from pathlib import Path


def setup_logging(
    log_level: str = "INFO", log_file: Path | None = None
) -> None:
    """Configure application logging."""
    handlers: list[logging.Handler] = [logging.StreamHandler()]

    if log_file:
        handlers.append(logging.FileHandler(log_file))

    logging.basicConfig(
        level=log_level,
        format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        handlers=handlers
    )


# Usage
logger = logging.getLogger(__name__)
logger.info("Application started")
logger.error("Error occurred", exc_info=True)
```

Pass values to logger calls as arguments (`logger.info("Loaded %s", path)`), not as f-strings, so the message is only formatted when that log level is enabled.

### CLI with argparse:
```python
import argparse
from pathlib import Path


def parse_args() -> argparse.Namespace:
    """Parse command-line arguments."""
    parser = argparse.ArgumentParser(description="Process data files")
    parser.add_argument('input', type=Path, help="Input file path")
    parser.add_argument('-o', '--output', type=Path, help="Output file path")
    parser.add_argument(
        '-v', '--verbose', action='store_true', help="Verbose output"
    )
    return parser.parse_args()


def main() -> None:
    """Main entry point."""
    args = parse_args()

    if args.verbose:
        setup_logging("DEBUG")

    process_file(args.input, args.output)


if __name__ == '__main__':
    main()
```

## Instructions for Code Reviews

When reviewing or generating Python code, check for:

1. **PEP 8 Compliance**:
   - Correct naming conventions
   - Proper indentation (4 spaces)
   - Appropriate line length
   - Correct import ordering

2. **Type Hints**:
   - All function signatures have type hints
   - Return types are specified
   - Complex types use proper typing constructs

3. **Documentation**:
   - All public functions have docstrings
   - Docstrings include Args, Returns, Raises sections
   - Complex logic has explanatory comments

4. **Error Handling**:
   - Specific exceptions are used
   - Resources are properly cleaned up
   - Error messages are informative

5. **Testing**:
   - Tests exist for new functionality
   - Edge cases are covered
   - Tests are clear and maintainable

6. **Code Quality**:
   - No code duplication
   - Functions have single responsibility
   - Magic numbers are replaced with named constants
   - No overly complex functions (consider cyclomatic complexity)

## Resources and Tools

### Essential Tools:
- **uv**: Fast package installer and resolver
- **Ruff**: Fast Python linter and formatter (Rust-based); the default for new projects
- **Black**: Opinionated code formatter; use it when the project already does, rather than switching it to Ruff
- **Mypy**: Static type checker
- **Pytest**: Testing framework
- **Pre-commit**: Git hooks for code quality

### Official References:
- PEP 8: https://peps.python.org/pep-0008/
- PEP 257: Docstring Conventions
- Python Type Hints: PEP 484, 585, 604
- Python Enhancement Proposals: https://peps.python.org/

## Limitations

This skill focuses on general Python best practices. For specialized domains:
- **Scientific computing**: Consider numpy/scipy conventions
- **Web development**: Framework-specific patterns (Django, FastAPI)
- **Data science**: Jupyter notebook best practices
- **Async programming**: asyncio patterns and best practices

For these specialized areas, combine this skill with domain-specific skills or documentation.