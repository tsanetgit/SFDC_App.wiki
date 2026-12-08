# Using an AI Assistant to Set Up and Troubleshoot

TSANet publishes an agent skill for the Salesforce app: `sfdc-app-deploy`, in the [`skills/sfdc-app-deploy`](https://github.com/tsanetgit/SFDC_App/tree/main/skills/sfdc-app-deploy) folder of this repository. Load it into an AI assistant, and the assistant can walk your admin through installing or upgrading the package, check your setup against the 2.14 requirements, and read your error log row by row, without a call with TSANet.

## What the skill is

A skill is a folder with a `SKILL.md` file and reference files. An assistant reads the skill's description to decide when it applies, and loads the full instructions only then. The format is an open standard ([agentskills.io](https://agentskills.io)) read by Claude and a growing list of other assistants, and nothing in this skill is specific to one assistant.

This one has:

| File | What it covers |
|---|---|
| `SKILL.md` | What 2.14 needs, in one screen; how to work through a problem; what never to share |
| `references/install-and-configure.md` | A fresh 2.14 install, step by step, with how to check each step |
| `references/upgrade-from-2-13.md` | Upgrading from 2.13: removing the old Site webhook, old jobs and username and password setup |
| `references/troubleshooting.md` | Every error Context the package logs, the read-only diagnostic queries, and the known 2.14 defects |

It holds the same knowledge as this wiki, written for an assistant, and its facts were checked against the package source. The [Package Configuration](https://tsanet.gitbook.io/connect/documentation/salesforce-app/installation-guide/package-configuration) guide on GitBook remains the authority for setup steps.

## Load it

First get the folder: on the [repository page](https://github.com/tsanetgit/SFDC_App), choose **Code**, then **Download ZIP**, and take the `skills/sfdc-app-deploy` folder out of it. Or with git:

```bash
git clone --depth 1 https://github.com/tsanetgit/SFDC_App.git
```

**Claude (web or desktop app).** Make a ZIP that has the `sfdc-app-deploy` folder at its top level, with `SKILL.md` inside the folder. A ZIP with `SKILL.md` at its root isn't recognized. From the cloned repository:

```bash
cd SFDC_App/skills && zip -r sfdc-app-deploy.zip sfdc-app-deploy
```

Then open **Customize**, then **Skills**, click **+**, choose **Create skill**, then **Upload a skill**, and pick the ZIP. Menu labels change from time to time; see Anthropic's [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) for the current steps. On an individual plan, code execution and file creation must be turned on in Settings first. On a Team or Enterprise plan, an owner turns on skills for the organization and can also provide this one to every user.

**Claude Code.** Copy the whole folder into your project's `.claude/skills/` folder, or into `~/.claude/skills/` to use it in every project. Copy the folder, not only `SKILL.md`: the instructions point to the reference files next to them.

```bash
cp -R SFDC_App/skills/sfdc-app-deploy your-project/.claude/skills/
```

**Other assistants.** Put the same folder in the tool's skills folder; check the tool's documentation for where that is. A tool that doesn't read skills can still take `SKILL.md` and the three reference files as project instructions or attachments.

The skill changes with the package. When you upgrade the package, download the skill again.

## Meet the installation requirements

Start before you install, not after something fails. For example:

- *"We're installing the TSANet Connect Salesforce App 2.14 in a full sandbox that will connect to TSANet Beta. Give me the setup checklist in order, with how I know each step worked."*
- *"We had 2.13 and upgraded to 2.14. What do we have to remove or change?"*
- *"Check our setup against the 2.14 requirements."* Then run the diagnostic queries it gives you and paste the results.

The checklist follows the Package Configuration guide, and adds what the package itself checks for:

- the integration user on a full **Salesforce** license, with Read and Create on Case and access to the Cases it posts to (a sharing rule, if your Case sharing is Private);
- `TSANet Integration User Access` assigned to the integration user before the credential record is created;
- the Employee or Admin permission set on everyone who uses or manages the app, and the right access for any automation of your own that accepts, rejects or closes TSANet cases;
- sandbox user emails fixed before you test, since a sandbox refresh adds `.invalid` to them.

## Fix a problem

1. **Export the error log** with the query in [Reading the Error Log](Reading-the-Error-Log).
2. **Paste the rows**, with customer names and case content removed, and ask *"Which of these do I need to act on, and what do I do for each?"* Paste messages exactly as logged; several errors look unrelated to their cause until the exact text is read.
3. **Run the checks it asks for.** It uses the same read-only queries as [Diagnostic Queries](Diagnostic-Queries), so they change nothing in your org.
4. **Confirm by the result**, such as a new partner note appearing in the Case feed, not only by the errors stopping.

The skill tells you plainly when an error is a known package defect rather than something wrong with your setup, and links the issue. If the problem remains, it tells you what to send TSANet; see [Reporting an Issue to TSANet](Reporting-an-Issue-to-TSANet).

## What never goes into an assistant

- **Secrets:** the TSANet client secret, the External Client App's consumer secret, passwords and tokens. The skill never needs them; you enter them directly in Salesforce Setup. If one is pasted by mistake, rotate it: the skill tells you how.
- **Customer data:** customer names, case content and email addresses in error rows. Replace them with placeholders before pasting.

Check also what your company's policy says about sharing Salesforce configuration details with an AI assistant.

## Where it fits

The skill is guidance, not the source of truth. Where it seems to disagree with the Package Configuration guide, follow the guide and tell TSANet, so the skill gets fixed. For a problem the skill can't solve, or a suspected package bug, see [Reporting an Issue to TSANet](Reporting-an-Issue-to-TSANet).
