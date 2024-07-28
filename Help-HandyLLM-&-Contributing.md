# Contributing

To be done...

## Local Development

First clone the repo.

Create a virtual environment:
```python
python -m venv .venv
```
and then activate it:
```python
source .venv/bin/activate
```

Now install dependencies (both HandyLLM in editable mode and dev dependencies):

```python
pip install -r requirements.txt
```

## Lint

Check lint errors:

```sh
bash scripts/lint.sh
```

Format code:

```sh
bash scripts/format.sh
```

## Test

To run tests and get coverage report in HTML:

```sh
bash scripts/test.sh
```

