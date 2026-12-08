# Reading the Error Log

The package writes every error it catches to the **TSANet Error** object (`tsanetconnect__TSANetError__c`). This page shows how to read it and how to tell current problems from old ones.

## Run the query

Open **Setup**, then the gear menu, **Developer Console**. In the Developer Console, open the **Query Editor** tab at the bottom, paste the query, and click **Execute**. Workbench works too.

```sql
SELECT CreatedDate, CreatedBy.Name, tsanetconnect__Context__c, tsanetconnect__Type__c,
       tsanetconnect__ErrorMessage__c, tsanetconnect__StackTrace__c,
       tsanetconnect__Case__c, tsanetconnect__TSANetCase__c
FROM tsanetconnect__TSANetError__c
ORDER BY CreatedDate DESC
LIMIT 200
```

To see one kind of error, add `WHERE tsanetconnect__Context__c = '<CONTEXT>'` before `ORDER BY`. The message field is long text, so you can't filter on it.

## Get a summary first

When there are many rows, start with this summary. It shows each kind of error, how many there are, and when each was first and last seen. Change `LAST_N_DAYS:7` to cover the period you care about.

```sql
SELECT tsanetconnect__Context__c, tsanetconnect__Type__c, CreatedById,
       COUNT(Id) rowCount, MIN(CreatedDate) firstSeen, MAX(CreatedDate) lastSeen
FROM tsanetconnect__TSANetError__c
WHERE CreatedDate = LAST_N_DAYS:7
GROUP BY tsanetconnect__Context__c, tsanetconnect__Type__c, CreatedById
ORDER BY MAX(CreatedDate) DESC
```

The query returns user Ids. To see who they are, run `SELECT Id, Name FROM User WHERE Id IN ('<id>', '<id>')` with the Ids it returned.

## What each field tells you

| Field | What it tells you |
|---|---|
| **Context** | Which part of the package failed. Look it up in [Troubleshooting](Troubleshooting). |
| **Type** | The kind of error, for example `System.NoAccessException` (a permission problem) or `System.CalloutException` (a call to TSANet failed). |
| **Error Message** | What went wrong, in the words of Salesforce or TSANet. |
| **Stack Trace** | Usually `(tsanetconnect)` or `(System Code)`. Salesforce hides the package's internal line numbers, so this field rarely helps on its own. |
| **Created By** | Who was running when it failed. See below. |
| **Case / TSANet Case** | The records involved, when the package knew them. |

## Who created the row

**Created By** is often the fastest clue:

- **The integration user** means the scheduled sync or a webhook delivery from TSANet failed. Check the integration user's license and permissions first ([Diagnostic Queries](Diagnostic-Queries)).
- **An agent** means something that person did in the UI failed, such as searching for a partner or creating a collaboration request. Check that user's permission sets and email address.
- **A Site guest user** (for example "TSANetWebhook Site Guest User") means TSANet is still delivering to an old 2.13 webhook. See [TSANET_WEBHOOK_QUEUEABLE](Error-TSANET_WEBHOOK_QUEUEABLE).

## Separate history from current problems

A new install or an upgrade often logs dozens of errors on the first day while permissions and credentials are being set up. If a Context has no rows after that day, the cause was fixed during setup and needs nothing further. Work on the contexts whose **lastSeen** is recent.

Example summary from an upgraded sandbox, a week after the upgrade (identifying details removed):

| Context | Type | Rows | First seen | Last seen | Created by |
|---|---|---|---|---|---|
| `TSANET_NOTE_FEED_ITEM_ERROR` | `System.NoAccessException` | 33 | Day 1 | **Day 8** | Integration user |
| `TSANET_WEBHOOK_QUEUEABLE` | `WebhookProcessingError` | 23 | Day 1 | Day 2 | Site guest user |
| `TSANET_QUEUEABLE_JOB_ERROR` | `System.CalloutException` | 10 | Day 1 | Day 1 | Integration user |
| `SEARCH_TSANET_COMPANIES` | | 7 | Day 1 | Day 1 | An agent |
| `UPSERT_ERROR_LOG` | `Database.Error.INVALID_FIELD` | 16 | Day 1 | Day 1 | Integration user |
| `CREATE_TSANET_COLLABORATION_REQUEST` | | 5 | Day 1 | Day 1 | An agent |

Only the first row was still happening. The rest were setup history. The [case study](Case-Study-Errors-After-an-Upgrade) walks through this example.

## Tips

- **Time zones.** The Query Editor shows times in UTC, but exports and list views can use your own time zone. Say which one you used when you send times to TSANet.
- **Exports.** To send the log to TSANet, export the query results from Workbench as CSV. Remove customer data first (see [Reporting an Issue to TSANet](Reporting-an-Issue-to-TSANet)). An export may stop at a row limit, so check that it covers the dates you need.
- **One row per event.** Some errors log one row for every partner note or every sync run. A high count with the same message usually means one cause, not many.
