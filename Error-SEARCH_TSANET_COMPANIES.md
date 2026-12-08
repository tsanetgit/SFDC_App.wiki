# Error: SEARCH_TSANET_COMPANIES, "We couldn't access the credential(s)..."

## What you see

An agent searches for a partner company from a Case and gets an error. The error log shows:

| Field | Value |
|---|---|
| Context | `SEARCH_TSANET_COMPANIES` |
| Error Message | `We couldn't access the credential(s). You might not have the required permissions, or the external credential "<name>" might not exist.` |
| Created By | the agent |

## What it means

The partner search calls TSANet through the External Credential as the agent. That agent has no access to the External Credential.

## How to fix it

1. Assign `TSANet Connect Permissions (Employee)` to the agent, or `TSANet Connect Permissions (Admin)` to an admin.
2. If it still fails with the permission set assigned, check whether the agent's profile has read access on User External Credential.

## How to confirm the fix

Have the agent open a Case and search for a partner company again. Results mean the call works.

## If it still fails

Send TSANet the agent's profile name and the error row (see [Reporting an Issue to TSANet](Reporting-an-Issue-to-TSANet)).
