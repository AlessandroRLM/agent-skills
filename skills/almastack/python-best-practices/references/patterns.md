# Python patterns

Code examples for each rule in `SKILL.md`. They need Python 3.12 or later.

## Annotate everything

Precise annotations let the editor, the type checker and the next reader see a shape without tracing the code.

```python
from collections.abc import Callable

# Don't: the reader has to find every append to learn what an entry is
_registry: list = []

# Do: the shape is in the declaration
type Command = Callable[..., None]
_registry: list[tuple[str, str, Command]] = []
```

## Type checker before review

```bash
uvx ty check path/to/changed.py
```

```python
from astroid import nodes

# Don't: flag may be None; ty reports "value" is not an attribute of "None"
def grants_superuser(flag: nodes.NodeNG | None) -> bool:
    return flag.value is not False

# Do: narrow first
def grants_superuser(flag: nodes.NodeNG | None) -> bool:
    return not (isinstance(flag, nodes.Const) and flag.value is False)
```

## Dictionary dispatch

From the registry pattern in ArjanCodes' examples (`2025/registry`).

```python
from collections.abc import Callable

type Data = dict[str, str]
type Exporter = Callable[[Data], None]

def export_pdf(data: Data) -> None: ...
def export_csv(data: Data) -> None: ...

# Don't: every new format adds a branch
def export(data: Data, fmt: str) -> None:
    if fmt == "pdf":
        export_pdf(data)
    elif fmt == "csv":
        export_csv(data)
    else:
        raise ValueError(f"no exporter for {fmt}")

# Do: a new format adds an entry
EXPORTERS: dict[str, Exporter] = {"pdf": export_pdf, "csv": export_csv}

def export(data: Data, fmt: str) -> None:
    exporter = EXPORTERS.get(fmt)
    if exporter is None:
        raise ValueError(f"no exporter for {fmt}")
    exporter(data)
```

For a plugin system, where other files add entries, let each function register itself with a decorator and import every plugin module explicitly at startup. Self-registration hides what is registered and depends on import order, so it is not worth it for a closed set.

## Docstrings on reusable code

```python
from astroid import nodes

def keyword_names(call: nodes.Call) -> set[str | None]:
    """Return the names of the keyword arguments of a call.

    A ``**kwargs`` splat appears as None.
    """
    return {keyword.arg for keyword in call.keywords or ()}
```

The docstring states what the signature cannot: that None stands for a splat.
