# Structured Output from LLMs: JSON Schemas and Pydantic Validation

**Date:** 2026-12-22 · **Category:** AI

## What it is
Instead of asking an LLM for free text and parsing it with regex, you describe the exact
shape you want as a **JSON Schema** and ask the model to answer in that shape. Your code
then **validates** the reply against the same schema before using it. In Python, a
Pydantic model is a convenient single source of truth for both steps.

## Why it matters
LLM output goes into databases, APIs and UI. One missing field or a made-up category value
can break a pipeline silently. A schema turns "the model usually does the right thing" into
a contract you can check, log and retry.

## Key points
- **Define the shape once.** A Pydantic class gives you type hints, validation rules
  (`Literal`, `Field(ge=1, le=5)`, `max_length`) and a JSON Schema via
  `model_json_schema()`.
- **Send the schema to the model.** Most LLM APIs accept a schema either as a tool
  definition or as a structured response format. Check your provider's docs for the
  exact parameter name, as it differs between providers.
- **Always validate anyway.** Even with schema support, validate on your side. It also
  catches business rules the schema cannot express well.
- **Use enums for categories.** `Literal["billing", "bug", ...]` stops the model inventing
  new labels like "urgent".
- **Make optional fields explicit** (`str | None = None`) so the model is not pushed to
  invent a value it does not know.
- **Retry with the error.** If validation fails, send the validation messages back and ask
  for a corrected answer. Cap retries (for example 2) and log failures.
- Keep schemas small and flat. Deeply nested schemas are harder for models to fill
  correctly and harder for you to debug.

## Example
```python
import json
from typing import Literal
from pydantic import BaseModel, Field, ValidationError

class Ticket(BaseModel):
    category: Literal["billing", "bug", "feature_request", "other"]
    priority: int = Field(ge=1, le=5)
    summary: str = Field(max_length=120)
    customer_email: str | None = None

schema = Ticket.model_json_schema()      # pass this to the LLM as the response format
print(json.dumps(schema["properties"]["priority"]))

def parse_reply(raw: str) -> Ticket | None:
    try:
        return Ticket.model_validate_json(raw)
    except ValidationError as e:
        for err in e.errors():           # in a real app, send these back for a retry
            print("  invalid:", err["loc"], err["msg"])
        return None

good = '{"category": "bug", "priority": 2, "summary": "Export to CSV crashes on empty table"}'
bad = '{"category": "urgent", "priority": 9, "summary": "App down"}'
print(parse_reply(good))
print(parse_reply(bad))
```
Output (Pydantic 2.13):
```
{"maximum": 5, "minimum": 1, "title": "Priority", "type": "integer"}
category='bug' priority=2 summary='Export to CSV crashes on empty table' customer_email=None
  invalid: ('category',) Input should be 'billing', 'bug', 'feature_request' or 'other'
  invalid: ('priority',) Input should be less than or equal to 5
None
```

## Takeaway
Treat LLM output like any untrusted input: define a schema, send it to the model, validate
every reply, and retry with the error messages when it does not match.
