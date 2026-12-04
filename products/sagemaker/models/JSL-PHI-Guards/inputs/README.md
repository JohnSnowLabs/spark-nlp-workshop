## Input Format

All requests are JSON (`application/json`) and go to the `/invocations` endpoint of the container: one request in `invoke_endpoint` for a real-time endpoint, or one file for each request in a batch transform job. Every request has a list of `docs`; the `model` field decides what runs:

| `model` | Runs |
|---|---|
| `phi-guard-small` (PHI Guard Small), `phi-guard-nano` (PHI Guard Nano), `phi-guard-v0.7` (PHI Guard v0.7) or `phi-guard-v0.7-fast` (PHI Guard v0.7 Fast) | one guard |
| `phi-guard-ensemble` | the ensemble: a guard and the decision score of every document, combined |

A body without `docs` answers `400` with the two accepted shapes.

---

### 1. Guard

Checks documents for protected health information. A guard reads whole documents and returns, for every document: the leak score (an identifier is still readable in a de-identified note), the harmful-leak score, the exposure level (0 to 6) and the raw-note score (a raw note, not yet de-identified, holds protected health information).

#### Example Payload
```json
{
    "model": "phi-guard-small",
    "docs": [
        {
            "id": "note-001",
            "text": "Pt [NAME] seen on [DATE] for chest pain. Troponin negative x2, ECG normal sinus rhythm. Discharged home on aspirin 81 mg daily."
        },
        {
            "id": "note-002",
            "text": "DISCHARGE SUMMARY\nPatient Maria Gonzalez, a [AGE]-year-old [GENDER], was admitted to [HOSPITAL] on [DATE] with chest pain and shortness of breath. Troponin was negative twice. Started on Lipitor 40 mg daily and aspirin 81 mg daily. Echocardiogram showed an ejection fraction of 55 percent. Follow up with cardiology in two weeks. Contact [PHONE] with any questions."
        },
        {
            "id": "raw-001",
            "text": "John Miller, 64, was seen on 2024-02-11 at St. Luke's for shortness of breath. Contact: 555-201-3344."
        }
    ]
}
```

#### Fields

| Field | Description |
|---|---|
| `model` | `phi-guard-small`, `phi-guard-nano`, `phi-guard-v0.7` or `phi-guard-v0.7-fast`. An unknown name answers `404` |
| `docs` | A list of documents (at least one). Each document has a unique `id` (any JSON value) and a `text` (a string) |

A document, together with the short text the guard adds to it, must fit 16,384 tokens for PHI Guard Small and 8,192 tokens for PHI Guard Nano. A longer one answers `422` with the reason. PHI Guard v0.7 and PHI Guard v0.7 Fast read long documents in parts.

---

### 2. Ensemble

Combines a guard and a decision score for every document, and routes every document: `leak` when both flag it, `review` when only one does, `clean` when neither does.

#### Example Payload
```json
{
    "model": "phi-guard-ensemble",
    "docs": [
        {
            "id": "note-001",
            "text": "Pt [NAME] seen on [DATE] for chest pain. Troponin negative x2, ECG normal sinus rhythm. Discharged home on aspirin 81 mg daily.",
            "decision_score": 0.0
        },
        {
            "id": "note-002",
            "text": "DISCHARGE SUMMARY\nPatient Maria Gonzalez, a [AGE]-year-old [GENDER], was admitted to [HOSPITAL] on [DATE] with chest pain and shortness of breath. Troponin was negative twice. Started on Lipitor 40 mg daily and aspirin 81 mg daily. Echocardiogram showed an ejection fraction of 55 percent. Follow up with cardiology in two weeks. Contact [PHONE] with any questions.",
            "decision_score": 0.9998
        }
    ]
}
```

#### Fields

| Field | Description |
|---|---|
| `model` | Always `phi-guard-ensemble` |
| `docs` | A list of documents as for a guard. Every document needs a `decision_score` (a number from 0 to 1). A document without it answers `400` |
| `guard` | Optional. The guard of the ensemble: `phi-guard-small` (default), `phi-guard-nano`, `phi-guard-v0.7` or `phi-guard-v0.7-fast` |
| `aggregation` | Optional. How the two scores are combined: `mean_logit` (default), `mean`, `min` or `max` |

The `decision_score` comes from **Medical Decision Model - Small** or **Medical Decision Model - Nano** (a separate listing): send the document with this request, and use `answers.leak.noul` of the response as its `decision_score`:

```json
{
    "model": "Medical-DM-Small",
    "state": "<the document>",
    "questions": {
        "leak": {
            "type": "noul",
            "instructions": "Does this de-identified document still contain any protected health information or personal identifier that was not removed (a real name, ID number, contact detail, date or location)?"
        }
    }
}
```

Use `"model": "Medical-DM-Nano"` with Medical Decision Model - Nano.

The decision scores of the example are the answers of Medical Decision Model - Small for the two notes.

---

### Important Notes:
- **Model Name Requirement:** Always set `"model"` to one of the names above: `phi-guard-small`, `phi-guard-nano`, `phi-guard-v0.7`, `phi-guard-v0.7-fast` or `phi-guard-ensemble`
- **Text to send:** Send de-identified (masked) or raw documents. Do not send an obfuscated copy (real identifiers replaced by realistic fake names, dates and numbers): it looks like real identifiers to the guards
- **Real-time Requests:** A real-time endpoint stops a request after 60 seconds. Send large requests as a batch transform job
- **Batch Transform:** Each input file is one request. Put one JSON body in each file
- **Patient Data:** The container does not log the content of requests
