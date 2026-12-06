# RIIV Part 1 feature files

This directory contains the full turn-level feature set for RIIV Part 1. It covers 218 participants and 2,322 turns and uses the original participant-disjoint PINet splits.

| Split | Participants | Turns |
| --- | ---: | ---: |
| Train | 174 | 1,832 |
| Validation | 22 | 227 |
| Test | 22 | 263 |

The archives contain pre-extracted numeric features, split membership, one-based turn numbers, pseudonymous participant IDs, and the original five personality reference scores. Raw recordings, transcripts, and timestamps are omitted. The feature vectors come from the original feature extraction.

Each NumPy archive can be loaded with `allow_pickle=False`. The [manifest](manifest.json) lists the files in each split, their sizes and SHA-256 checksums, and the label order.

| Array | Shape | Meaning |
| --- | --- | --- |
| `participant_id` | `[N]` | Pseudonymous participant ID within this feature release |
| `turn` | `[N]` | One-based turn number |
| `text_feature` | `[N, 768]` | Text vectors |
| `acoustic` | `[N, 768]` | Acoustic vectors |
| `visual` | `[F, 2048]` | Visual vectors concatenated across turns |
| `visual_offsets` | `[N + 1]` | Slice boundaries into `visual` |
| `label` | `[N, 5]` | Openness, conscientiousness, extraversion, agreeableness, neuroticism |

In the original feature file, the PINet `face` and `visual` arrays are numerically identical for every turn. The archives store those values once. For code that expects the original two fields, supply the corresponding visual slice to both inputs. Shards may split a participant's turns and all turns from a participant stay in the same train, validation, or test split.

Run this example from this directory to read the first training example:

```python
import json
from pathlib import Path

import numpy as np

manifest = json.loads(Path("manifest.json").read_text())
shard = manifest["splits"]["train"]["files"][0]["file"]
with np.load(shard, allow_pickle=False) as data:
    start, end = data["visual_offsets"][:2]
    first_turn = {
        "id": (str(data["participant_id"][0]), int(data["turn"][0])),
        "text_feature": data["text_feature"][0:1],
        "acoustic": data["acoustic"][0:1],
        "visual": data["visual"][start:end],
        "face": data["visual"][start:end],
        "label": data["label"][0],
    }
```
