# Troubleshooting

Most problems with TSANet Connect leave a record in the package's error log, the `TSANetError__c` object. Each row has a **Context** that names the part of the package that failed. Work through the steps below in order.

## The method

1. **Read the error log.** Run the query in [Reading the Error Log](Reading-the-Error-Log).
2. **Group the rows by Context and find the newest row of each.** A new install or upgrade usually leaves a burst of errors from setup day. Errors that stopped on their own are history. The contexts that are still appearing today are the ones to work on.
3. **Note who created each row.** The Created By user tells you which path failed: the integration user (scheduled sync or webhook delivery), an agent (something they did on a Case), or a Site guest user (a leftover 2.13 webhook).
4. **Open the page for each Context that is still appearing**, using the table below. Each page shows what the row looks like, what it means, how to fix it and how to confirm the fix.
5. **Confirm the fix by the result, not only by the errors stopping.** Some problems stop logging errors without being fixed. Each error page says what a working result looks like.

To work through this with an AI assistant, load TSANet's skill for the app: see [Using an AI Assistant](Using-an-AI-Assistant). If nothing is logged but something is still wrong, see [Problems With No Error Row](Problems-With-No-Error-Row). If you are stuck, see [Reporting an Issue to TSANet](Reporting-an-Issue-to-TSANet).

## Errors by Context

| Context | Typical message | What it usually means | Page |
|---|---|---|---|
| `TSANET_NOTE_FEED_ITEM_ERROR` | No access to entity | Partner notes sync but can't be posted to the Case feed | [Open](Error-TSANET_NOTE_FEED_ITEM_ERROR) |
| `TSANET_NOTE_FEED_ITEM_MAPPING_ERROR` | Error while parsing Rich Text Content... | A note with styled HTML couldn't be posted to the Case feed (known 2.14.0 issue) | [Open](Error-TSANET_NOTE_FEED_ITEM_MAPPING_ERROR) |
| `TSANET_WEBHOOK_QUEUEABLE` | TSANet Connect is not configured... | An old 2.13 webhook is still subscribed, or the credential isn't usable | [Open](Error-TSANET_WEBHOOK_QUEUEABLE) |
| Any (often `TSANET_QUEUEABLE_JOB_ERROR` or `TSANET_WEBHOOK_QUEUEABLE`) | You don't have read permissions on the User External Credential object | The user making the call is missing a permission set | [Open](Error-User-External-Credential-Permission) |
| `SEARCH_TSANET_COMPANIES` | We couldn't access the credential(s)... | An agent can't search for partner companies | [Open](Error-SEARCH_TSANET_COMPANIES) |
| `CREATE_TSANET_COLLABORATION_REQUEST` | Invalid email address... | The case owner's email isn't on your registered domain | [Open](Error-CREATE_TSANET_COLLABORATION_REQUEST) |
| `UPSERT_ERROR_LOG` | Upsert FAILED on ... | A TSANet record couldn't be saved in Salesforce | [Open](Error-UPSERT_ERROR_LOG) |
| `TSANET_QUEUEABLE_JOB_ERROR` | Unexpected character ('<' ... or Unauthorized | The scheduled sync got a bad response, or TSANet rejected the credentials | [Open](Error-TSANET_QUEUEABLE_JOB_ERROR) |
| `TSANET_ACCOUNT_SYNC` | varies | The credential record couldn't connect | [Open](Error-TSANET_ACCOUNT_SYNC) |
| `TSANET_WEBHOOK_REGISTER` | varies | Saving a new TSANet Webhook failed | [Open](Error-TSANET_WEBHOOK_REGISTER) |
| `TSANET_WEBHOOK_DELETE` | varies | Deleting a webhook didn't remove TSANet's subscription | [Open](Error-TSANET_WEBHOOK_DELETE) |

## Before you change anything

- Make changes in a sandbox first when you can.
- The [Diagnostic Queries](Diagnostic-Queries) are read-only. Run them before and after a fix so you can compare.
- Several fixes refer to steps in the [Package Configuration](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration) guide on GitBook.
