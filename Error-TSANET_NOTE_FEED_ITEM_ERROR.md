# Error: TSANET_NOTE_FEED_ITEM_ERROR, "No access to entity"

## What you see

Rows like this, logged as new TSANet notes are saved in Salesforce:

| Field | Value |
|---|---|
| Context | `TSANET_NOTE_FEED_ITEM_ERROR` |
| Type | `System.NoAccessException` |
| Error Message | `No access to entity` |
| Stack Trace | `(System Code)` |
| Created By | the integration user |

Agents may also report that partner notes are on the TSANet case record but never show up in the Case feed.

## What it means

The note itself synced: it is saved as a TSANet Note record. What failed is the next step, posting the note to the linked Case's feed. Case feed posts are Chatter posts (the FeedItem object), and Salesforce refused the integration user access when the package tried to create one.

## What to check

Work through these on the integration user. Use [Diagnostic Queries](Diagnostic-Queries) 1, 3, 4 and 8 to check each one before and after a change.

1. **License.** It should have a full **Salesforce** license, as [Package Configuration, Step 1](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration) requires. A **Salesforce Integration** license doesn't include Chatter.
2. **Chatter.** If its profile or license has Chatter turned off, turn on **Chatter Internal User**, on the profile or in an extra permission set.
3. **Case object permissions.** It needs **Read and Create on Case**, on its profile or in a permission set. The package checks for Case create before it posts to the feed, and the `TSANet Integration User Access` permission set grants Case read only. If your own automation updates Case fields during the sync, it also needs Edit and access to those fields.
4. **Access to the Case records.** If your Case sharing is Private, the integration user may not be able to see the Cases it posts to. Share them with it, for example with a sharing rule on the relevant record types to a public group that contains the integration user. Diagnostic Query 8 checks access to one Case.
5. Keep `TSANet Integration User Access` assigned.

> **Do steps 2 and 3 together.** With Chatter but without Case create, this error stops, but notes still don't reach the Case feed and nothing is logged. It can look fixed when it isn't.

## How to confirm the fix

1. Have the partner add a **new** note to an open collaboration case that is linked to a Salesforce Case. In a test environment, if TSANet set up a partner test company for you, you can play the partner yourself in the TSANet web app.
2. Check the linked Case's feed for a new post titled `TSANet Note - ` followed by the note's token, starting "Note Details".
3. Run the error log query. There should be no new `TSANET_NOTE_FEED_ITEM_ERROR` row.

The package posts only notes created that same day (UTC), so notes that failed before the fix are not added afterward. They stay visible on the TSANet case record.

## If it still fails

We have seen this error continue with all of the checks above in place: a full license, Read, Create and Edit on Case, and a sharing rule. In that org the rows appeared when a case moved to Accepted, which the member's own automation did when an agent added a comment. That case is still being investigated; this page will be updated with the outcome.

If it happens to you, send TSANet:

- a debug log on the integration user captured while the failing step happens (see [Capturing a Debug Log](Capturing-a-Debug-Log)), with the time of the matching error row;
- the results of Diagnostic Queries 1 to 4 and 8;
- any flows, triggers or other automation of your own that run on Case, Case Comment or FeedItem, and the user each runs as.

## Known issue

<!-- PROVISIONAL(tsanetgit/SFDC_App#243): describes 2.14.0 behavior; when #243 closes, update this page to match the fix. -->
In 2.14.0, when the integration user can't create feed posts, the package should skip the post quietly. Instead it logs this error, because it checks field access before its own permission check. Tracked in [#243](https://github.com/tsanetgit/SFDC_App/issues/243). The checks above still apply.
