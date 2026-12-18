# YouTube Pydantic

A beginner-friendly Pydantic v2 project that demonstrates data validation and type coercion in Python. The examples are organized in `main.ipynb` and cover basic models, invalid input handling, field constraints, and model serialization.

## Features

- **Basic models:** Define typed data structures with `BaseModel`.
- **Automatic conversion:** Convert compatible values, such as `"101"` to `int`.
- **Validation errors:** Catch and inspect errors with `ValidationError`.
- **Field constraints:** Validate string length and numeric ranges with `Field`.
- **Serialization:** Convert a model to a Python dictionary with `model_dump()`.

## Requirements

- Python 3.14 or newer
- Pydantic 2.14 or newer
- Jupyter/IPython
- [uv](https://docs.astral.sh/uv/) for environment and dependency management

## Installation

From the project directory:

```powershell
uv sync
```

This creates the local `.venv` environment and installs the dependencies listed in `pyproject.toml`.

## Running the Notebook

Activate the environment:

```powershell
.venv\Scripts\Activate.ps1
```

Start Jupyter Notebook:

```powershell
jupyter notebook main.ipynb
```

Run each cell in order, or use the VS Code Jupyter notebook interface.

## Examples

### 1. Create a typed user model

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    is_active: bool = True

user = User(id="101", name="Pavi")

print(user)
# id=101 name='Pavi' is_active=True

print(type(user.id), user.id)
# <class 'int'> 101

print(user.model_dump())
# {'id': 101, 'name': 'Pavi', 'is_active': True}
```

Pydantic validates the supplied values and converts `"101"` to an integer.

### 2. Handle invalid product data

```python
from pydantic import BaseModel, ValidationError

class Product(BaseModel):
    id: int
    price: float
    in_stock: bool

try:
    product = Product(id="A1", price="free", in_stock="yes")
except ValidationError as error:
    print(error)
```

This example reports separate validation errors for `id` and `price` when their values cannot be converted to the required types.

### 3. Apply field constraints

```python
from pydantic import BaseModel, Field, ValidationError

class SignUp(BaseModel):
    username: str = Field(min_length=3, max_length=12)
    age: int = Field(ge=18, le=60)
    score: float = Field(default=0.0, ge=0, le=100)

try:
    SignUp(username="ai", age=15, score=150)
except ValidationError as error:
    print(error)
```

The constraints enforce:

- `username`: between 3 and 12 characters
- `age`: at least 18 and no more than 60
- `score`: at least 0 and no more than 100
- `score`: defaults to `0.0` when omitted

Invalid values cause Pydantic to collect all applicable errors and raise a `ValidationError`.

## Project Structure

```text
.
|-- main.ipynb       # Pydantic examples and validation demonstrations
|-- pyproject.toml   # Project metadata and dependencies
|-- uv.lock          # Locked dependency versions
|-- .venv/           # Local virtual environment
`-- README.md
```

## Key Pydantic Concepts

- `BaseModel`: defines a validated data model.
- Type annotations: specify the expected field types.
- `Field`: adds constraints and default values to fields.
- `ValidationError`: contains structured information about invalid input.
- `model_dump()`: exports model data as a dictionary.

## License

This project is for learning and experimentation.