# Python Development Patterns

## Type Hints

### Basic Types
```python
def greet(name: str, times: int = 1) -> str: ...
def process(items: list[str]) -> dict[str, int]: ...  # Python 3.9+
def find(data: list[dict[str, Any]]) -> User | None: ...  # Python 3.10+
```

### Optional and Union
```python
# Python 3.10+
def fetch(url: str, timeout: int | None = None) -> Response: ...

# Python 3.9 (use from __future__ import annotations for | syntax)
from typing import Optional, Union
def fetch(url: str, timeout: Optional[int] = None) -> Response: ...
```

### Generics and TypeVar
```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T | None:
    return items[0] if items else None
```

### Protocol (Structural Typing)
Duck typing with static checking. No inheritance required:
```python
from typing import Protocol

class Renderable(Protocol):
    def render(self) -> str: ...

def display(item: Renderable) -> None:
    print(item.render())
# Any class with a render() -> str method satisfies Renderable
```

## Dataclasses vs Pydantic

### dataclasses
Use for internal data structures where you control the input:
```python
@dataclass
class Point:
    x: float
    y: float
    label: str = ""
```
No validation, no serialization. Lightweight and in the standard library. Use `@dataclass(frozen=True)` for immutable values.

### Pydantic Models
Use for external boundaries — API input/output, config files, database rows:
```python
class UserCreate(BaseModel):
    email: EmailStr
    age: int = Field(ge=0, le=150)
    name: str = Field(min_length=1, max_length=100)
```
Pydantic validates on construction, coerces types, and serializes to dict/JSON. Use Pydantic v2 (BaseModel from pydantic, not pydantic.v1).

**Rule of thumb**: Pydantic at the edges (API, config, files), dataclasses for internal logic.

## Async / Await

### When Async Helps
- I/O-bound workloads: HTTP requests, database queries, file I/O (with async drivers).
- High-concurrency servers (FastAPI, aiohttp).
- NOT for CPU-bound work. Use multiprocessing or concurrent.futures for that.

### Basics
```python
import asyncio
import httpx

async def fetch_url(url: str) -> str:
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        return response.text

async def main():
    results = await asyncio.gather(
        fetch_url("https://example.com"),
        fetch_url("https://example.org"),
    )
```

### Common Pitfalls
- Never call blocking I/O (requests, time.sleep, open()) in async code. Use async equivalents or `asyncio.to_thread()`.
- `asyncio.run()` cannot be called from inside an already running loop (e.g., Jupyter). Use `await` directly or `nest_asyncio`.
- Use `asyncio.TaskGroup` (Python 3.11+) over `gather` for structured concurrency and better error handling.

## Virtual Environments

### Modern Options
- **uv**: Fastest. Drop-in pip replacement. `uv venv && uv pip install -r requirements.txt`.
- **venv + pip**: Standard library. `python -m venv .venv && .venv/bin/pip install -r requirements.txt`.
- **poetry**: Dependency resolution + lockfile + publishing. `poetry install`.

Always use a virtual environment. Never install packages globally.

## Project Structure

### src Layout (Recommended)
```
project/
  src/
    mypackage/
      __init__.py
      models.py
      services.py
  tests/
    conftest.py
    test_models.py
    test_services.py
  pyproject.toml
```
The `src/` layout prevents accidental imports from the working directory. Use `pyproject.toml` over `setup.py`.

### Flat Layout
```
mypackage/
  __init__.py
  models.py
tests/
  test_models.py
pyproject.toml
```
Simpler, common in smaller projects and Django apps.

## Testing with pytest

### Basic Patterns
```python
def test_addition():
    assert add(2, 3) == 5

def test_raises():
    with pytest.raises(ValueError, match="negative"):
        process(-1)
```

### Fixtures
```python
@pytest.fixture
def db_session():
    session = create_test_session()
    yield session
    session.rollback()

def test_create_user(db_session):
    user = create_user(db_session, "test@example.com")
    assert user.id is not None
```
Put shared fixtures in `conftest.py`. Fixtures compose — a fixture can depend on other fixtures.

### Parametrize
```python
@pytest.mark.parametrize("input,expected", [
    ("hello", "HELLO"),
    ("world", "WORLD"),
    ("", ""),
])
def test_uppercase(input: str, expected: str):
    assert input.upper() == expected
```

### conftest.py
Place in the tests directory. Fixtures defined here are available to all tests in that directory and below. No import needed.

## Common Mistakes

1. **Mutable default arguments**: `def f(items=[])` shares the list across calls. Use `def f(items=None): items = items or []`.
2. **Late binding closures**: `[lambda: i for i in range(3)]` all return 2. Fix: `[lambda i=i: i for i in range(3)]`.
3. **Import cycles**: Module A imports B which imports A. Fix by moving imports inside functions, restructuring modules, or using TYPE_CHECKING for type-only imports.
4. **Bare except clauses**: `except:` catches SystemExit and KeyboardInterrupt. Always catch specific exceptions: `except ValueError:` or at minimum `except Exception:`.
5. **String concatenation in loops**: Use `"".join(parts)` instead of `result += s` in a loop. The loop version is O(n^2).
6. **Not using context managers**: Always use `with open(...)` instead of manual open/close. Same for locks, database connections, and HTTP clients.
7. **Ignoring type checkers**: Run mypy or pyright in CI. Type hints without checking are just comments.
