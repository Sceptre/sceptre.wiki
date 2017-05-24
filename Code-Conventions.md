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

## Feature deprecation

When deprecating features, use the builtin [Warnings](https://docs.python.org/2/library/warnings.html) package. Warnings should take the form:

```python
warnings.warn(
    "Reason for deprecation, possible alternatives",
    DeprecationWarning,
    stacklevel=2
)
```

The relevant section of documentation should be updated to mention the deprecation:

```html
<div class="alert alert-warning">
<strong>Warning</strong>: Feature X has been deprecated, and will be removed in 
a later version of Sceptre. Possible alternatives include...
</div>
```