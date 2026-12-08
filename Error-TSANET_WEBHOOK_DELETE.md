# Error: TSANET_WEBHOOK_DELETE

## What you see

A row with Context `TSANET_WEBHOOK_DELETE`, created by the user who deleted a TSANet Webhook record. A common message is `You don't have read permissions on the User External Credential object.`

## What it means

When a webhook record is deleted, the package asks TSANet, in the background and as the user who deleted it, to remove the matching subscription. That request failed. The Salesforce record is gone either way, but TSANet may still have the subscription and keep delivering to it.

The User External Credential message means the deleting user couldn't call TSANet.

## What to do

Send TSANet the **Webhook Id** from the row and the Callback URL's domain, and ask them to remove that subscription.

Do the same if:

- the deleted record had no Webhook Id, or its Callback URL did not end in `/services/apexrest/tsanetconnect/webhook` (the package made no call to TSANet in that case);
- rows created by a Site guest user keep appearing after the delete (see [TSANET_WEBHOOK_QUEUEABLE](Error-TSANET_WEBHOOK_QUEUEABLE));
- the record was deleted earlier and you no longer have the Webhook Id. TSANet can find the subscription from your company.

## Next time

Before deleting a webhook record, check that you can search for a partner company from a Case. If you can, the delete request to TSANet will work too.
