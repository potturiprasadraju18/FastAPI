# Pydantic & `pydantic-settings` — Deep Dive Study Notes

**Pydantic** is a Python data validation, parsing, and serialization library powered by Python type hints. In **FastAPI**, Pydantic is the backbone that validates incoming JSON request bodies, query/path inputs, response payloads, and application configuration.

---

## 1. Core `BaseModel` & `Field` Constraints

A Pydantic model inherits from `BaseModel`. You declare expected types and constraints using standard Python type hints and `Field(...)`.

* **Type Coercion (Parsing):** By default, Pydantic coerces compatible values (for example, turning `"42"` into `42` for an `int` field) and raises a `ValidationError` if conversion is impossible or a constraint fails.
* **`Field(...)`:** Adds constraints (`min_length`, `gt`, `ge`, `lt`, `le`, `pattern`), descriptions, defaults, and aliases.

```python
from datetime import datetime, timezone
from pydantic import BaseModel, ConfigDict, Field, computed_field, field_serializer, field_validator, model_validator


class ProductCreate(BaseModel):
  model_config = ConfigDict(
      str_strip_whitespace=True,
      extra="forbid",  # Reject unexpected fields in payload
  )

  sku: str = Field(min_length=4, max_length=20, pattern=r"^[A-Za-z0-9_-]+$")
  name: str = Field(min_length=2, max_length=120)
  price: float = Field(gt=0, description="Unit price in USD")
  discount_price: float | None = Field(default=None, gt=0)
  quantity: int = Field(default=1, ge=0)
  tags: list[str] = Field(default_factory=list, max_length=10)
  created_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))

  @field_validator("sku")
  @classmethod
  def normalize_sku(cls, value: str) -> str:
    return value.upper()

  @field_validator("tags")
  @classmethod
  def clean_tags(cls, tags: list[str]) -> list[str]:
    # Deduplicate while preserving order, stripping blanks
    seen: list[str] = []
    for tag in tags:
      cleaned = tag.strip().lower()
      if cleaned and cleaned not in seen:
        seen.append(cleaned)
    return seen

  @model_validator(mode="after")
  def validate_discount_against_price(self) -> "ProductCreate":
    if self.discount_price is not None and self.discount_price >= self.price:
      raise ValueError("discount_price must be less than price")
    return self

  @computed_field
  @property
  def effective_unit_price(self) -> float:
    return self.discount_price if self.discount_price is not None else self.price

  @computed_field
  @property
  def line_total(self) -> float:
    return round(self.effective_unit_price * self.quantity, 2)

  @field_serializer("created_at")
  def serialize_created_at(self, dt: datetime) -> str:
    return dt.astimezone(timezone.utc).isoformat()
```

---

## 2. Field Validators vs. Model Validators vs. Computed Fields

| Feature | When It Runs | Best Use Case |
| :--- | :--- | :--- |
| **`@field_validator`** | On a single field (or list of fields), before or after coercion | Normalizing casing/whitespace, format checks, per-field rules |
| **`@model_validator(mode="after")`** | After individual fields are validated on the model instance | Cross-field rules (e.g., `password == confirm_password`, date/price bounds) |
| **`@computed_field`** | Dynamically computed from existing fields/properties | Derived values included automatically in `.model_dump()` / JSON output |

---

## 3. Serialization (`model_dump` & `model_dump_json`)

Pydantic makes converting models to Python dicts or JSON strings explicit and controllable:

```python
item = ProductCreate(
    sku="kb-mech-01",
    name="Mechanical Keyboard",
    price=100.0,
    discount_price=80.0,
    quantity=2,
    tags=["Keyboards", "keyboards", "Desk"],
)

# Full dictionary (includes @computed_field values)
full_dict = item.model_dump()

# JSON string
json_str = item.model_dump_json(indent=2)

# Exclude None fields or include only explicitly provided fields (great for PATCH updates)
patch_dict = item.model_dump(exclude_none=True, exclude_unset=True)
```

---

## 4. `pydantic-settings`: Configuration & Environment Variables

`pydantic-settings` provides `BaseSettings` to load, type-check, and validate environment variables and `.env` files at startup.

### Casing Rule (`.env` vs. Python Class)
* **In `.env` / OS environment:** Write keys in **UPPERCASE** (`DATABASE_URL`, `SECRET_KEY`, `DEBUG`).
* **In `Settings(BaseSettings)`:** Write Python attributes in **lowercase** (`database_url`, `secret_key`, `debug`).
* Because `case_sensitive` defaults to `False` in `BaseSettings`, `DATABASE_URL` in `.env` automatically maps to `database_url` on `Settings`.
* Use `SecretStr` for sensitive tokens/keys so they are masked (`**********`) in logs/prints unless you explicitly call `.get_secret_value()`.

### Example `.env` File (Add `.env` to `.gitignore`)

```env
APP_NAME="Inventory Service"
ENVIRONMENT="dev"
DEBUG=true
PORT=8000
DATABASE_URL="postgresql+asyncpg://app_user:secret@localhost:5432/inventory_db"
SECRET_KEY="replace-with-a-long-random-secret-key"
ALLOWED_ORIGINS='["http://localhost:3000","http://localhost:5173"]'
```

### Example `config.py`

```python
from functools import lru_cache
from typing import Literal
from pydantic import Field, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
  model_config = SettingsConfigDict(
      env_file=".env",
      env_file_encoding="utf-8",
      extra="ignore",
  )

  app_name: str = "FastAPI Service"
  environment: Literal["dev", "staging", "prod"] = "dev"
  debug: bool = False
  port: int = Field(default=8000, ge=1, le=65535)
  database_url: str
  secret_key: SecretStr
  allowed_origins: list[str] = Field(default_factory=lambda: ["http://localhost:3000"])


@lru_cache
def get_settings() -> Settings:
  return Settings()
```

### Using `Settings` in FastAPI (`main.py`)

```python
from config import Settings, get_settings
from fastapi import Depends, FastAPI, HTTPException

app = FastAPI()


@app.post("/products", status_code=201)
def create_product(
    payload: ProductCreate,
    settings: Settings = Depends(get_settings),
):
  if payload.line_total <= 0:
    raise HTTPException(status_code=400, detail="Invalid order total")

  return {
      "app": settings.app_name,
      "environment": settings.environment,
      "product": payload.model_dump(),
      # Only call .get_secret_value() when an external client/signer actually needs the raw secret
      "secret_configured": bool(settings.secret_key.get_secret_value()),
  }
```

---

## 5. Quick Practice Checklist

* [ ] Validate a `UserRegister` model with `password` and `confirm_password` matching via `@model_validator(mode="after")`.
* [ ] Test passing `"not-a-number"` to an `int` field and inspect the `ValidationError` message.
* [ ] Create a `.env` file with uppercase keys and confirm `BaseSettings` maps them to lowercase Python attributes.
* [ ] Verify `str(settings.secret_key)` hides the secret value while `settings.secret_key.get_secret_value()` returns the string.
