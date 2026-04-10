# Azure Logic Apps — Variant Integration

## Files
| File | Purpose |
|------|---------|
| `logicapp1-enqueue.json` | Logic App 1 ARM template — groups records by family_id and enqueues to Azure Storage Queue |
| `logicapp2-processor.json` | Logic App 2 ARM template — dequeues, calls Variant Creation, then Variant Value Creation with retry |
| `parameters.json` | Shared parameters file — fill in your values before deploying |

---

## Prerequisites
- Azure Storage Account with two queues created:
  - `variant-processing-queue` (main queue)
  - `variant-deadletter-queue` (dead-letter queue)
- API endpoints for Variant Creation and Variant Value Creation
- Azure Key Vault for secrets (recommended)

---

## Deploy via Azure CLI

### Step 1 — Create resource group (if needed)
```bash
az group create \
  --name rg-variant-integration \
  --location eastus
```

### Step 2 — Deploy Logic App 1 (Enqueue)
```bash
az deployment group create \
  --resource-group rg-variant-integration \
  --template-file logicapp1-enqueue.json \
  --parameters storageAccountName="YOUR_STORAGE_ACCOUNT" \
               storageAccountKey="YOUR_KEY" \
               queueName="variant-processing-queue"
```

### Step 3 — Deploy Logic App 2 (Processor)
```bash
az deployment group create \
  --resource-group rg-variant-integration \
  --template-file logicapp2-processor.json \
  --parameters @parameters.json
```

---

## Architecture

### Logic App 1 — Enqueue
```
HTTP Trigger (POST JSON array)
  └─ Parse JSON
      └─ Select unique family_ids
          └─ For Each family_id (sequential)
              ├─ Filter records for this family
              ├─ Select features array
              ├─ Compose queue message:
              │     {
              │       "family_id": "2CA1",
              │       "description_family": "Production Phase",
              │       "features": [
              │         { "feature_code": "2CA101", "description_feature": "..." },
              │         { "feature_code": "2CA102", "description_feature": "..." }
              │       ]
              │     }
              └─ Put message on queue (base64 encoded)
```

### Logic App 2 — Processor
```
Queue Trigger (peek-lock, polls every 30s)
  └─ Decode base64 + Parse JSON
      └─ API Call 1: POST /variants
         { family_id, description_family }
         → Response: { family_variant_id }  [retry: 3x exponential]
              └─ Set variable: familyVariantId
                  └─ For Each feature (sequential)
                      └─ API Call 2: POST /variant-values
                         { feature_code, description_feature, family_variant_id }
                         [retry: 4x exponential, 10s–1h]
                              ├─ Success → continue
                              └─ Failure → append to errors array

      ├─ No errors → Delete queue message ✓
      └─ Errors exist → Send to dead-letter queue → Delete original message
```

---

## Retry Policy Details

| Action | Retries | Type | Min Interval | Max Interval |
|--------|---------|------|-------------|-------------|
| Variant Creation | 3 | Exponential | 5s | 1 hour |
| Variant Value Creation | 4 | Exponential | 10s | 1 hour |

---

## Queue Message Schema

Messages placed on the queue by Logic App 1:

```json
{
  "family_id": "2CA1",
  "description_family": "Production Phase",
  "features": [
    {
      "feature_code": "2CA101",
      "description_feature": "C48 MY28 System Try"
    },
    {
      "feature_code": "2CA102",
      "description_feature": "C48 MY28 System Try batch"
    }
  ]
}
```

One message per unique `family_id`, so Variant Creation is called exactly once per family.

---

## Notes

1. **Concurrency** — both For Each loops use `"repetitions": 1` to ensure sequential processing.
2. **Peek-lock** — the queue trigger holds the message invisible until explicitly deleted, preventing duplicate processing.
3. **Dead-letter queue** — partial failures (some features succeed, some fail) are written to `variant-deadletter-queue` with full error details for reprocessing.
4. **API Key** — stored as a Key Vault secret reference in `parameters.json`. Never hardcode secrets in ARM templates.
5. **Queue encoding** — messages are base64-encoded before enqueue (Logic App 1) and decoded on dequeue (Logic App 2) to safely handle JSON payloads.
