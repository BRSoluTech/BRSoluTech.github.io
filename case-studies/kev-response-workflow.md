---
layout: default
title: "Automated CISA KEV response workflow"
description: "A reusable blueprint for cutting the first response to a known exploited vulnerability from 15–30 minutes to 2–5 minutes per CVE, with a person still approving every notification."
---

# Automated CISA KEV response workflow

**A blueprint for cutting the first response to a known exploited vulnerability from 15–30 minutes to 2–5 minutes per CVE (my estimate), with a person still approving every notification.**

| At a glance | |
|---|---|
| **Who it's for** | Any security team that tracks CISA KEV vulnerabilities |
| **Skills shown** | Vulnerability management, workflow automation, API integration, process design |
| **Public data** | CISA KEV catalog, CISA Vulnrichment |
| **Build approach** | Low-code, built and proven on dummy data first |

> This is a general reference design based on my experience. It doesn't describe any organization's environment, and the tools listed are examples.

## 1. Problem

When CISA adds a vulnerability to its Known Exploited Vulnerabilities (KEV) catalog, attackers are already using it. Federal civilian agencies must follow the deadlines in [BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk), which can be as short as three days. Other organizations can use the same model to set priorities.

The deadline depends on four questions:

1. Is the asset publicly exposed?
2. Is the CVE in the KEV catalog?
3. Can an attacker automate the exploit?
4. Does the exploit give partial or total control of the asset?

Done by hand, each new KEV means reading the notice, checking for affected assets, looking up CISA's risk data, working out the due date, updating a tracker and writing an email. That can take 15 to 30 minutes per CVE, and every copy-and-paste step is a chance for a mistake.

## 2. Solution overview

The workflow gathers the facts, calculates the due dates and drafts the notification. A person reviews the draft before anything is sent.

```mermaid
flowchart TD
    A[New KEV notice] --> B[Extract CVE IDs and skip duplicates]
    B --> C[Look up CISA KEV and Vulnrichment data]
    C --> D[Query asset or vulnerability tool]
    D --> E[Calculate due dates]
    E --> F{Any affected assets?}
    F -->|No| G[Update tracker and tell the team]
    F -->|Yes| H[Update tracker and build report]
    H --> I{Person reviews}
    I -->|Approve| J[Send notification]
    I -->|Hold| K[Record as held]
    L[Scheduled recheck of tracked CVEs] --> C
```

It has three building blocks:

| Block | What it does |
|---|---|
| **Intake** | Receives the notice, finds the CVE IDs and removes duplicates |
| **Processing** | Handles one CVE at a time: lookups, due dates, report, review and notification |
| **Recheck** | Runs on a schedule, because a CVE that affects nothing today can affect something later |

Intake and recheck can share the same processing block, so every CVE follows the same rules.

## 3. What you need

**Tools**

| Need | Example options |
|---|---|
| Workflow automation | Power Automate, Azure Logic Apps, a SOAR platform |
| Affected-asset data | Microsoft Defender, Tenable, Axonius, or any similar tool with an API |
| Review step | An approval card in Teams or Slack, an email approval, or a ticket |
| Tracker and reports | Excel, SharePoint list, database or ticketing system |

**Licenses**

- Workflow licenses that cover API calls. In Power Automate, HTTP actions and custom connectors need a license with [premium features](https://learn.microsoft.com/en-us/power-platform/admin/power-automate-licensing/types).
- API access to your asset or vulnerability tool.

**Permissions**

- A dedicated application identity with read-only access to asset data. For example, Defender hunting queries through Microsoft Graph need [`ThreatHunting.Read.All`](https://learn.microsoft.com/en-us/graph/api/security-security-runhuntingquery) as the least-privileged permission.
- Permission to build and share workflows. In Power Automate, [child flows](https://learn.microsoft.com/en-us/power-automate/create-child-flows) are created in a solution.
- Access to the mailbox, chat channel and file location the workflow will use.

**Data sources**

- [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [CISA Vulnrichment](https://github.com/cisagov/vulnrichment), for exploit automation and technical impact
- Your own record of which assets are publicly exposed, because CISA can't supply this

**People**

- A process owner, a reviewer with a backup, and a contact for each platform you connect

## 4. How to build it

**Phase 1: Plan**

1. **Write down the manual process.** List each step, who does it and what a finished notification looks like.
2. **Design the tracker.** Useful columns are CVE ID, date added, KEV status, automatable, technical impact, public exposure, due date, affected count, status and last checked.
3. **Put the deadline rules in a table.** The workflow reads the table, so a rule change doesn't mean rebuilding the workflow.

**Phase 2: Prove it on dummy data**

4. **Build the whole flow with made-up assets and a test mailbox.** Run it from start to finish.
5. **Demo it and get approval.** A working example makes it easier to approve licenses and access.

**Phase 3: Connect real data**

6. **Add one source at a time.** Start with the public CISA data, then add your asset tool with read-only access. Test after each one.
7. **Handle missing data openly.** Show "not yet available" instead of leaving a blank or assuming a value.

**Phase 4: Add controls**

8. **Add the review step.** Show the CVE, due date, asset summary and draft message. Set a time limit and a backup reviewer.
9. **Write the "nothing affected" path.** Record the result and tell the team, without a wider notification.
10. **Add the scheduled recheck.**

**Phase 5: Test and roll out**

11. **Test the awkward cases:**
    - several CVEs in one notice
    - a duplicate CVE
    - no affected assets
    - missing CISA data
    - a failed lookup
    - a reviewer who doesn't respond
12. **Start with a small group,** collect feedback, then expand.

## 5. Outcome

| Measure | Manual | Automated | Basis |
|---|---|---|---|
| Time per CVE | 15–30 minutes | 2–5 minutes | **Estimate** |
| Reduction in time | | About 84% | **Estimate**, comparing the midpoints (22.5 and 3.5 minutes) |

These are my own estimates from doing this work both ways, not a timed test. Comparing the ends of the ranges, the saving runs from about 67% to 93%. Your results will depend on your tools and data.

Other benefits of this design:

- **Consistency:** every CVE gets the same checks and the same due-date rules.
- **Fewer missed assets:** rechecks look for assets that appear later.
- **Accountability:** the tracker shows what was found, when, and who approved the notice.
- **Better use of time:** analysts review and decide instead of copying data.

To measure your own results, time five to ten CVEs by hand before you build, then time the same steps afterward.

## 6. Lessons learned

**Key decisions**

- **Prove it on dummy data first.** You find design problems early, with no risk to live systems.
- **Keep a person in the loop.** Automation does the gathering and the math. A person decides whether the message goes out.
- **Link to reports instead of attaching them.** Lists can be long, and a link always opens the latest version.
- **Keep rules outside the workflow.** People can then read and update them without touching the logic.
- **Limit the noise.** If nothing is affected, a short team message is enough.

**Common pitfalls**

- **A workflow can trigger itself.** If it watches a mailbox and also sends email, it can react to its own message. Filter by sender and subject.
- **"Succeeded" doesn't mean it did the work.** A run can finish without errors and still do nothing. Check the output as well as the status.
- **Real notices don't look like test notices.** Email formatting can break text extraction, so test with real public notices early.
- **Small edits can clear settings.** Rerun a full test after any change.
- **Approvals can take longer than the build.** Talk to platform administrators early about licenses, data policies and permissions.

## How it was built

I designed and built this myself with AI-assisted development. I come from security, not software development, so I used AI coding tools (mainly Claude) to write most of the code and draft the build steps.

I identified the problem, designed the solution, set the requirements, tested each stage, diagnosed failures and made the decisions. When something broke, I traced the cause, corrected the approach and tested again.

---

*The views here are my own. Product names belong to their owners, and mentioning them is not an endorsement. Check the current text of BOD 26-04 before relying on any deadline.*
