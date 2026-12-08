# Error: CREATE_TSANET_COLLABORATION_REQUEST, "Invalid email address..."

## What you see

An agent tries to create a collaboration request and it fails. The error log shows:

| Field | Value |
|---|---|
| Context | `CREATE_TSANET_COLLABORATION_REQUEST` |
| Error Message | `Invalid email address: jane.doe@example.com.invalid. Reason: Email must be from the company domain: example.com` |
| Created By | the agent |

## What it means

TSANet accepts only email addresses on your company's registered domains, and the package sends the Case owner's email with the request.

An address ending in `.invalid` comes from a **sandbox refresh**: Salesforce adds `.invalid` to every user's email in a refreshed sandbox so that it can't email real people.

## How to fix it

- **In a sandbox:** correct the email address of each user who owns or submits TSANet cases (Setup, Users).
- **In production:** the user needs an email address on one of your registered domains. If your company uses another real domain, ask TSANet to add it to your company.

## How to confirm the fix

Have the agent create the collaboration request again. It should be sent, and a TSANet case record should be created.
