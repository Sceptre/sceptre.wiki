# Code Conventions

The Sceptre project adheres to the following conventions:

## Linting

- Flake8: Sceptre is linted with `flake8`, using its default settings. Linter compliance can be checked by running `make lint`. Flake8 compliance is required.
- PyLint: `pylint` should be used to check for major errors, but perfect compliance is not required.

## Double quote marks

Sceptre exclusively uses double quote marks (`"`) when delimiting strings.

## Trailing parentheses

Sceptre places trailing parentheses on a newline, aligned with the beginning of the opening parentheses line.

```python
# bad:
my_func(
    a, b, c)
# good:
my_func(
    a, b, c
)
```