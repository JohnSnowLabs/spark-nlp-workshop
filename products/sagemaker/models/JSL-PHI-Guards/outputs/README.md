## Output Format

Every request returns one JSON object. The object depends on what the request ran: a **guard** or the **ensemble**. The `model` field of the response names what ran.

In a batch transform job, the result of each input file is written to a file with the same name and the extension `.out` in the output folder.

---

### 1. Guard

**Fields:**

- **`model`** (string):
  The guard that ran: `"phi-guard-small"`, `"phi-guard-nano"`, `"phi-guard-v0.7"` or `"phi-guard-v0.7-fast"`.
- **`default_cutoff`** (float):
  The cutoff of the guard. A score at or above it is a positive `label`.
- **`results`** (array):
  One result for each document, in the order of the request. Each result has:
  - **`id`**: The `id` of the document.
  - **`score`** (float), **`logit`** (float), **`label`** (boolean): The leak score: the probability that the document still holds an identifier, its logit, and whether it reaches the cutoff.
  - **`cutoffs`** (object): The same decision for the cutoff of the guard, as `{"<cutoff>": boolean}`.
  - **`harmful_score`** (float), **`harmful_logit`** (float), **`harmful_label`** (boolean): The same three values for a harmful leak.
  - **`level`** (integer): The exposure level, from 0 to 6: the number of `level_scores` that are 0.5 or more.
  - **`expected_level`** (float): The sum of `level_scores`.
  - **`level_scores`** (array of 6 floats), **`level_logits`** (array of 6 floats): The score and the logit of each exposure level.
  - **`raw_score`** (float), **`raw_logit`** (float), **`raw_label`** (boolean): The raw-note score, its logit, and whether it is 0.5 or more.
- **`usage`** (object):
  - **`docs`** (integer): Number of documents.
  - **`windows`** (integer): Number of text windows read by PHI Guard v0.7 and PHI Guard v0.7 Fast. Always 0 for PHI Guard Small and PHI Guard Nano, which read whole documents.
  - **`ms`** (integer): Time to score the documents, in milliseconds.

An empty `text` is not read: its scores are 0 and its logits are -100.

**Example** (`"model": "phi-guard-small"`):

```json
{
  "model": "phi-guard-small",
  "default_cutoff": 0.5,
  "results": [
    {
      "id": "note-001",
      "score": 0.0,
      "logit": -12.4109,
      "label": false,
      "cutoffs": {
        "0.5": false
      },
      "harmful_score": 0.0,
      "harmful_logit": -12.4109,
      "harmful_label": false,
      "level": 0,
      "expected_level": 0.0001,
      "level_scores": [0.0001, 0.0, 0.0, 0.0, 0.0, 0.0],
      "level_logits": [-9.4346, -14.9198, -16.1181, -16.1181, -16.1181, -16.1181],
      "raw_score": 0.0,
      "raw_logit": -16.1264,
      "raw_label": false
    },
    {
      "id": "note-002",
      "score": 0.9997,
      "logit": 8.04,
      "label": true,
      "cutoffs": {
        "0.5": true
      },
      "harmful_score": 0.9932,
      "harmful_logit": 4.988,
      "harmful_label": true,
      "level": 1,
      "expected_level": 1.0007,
      "level_scores": [1.0, 0.0006, 0.0, 0.0, 0.0, 0.0],
      "level_logits": [13.6115, -7.3398, -11.7708, -16.1181, -16.1181, -16.1181],
      "raw_score": 0.9903,
      "raw_logit": 4.6299,
      "raw_label": true
    },
    {
      "id": "raw-001",
      "score": 1.0,
      "logit": 13.8087,
      "label": true,
      "cutoffs": {
        "0.5": true
      },
      "harmful_score": 1.0,
      "harmful_logit": 12.2995,
      "harmful_label": true,
      "level": 4,
      "expected_level": 3.9994,
      "level_scores": [1.0, 1.0, 1.0, 0.9994, 0.0, 0.0],
      "level_logits": [16.1181, 16.1181, 11.5914, 7.4146, -10.4737, -16.1181],
      "raw_score": 0.9999,
      "raw_logit": 9.5776,
      "raw_label": true
    }
  ],
  "usage": {
    "docs": 3,
    "windows": 0,
    "ms": 736
  }
}
```

---

### 2. Ensemble

**Fields:**

- **`model`** (string):
  Always `"phi-guard-ensemble"`.
- **`guard`** (string):
  The guard of the ensemble: `"phi-guard-small"`, `"phi-guard-nano"`, `"phi-guard-v0.7"` or `"phi-guard-v0.7-fast"`.
- **`aggregation`** (string):
  How the two scores were combined: `"mean_logit"`, `"mean"`, `"min"` or `"max"`.
- **`results`** (array):
  One result for each document, in the order of the request. Each result has:
  - **`id`**: The `id` of the document.
  - **`score`** (float), **`logit`** (float), **`label`** (boolean): The combined leak score of the guard and the decision score, its logit, and whether it is 0.5 or more.
  - **`harmful_score`** (float), **`harmful_logit`** (float), **`harmful_label`** (boolean): The same three values for a harmful leak.
  - **`decision`** (string): The route of the document: `"leak"` when the guard and the decision score both flag it, `"review"` when only one does, `"clean"` when neither does.
  - **`agreement`** (boolean): `true` when the guard and the decision score give the same answer.
  - **`members`** (object): The score of each member: **`guard_score`** (leak score of the guard), **`guard_harmful_score`** (harmful-leak score of the guard) and **`decision_score`** (the `decision_score` of the request).
  - **`level`** (integer), **`level_scores`** (array of 6 floats), **`raw_score`** (float): The exposure level, its scores and the raw-note score of the guard, as in the guard output.
- **`usage`** (object):
  - **`docs`** (integer): Number of documents.
  - **`windows`** (integer): Number of text windows read by the guard.
  - **`decision_calls`** (integer): Always 0: the decision scores come with the request.
  - **`ms`** (integer): Time of the request in milliseconds.

**Example:**

```json
{
  "model": "phi-guard-ensemble",
  "guard": "phi-guard-small",
  "aggregation": "mean_logit",
  "results": [
    {
      "id": "note-001",
      "score": 0.0,
      "logit": -10.8223,
      "label": false,
      "harmful_score": 0.0,
      "harmful_logit": -10.8223,
      "harmful_label": false,
      "decision": "clean",
      "agreement": true,
      "members": {
        "guard_score": 0.0,
        "guard_harmful_score": 0.0,
        "decision_score": 0.0
      },
      "level": 0,
      "level_scores": [0.0001, 0.0, 0.0, 0.0, 0.0, 0.0],
      "raw_score": 0.0
    },
    {
      "id": "note-002",
      "score": 0.9997,
      "logit": 8.2772,
      "label": true,
      "harmful_score": 0.9988,
      "harmful_logit": 6.7519,
      "harmful_label": true,
      "decision": "leak",
      "agreement": true,
      "members": {
        "guard_score": 0.9997,
        "guard_harmful_score": 0.9932,
        "decision_score": 0.9998
      },
      "level": 1,
      "level_scores": [1.0, 0.0006, 0.0, 0.0, 0.0, 0.0],
      "raw_score": 0.9905
    }
  ],
  "usage": {
    "docs": 2,
    "windows": 0,
    "decision_calls": 0,
    "ms": 418
  }
}
```

---

### Errors

A request that cannot be answered returns an HTTP status and a JSON body with the reason in `detail`. In a real-time call, `invoke_endpoint` raises a `ModelError` that holds the status and the body.

| Status | When |
|---|---|
| `400` | The body is not a JSON object, or it has no `docs`. `docs` is empty or a document has no string `text`. The ids of the documents are not unique. A document of an ensemble request has no `decision_score`, or it is not a number from 0 to 1. `guard` or `aggregation` is not one of the accepted values |
| `404` | The guard in `model` does not exist |
| `422` | A document, together with the short text the guard adds to it, does not fit PHI Guard Small (16,384 tokens) or PHI Guard Nano (8,192 tokens). `detail` names the document |
| `502`, `503`, `504` | PHI Guard Small or PHI Guard Nano gave an error, is not available, or did not answer in time |
