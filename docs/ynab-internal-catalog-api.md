# YNAB Internal Catalog API

The YNAB web app uses an internal API endpoint (`/api/v1/catalog`) that returns much richer data than the public API, including **payee renaming rules** (`be_payee_rename_conditions`).

## Endpoint

```
POST https://app.ynab.com/api/v1/catalog
```

## Key headers required

```
content-type: application/x-www-form-urlencoded; charset=UTF-8
x-requested-with: XMLHttpRequest
x-ynab-api-version: 2026-01-01
x-ynab-device-os: web
x-ynab-device-app-version: 26.75.1
x-session-token: <from browser session>
x-castle-request-token: <from browser session>
Cookie: _ynab_api_session=<session cookie>
```

## Request body

```
operation_name=syncFamilyData&request_data={"family_id":"<YOUR_FAMILY_ID>","starting_device_knowledge":0,"ending_device_knowledge":0,"device_knowledge_of_server":0,"schema_version":4,"schema_version_of_knowledge":4}
```

- `family_id`: found in the request payload (not the same as budget/plan ID)
- Setting all knowledge values to 0 returns the full dataset

## Response structure (`changed_entities`)

| Key | Description |
|---|---|
| `be_payees` | All payees: `id`, `name`, `internal_name`, `auto_detect_flag` |
| `be_payee_rename_conditions` | Renaming rules: `id`, `entities_payee_id`, `operator`, `operand`, `is_tombstone` |
| `be_accounts` | Accounts |
| `be_transactions` | All transactions |
| `be_scheduled_transactions` | Scheduled transactions |
| `be_monthly_subcategory_budgets` | Budget allocations |
| `be_master_categories` / `be_subcategories` | Category hierarchy |
| ... | (many more) |

## Writes: how the web app changes data

Captured from the web app's Network tab (Chrome, "Copy all as HAR") while doing single
operations by hand: matching an imported transaction with a user-entered one, unmatching it,
and merging two payees. Read-only observation; nothing here was sent from a script.

### The request

Every change goes through the same endpoint and operation as the read sync:

```
POST https://app.ynab.com/api/v1/catalog
content-type: application/x-www-form-urlencoded; charset=UTF-8

operation_name=syncBudgetData&request_data=<JSON>
```

`request_data`:

```json
{
  "budget_version_id": "uuid (the budget/plan)",
  "sync_type": "delta",
  "starting_device_knowledge": 0,
  "ending_device_knowledge": 1,
  "device_knowledge_of_server": 1234,
  "calculated_entities_included": false,
  "schema_version": 0,
  "schema_version_of_knowledge": 0,
  "changed_entities": {
    "be_transaction_groups": [ ... ],
    "be_payees": [ ... ]
  }
}
```

(numbers are examples). The client keeps its own knowledge counters; a sync with an empty
`changed_entities` is a plain poll, and the app polls often (`syncBudgetData`,
`syncCatalogData` with `user_id`, `syncFamilyData` with `family_id`).

**Writes send whole records, not diffs.** Each changed entity is sent with all its fields as
the client now holds them; there is no "match" or "merge" command. One user action can change
several records in one request.

One write was sent twice about a second apart, both answered 200, with the same
`changed_entities` and only the knowledge counters advanced: apparently a routine resend, so
the server must treat a full-record write as idempotent.

### Transaction records (`be_transaction_groups`)

```json
{
  "id": "uuid (same as the transaction id)",
  "be_transaction": { ...every field below... },
  "be_subtransactions": null
}
```

`be_transaction` fields, with the public API's name where it differs:

| Internal | Public API | Notes |
|---|---|---|
| `id` | `id` | |
| `is_tombstone` | `deleted` | |
| `entities_account_id` | `account_id` | |
| `entities_payee_id` | `payee_id` | `null` allowed |
| `entities_subcategory_id` | `category_id` | |
| `entities_scheduled_transaction_id`, `date_entered_from_schedule` | — | |
| `date`, `amount` | same | milliunits |
| `cash_amount`, `credit_amount`, `credit_amount_adjusted`, `subcategory_credit_amount_preceding` | — | calculated amounts; the client sends them too |
| `memo`, `check_number` | `memo` | |
| `cleared` | `cleared` | capitalized: `"Cleared"`, `"Uncleared"` |
| `accepted` | `approved` | |
| `flag` | `flag_color` | |
| `transfer_account_id`, `transfer_transaction_id`, `transfer_subtransaction_id` | same | |
| `matched_transaction_id` | same | read-only in the public API |
| `imported_payee`, `original_imported_payee`, `imported_date`, `provider_cleansed_payee`, `source`, `ynab_id` | `import_payee_name`, `import_payee_name_original`, (`import_id`) | bank-import data |
| `debt_transaction_type` | same | |

### Match (an imported transaction with a user-entered one)

One request with up to three records:

1. **The user-entered transaction survives**: `cleared: "Cleared"`, `accepted: true`, the
   import fields (`imported_payee`, `original_imported_payee`, `imported_date`, `ynab_id`,
   `source`) **copied from the import**, `matched_transaction_id` = the import. Its payee,
   category and transfer link are kept.
2. **The import is kept but hidden**: `entities_payee_id: null`, transfer fields `null`,
   `matched_transaction_id` = the user-entered one, import fields kept. Afterwards the public
   API no longer lists it; it shows the survivor with `matched_transaction_id` = the import.
3. If the import itself had been made a transfer (so YNAB had created a counterpart for it in
   the other account), that **counterpart is deleted** (`is_tombstone: true`) in the same
   request.

### Unmatch

One request with the two records of the pair, the reverse of the match, but lossy:

- the user-entered one: `cleared: "Uncleared"`, `accepted: false`, no `matched_transaction_id`,
  no import fields; payee and transfer link kept;
- the import: shown again with `cleared: "Cleared"`, `accepted: false`, import fields kept, but
  **no payee and no transfer**: whatever payee it had before the match is not restored.

### Merge payees ("combine")

One request:

- `be_payees`: the merged-away payee with `is_tombstone: true` (the record carries `name`,
  `internal_name`, `enabled`, `entities_account_id` for transfer payees,
  `rename_on_import_enabled` and the `auto_fill_*` fields);
- `be_transaction_groups`: every transaction of that payee, rewritten with the surviving
  payee's id, nothing else changed.

No `be_payee_rename_conditions` record is created: a later bank import with the old
descriptor can create the old payee again unless a rename rule is added separately.

### Public API equivalents

- **Match: none.** `matched_transaction_id` is read-only and there is no match endpoint. The
  only matching the public API does is implicit: creating a transaction with an `import_id`
  makes YNAB try to match it to a user-entered transaction (no `import_id`) in the same
  account, same amount, date within ±10 days.
- **Linking two existing imports as a transfer: not possible.** Setting one import's
  `payee_id` to the other account's transfer payee makes YNAB **create** a new counterpart in
  the other account (uncleared, no import id) instead of linking the existing import there.
  Workable recipe: set the transfer payee on one side through the API, then match the created
  counterpart with the existing import in the app (one match).
- **Merge payees: partly.** Moving the transactions (`PATCH` with the other `payee_id`) and
  renaming a payee work; deleting a payee and creating rename rules don't exist in the public
  API. The old payee stays, unused.

### Capturing writes safely

- Record only the action you want to learn: clear the Network log, do one action, stop.
- Chrome's "Copy all as HAR" from the Network tab includes the session headers
  (`x-session-token`, cookies) unless the sanitized export is used: treat the file like a
  password, keep it out of git, delete it once read.
- Response bodies were empty in the copied HAR; the requests were enough.
- Writing through this endpoint is undocumented and full-record: a wrong field silently
  changes data. Prefer the public API plus a click in the app.

## Payee rename conditions format

```json
{
  "id": "uuid",
  "entities_payee_id": "uuid → be_payees[].id",
  "is_tombstone": false,
  "operator": "Is | Contains",
  "operand": "raw bank string to match"
}
```

- `Is` → exact match (maps to LM "matches exactly")
- `Contains` → substring match (maps to LM "contains")
- `is_tombstone: true` → deleted rule, skip

## Authentication

**This endpoint does NOT accept the public YNAB API Bearer token.** Attempting to use `Authorization: Bearer <token>` returns:

```json
{"error":{"id":"invalid_session_token","message":"Unauthorized: missing, invalid, or expired authentication token"}}
```

Authentication is session-based (browser login), entirely separate from the public API's token system. You need:

- `x-session-token` header — obtained from a live browser session
- `_ynab_api_session` cookie — set by the YNAB web app after login
- `x-castle-request-token` header — a bot-detection token generated client-side

There is no known way to obtain these programmatically without a browser (headless or real). Options:

| Approach | Notes |
|---|---|
| Manual DevTools capture | One-time, session expires — good enough for a migration |
| Headless browser (Playwright/Puppeteer) | Requires storing YNAB password, not just an API token |
| Public YNAB API | Does not expose payee renaming rules at all |

For a one-time migration, capturing the request from DevTools is the practical path.

## How to obtain a fresh session

1. Open browser DevTools → Network tab
2. Log in to app.ynab.com
3. Filter requests for `catalog`
4. Copy the request as cURL (right-click → Copy → Copy as cURL)
5. Extract `_ynab_api_session` cookie and `x-session-token` header
6. Sessions expire — re-capture when needed

## Migration use case

514 active payee rename conditions found in the exported data (`data/tmp/ynab-catalog.json`).
These can be used to create equivalent LM rules:
- Condition: payee name `contains`/`matches exactly` → `operand`
- Action: set payee name → looked up from `be_payees` via `entities_payee_id`

**To do:** Check if LM API supports creating rules programmatically; if not, rules must be created manually or via browser automation.
