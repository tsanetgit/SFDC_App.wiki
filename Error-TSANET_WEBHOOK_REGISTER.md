# Error: TSANET_WEBHOOK_REGISTER

## What you see

Saving a new TSANet Webhook record fails with an error on the form, and the same message is logged with Context `TSANET_WEBHOOK_REGISTER`.

## What it means

When you save a webhook record, the package registers a subscription with TSANet. It sends the Callback URL and the External Client App's Consumer Key and Secret, which TSANet uses to sign in to your org when it delivers events. Salesforce doesn't store the key and secret. That registration failed, and the message gives the reason from Salesforce or TSANet.

## How to fix it

If the message is `You don't have read permissions on the User External Credential object.`, the user saving the record can't call TSANet. Save it as an admin with `TSANet Connect Permissions (Admin)`.

Otherwise, check the External Client App and the webhook record against [Package Configuration, Step 3](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration):

1. **Client Credentials flow** is enabled on the External Client App.
2. **Run As** is set to the integration user.
3. The **Consumer Key** and **Consumer Secret** are copied exactly into the webhook's Client Id and Client Secret. Watch for extra spaces.
4. The **Callback URL** is your My Domain URL followed by `/services/apexrest/tsanetconnect/webhook`. Copy the My Domain URL from Setup, My Domain.

Then save the webhook record again.

## How to confirm the fix

The record saves and gets a **Webhook Id**. Have a partner add a note to a test case. It should arrive in Salesforce within seconds, not only at the next 15-minute sync.
