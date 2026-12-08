# Problems With No Error Row

Some problems log nothing in Salesforce, either because the failure happens before anything reaches your org or because the package skips a step quietly. This page covers the common ones.

## Partner requests or notes never arrive, or arrive late

**Likely cause:** webhook deliveries from TSANet are failing. A delivery that fails authentication never reaches Salesforce, so nothing is logged in your org.

**Tell-tale sign:** records still arrive, but only every 15 minutes. That is the scheduled sync catching up, which points at the webhook rather than the connection.

**Check:**

1. The webhook record ([Diagnostic Query 7](Diagnostic-Queries)): **Active**, both event types selected, Callback URL on your My Domain URL.
2. The External Client App: Client Credentials flow enabled, **Run As** set to the integration user.
3. The integration user is active ([Diagnostic Query 1](Diagnostic-Queries)).
4. Ask TSANet for the delivery status of your Webhook Id. TSANet can see each delivery attempt and its result.

## Partner notes sync but never appear on the Case feed

**Likely causes**, in order:

1. The note was created on an earlier day. The package posts to the Case feed only notes created that same day, so notes from before a fix, or pulled in by a full sync, are not posted. They stay on the TSANet case record.
2. The collaboration case isn't linked to a Salesforce Case yet.
3. The integration user can't create Cases. The package checks for Case create before it posts, and skips the post without logging anything when the check fails. See [Diagnostic Query 3](Diagnostic-Queries).
4. If rows are logged with `TSANET_NOTE_FEED_ITEM_ERROR`, see [that page](Error-TSANET_NOTE_FEED_ITEM_ERROR).

## Is Connected is unchecked on the credential record

The record never connected, or TSANet rejected its credentials and the package disconnected it. See [TSANET_ACCOUNT_SYNC](Error-TSANET_ACCOUNT_SYNC) and the "Unauthorized" section of [TSANET_QUEUEABLE_JOB_ERROR](Error-TSANET_QUEUEABLE_JOB_ERROR).

## No TSANetScheduledJob jobs in Setup, Scheduled Jobs

The credential never connected, or an authentication failure stopped the jobs. Fix the cause, then, as the integration user, uncheck and re-check **Is Primary** on the credential record, saving each time.

## Problems only TSANet can see

Some failures happen entirely on TSANet's side and never touch your org. Ask TSANet to check its side when:

- you removed an old 2.13 webhook and want to know that TSANet stopped delivering to it;
- TSANet tells you your API account is still logging in with a username and password. Version 2.14 never does that, so another org (often a second sandbox, or production not yet upgraded) is still running 2.13. Upgrade that org, or abort its TSANet scheduled jobs if it is no longer used;
- partner requests are not arriving and your webhook setup checks out.

## Anything else

Capture a debug log while you reproduce the problem. See [Capturing a Debug Log](Capturing-a-Debug-Log).
