# MyProject

A Python project.

## Installation

```bash
pip install -e ".[dev]"
```

## Usage

```python
from myproject import hello

hello()
```

## Development

```bash
# Install development dependencies
pip install -e ".[dev]"

# Run tests
pytest

# Format code
black src tests
ruff check src tests
```
