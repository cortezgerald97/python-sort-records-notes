# Ordered batch processing for Sort records with tie breakers

`batch.py` accepts an outer JSON array containing separate inputs. This is an extra level of nesting when `solve` itself accepts a list. It produces one result envelope per item, preserving input order and zero-based position.

```sh
python3 batch.py < samples/batch.json
```

The batch covers these three input/output pairs:

## Case 1

Input:
```json
[
  {
    "name": "B",
    "score": 2
  },
  {
    "name": "A",
    "score": 2
  },
  {
    "name": "C",
    "score": 3
  }
]
```

Result:
```json
[
  {
    "name": "C",
    "score": 3
  },
  {
    "name": "A",
    "score": 2
  },
  {
    "name": "B",
    "score": 2
  }
]
```

## Case 2

Input:
```json
[]
```

Result:
```json
[]
```

## Case 3

Input:
```json
[
  {
    "name": "Z",
    "score": 0
  }
]
```

Result:
```json
[
  {
    "name": "Z",
    "score": 0
  }
]
```

## Partial failures

Each successful item has `ok: true` and `result`. A failed item has `ok: false` and an exception type; later items still run. Exit status 1 means at least one item failed, while status 2 means the batch envelope itself was invalid. An empty outer array is a valid empty batch.

Sort by score descending, then name ascending. Python sorting is stable, so records with equal keys preserve their original relative order.

The implementation processes sequentially, avoiding shared-state concurrency and keeping output order predictable. Input is limited to one MiB and 1000 items; this version materializes all results in memory. The next lesson removes that whole-batch memory requirement with line-oriented processing.
