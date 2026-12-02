# schema-inference

Infer deterministic JSON Schema (Draft 2020-12) from JSON records or CSV rows. Merges every record into one schema with explicit rules for nullability, types, and required keys.

## Problem

Teams receiving JSON exports or CSV files often lack schemas to validate deliveries. Manually authoring them is error-prone, and existing inference tools often use the first record as the sole source of truth or cast identifiers like "007" into integers incorrectly. This utility merges all records into a single, deterministic schema.

## Installation

```bash
pip install "git+https://github.com/Trysac/u164-schema-inference"
```

## Usage

```python
from schema_inference import infer_json

records = [{"id": 1, "tag": "test"}, {"id": 2}]
schema = infer_json(records)
# Output includes $schema and properties
print(schema["required"])  # ['id']
```

## Public API

- `infer_json(records, *, max_records=100000, max_depth=32, max_properties=1000)`: Infers from an iterable.
- `infer_csv(rows, *, null_tokens=frozenset({'', 'NA', 'N/A', 'null', 'NULL'}), max_records=100000)`: Infers from CSV rows.
- `infer_value(value, *, max_depth=32)`: Schema for a single value.
- `merge_schemas(a, b)`: Merges two schemas.
- `SchemaInferenceError`: Exception with code `invalid_value`, `too_deep`, `too_many_records`, `too_many_properties`, `invalid_input`.

## Why not genson

Genson does not support explicit CSV typing that preserves identifiers as strings (e.g., "007"), lacks precise format detection for RFC 3339, and produces output that varies with key insertion order.

## Security

See [docs/SECURITY.md](docs/SECURITY.md).
