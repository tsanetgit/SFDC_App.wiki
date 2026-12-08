# Error: TSANET_NOTE_FEED_ITEM_ERROR, "No access to entity"

## What you see

One row each time a partner adds a note to a collaboration case:

| Field | Value |
|---|---|
| Context | `TSANET_NOTE_FEED_ITEM_ERROR` |
| Type | `System.NoAccessException` |
| Error Message | `No access to entity` |
| Stack Trace | `(System Code)` |
| Created By | the integration user |

Agents may also report that partner notes are on the TSANet case record but never show up in the Case feed.

## What it means

The note itself synced: it is saved as a TSANet Note record. What failed is the next step, posting the note to the linked Case's feed. Case feed posts are Chatter posts (the FeedItem object), and the integration user has no access to them.

The usual reasons:

- The integration user has a **Salesforce Integration** license instead of a full **Salesforce** license.
- The integration user's profile has the **Chatter Internal User** permission turned off. This is common on API-only profiles.

## How to fix it

On the integration user:

1. **Give it a full Salesforce license**, as [Package Configuration, Step 1](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration) requires.
2. **Turn on Chatter Internal User**, on its profile or in an extra permission set.
3. **Give it Create on Case**, on its profile or in a permission set. The package checks for Case create before it posts to the feed, and the `TSANet Integration User Access` permission set grants Case read only.
4. Keep `TSANet Integration User Access` assigned.

Use [Diagnostic Queries](Diagnostic-Queries) 1, 3 and 4 to check each of these before and after.

> **Do all of steps 2 and 3, not just one.** With Chatter but without Case create, this error stops, but notes still don't reach the Case feed and nothing is logged. It can look fixed when it isn't.

## How to confirm the fix

1. Have the partner add a **new** note to an open collaboration case that is linked to a Salesforce Case. In a test environment, if TSANet set up a partner test company for you, you can play the partner yourself in the TSANet web app.
2. Check the linked Case's feed for a new post titled `TSANet Note - ` followed by the note's token, starting "Note Details".
3. Run the error log query. There should be no new `TSANET_NOTE_FEED_ITEM_ERROR` row.

The package posts only notes created that same day (UTC), so notes that failed before the fix are not added afterward. They stay visible on the TSANet case record.

## If it still fails

Capture a debug log on the integration user while the partner adds a new note (see [Capturing a Debug Log](Capturing-a-Debug-Log)), and send it to TSANet with the results of Diagnostic Queries 1 to 4.

## Known issue

<!-- PROVISIONAL(tsanetgit/SFDC_App#243): describes 2.14.0 behavior; when #243 closes, update this page to match the fix. -->
In 2.14.0, when the integration user can't create feed posts, the package should skip the post quietly. Instead it logs this error, because it checks field access before its own permission check. Tracked in [#243](https://github.com/tsanetgit/SFDC_App/issues/243). The fix above is still what makes feed posts work.
