# Reporting an Issue to TSANet

If the pages in this wiki don't solve the problem, send TSANet the information below. A complete report usually saves a round of questions.

## Where to report

- **Package bugs and feature requests:** open an issue at [github.com/tsanetgit/SFDC_App/issues](https://github.com/tsanetgit/SFDC_App/issues). Search the existing issues first; your problem may already be known.
- **Anything with private details:** the issue tracker is **public**. If your report needs details you can't post publicly, contact your TSANet representative, or open an issue without those details and ask for a private channel.

## What to include

1. **Package version:** Setup, Installed Packages, TSANet Connect, Version Number.
2. **Org type:** sandbox or production, and whether the sandbox was recently refreshed.
3. **What you expected and what happened**, in a sentence or two.
4. **The error summary:** the output of the summary query in [Reading the Error Log](Reading-the-Error-Log), with first and last seen for each Context.
5. **One full row for each Context that is still happening:** Created Date, Created By (the type of user is enough: integration user, agent, Site guest user), Context, Type, Error Message and Stack Trace.
6. **Your time zone**, if the times come from an export or a list view.
7. **Results of [Diagnostic Queries](Diagnostic-Queries) 1 to 6**, and 8 for feed post errors.
8. **What changed recently:** an upgrade, a sandbox refresh, new users, permission changes.
9. **A debug log**, if you captured one ([Capturing a Debug Log](Capturing-a-Debug-Log)), with the time of the error row it matches.

## Remove before sending

Error messages and debug logs can contain case content and customer details. Before you send anything, and always before posting on GitHub, remove:

- customer names, email addresses and phone numbers;
- case summaries, descriptions and note text;
- serial numbers and other customer identifiers;
- your org Id, user Ids and record Ids, unless TSANet asks for them privately;
- any secret or token. A client secret or Consumer Secret must never be sent at all.

Keep the Context, Type and the error message's structure, and replace the details with placeholders, for example `<customer name>`.
