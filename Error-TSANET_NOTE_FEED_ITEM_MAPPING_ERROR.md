# Error: TSANET_NOTE_FEED_ITEM_MAPPING_ERROR, "Error while parsing Rich Text Content"

## What you see

A row like this, logged when a new TSANet note is saved in Salesforce:

| Field | Value |
|---|---|
| Context | `TSANET_NOTE_FEED_ITEM_MAPPING_ERROR` |
| Error Message | `Error while parsing Rich Text Content: The markup in the document following the root element must be well-formed.` |
| Created By | the user whose transaction saved the note: the integration user for a sync or webhook, or the agent or automation user who acted on the case, for the refresh that follows the action |

Other notes on the same case usually post to the Case feed with no error. The row doesn't say which note failed.

## What it means

The note itself synced: it is saved as a TSANet Note record and shows on the TSANet case. What failed is the post to the linked Case's feed. Salesforce got past its access checks and then rejected the post's text as malformed.

Before posting a note to the Case feed, the package cleans up the note's HTML so the feed can display it. In 2.14.0 that cleanup has a bug: when the note's HTML has a `<div>` with attributes, such as `<div style="...">`, the cleanup removes the opening tag but turns the closing `</div>` into `</p>`. That leaves a closing tag with nothing to close, and Salesforce rejects the post.

Notes built from styled HTML are the ones affected, most often emails: footers, signatures and quoted replies tend to carry styled `<div>` blocks. Plain-text notes, and HTML without styled `<div>` blocks, post normally.

**This is not a permissions problem.** Don't change permissions, licenses or sharing for it.

## Find the note that failed

Notes whose feed post failed have no feed post recorded. This lists today's notes that should have posted and didn't:

```sql
SELECT Name, tsanetconnect__TSANetCase__c, tsanetconnect__CreatorName__c,
       tsanetconnect__CreatedAt__c, CreatedDate
FROM tsanetconnect__TSANetNote__c
WHERE tsanetconnect__isCaseFeed__c = true
AND tsanetconnect__FeedItemId__c = null
AND tsanetconnect__TSANetCase__r.tsanetconnect__Case__c != null
AND tsanetconnect__CreatedAt__c = TODAY
ORDER BY CreatedDate DESC
```

`TODAY` is in your own time zone, while the package counts days in UTC, so a note from near midnight can be missing from the list or listed without having been eligible. Match a note's **CreatedDate** to the error row's time. A note on this list with no matching error row may have failed for another reason; see [TSANET_NOTE_FEED_ITEM_ERROR](Error-TSANET_NOTE_FEED_ITEM_ERROR).

## What to do

There is nothing to fix in your org. Until the fix ships:

- Tell agents that the note is on the TSANet case record even though it isn't in the Case feed.
- Expect the same error for other notes built from styled HTML, for example a forwarded or copied email.
- If your own automation turns emails or comments into TSANet notes, you may see it often. Sending plain text instead of HTML avoids it.

The package posts only notes created that same day (UTC), so notes that failed before the fix won't be added to the feed afterward.

## Known issue

<!-- PROVISIONAL(tsanetgit/SFDC_App#249): describes the 2.14.0 sanitizer; when #249 closes, update this page to match the fix. -->
Tracked in [#249](https://github.com/tsanetgit/SFDC_App/issues/249). If you see this error with a note whose HTML has no `<div>` blocks, report it with the error row and the note's HTML, with any customer data removed (see [Reporting an Issue to TSANet](Reporting-an-Issue-to-TSANet)).
