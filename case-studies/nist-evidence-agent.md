---
layout: default
title: "AI agent for NIST SP 800-53 evidence guidance"
description: "A reusable blueprint for a chat agent that explains what evidence satisfies a security control, cutting lookup time from about 5 minutes to about 2 minutes per control."
---

# AI agent for NIST SP 800-53 evidence guidance

**A blueprint for a chat agent that explains what evidence satisfies a security control, cutting lookup time from about 5 minutes to about 2 minutes per control (my estimate, including a person's review).**

| At a glance | |
|---|---|
| **Who it's for** | GRC teams, system owners and assessors who use NIST SP 800-53 |
| **Skills shown** | GRC, NIST controls, AI agent design, AI governance, data preparation |
| **Public data** | NIST SP 800-53, 800-53A and 800-53B, Release 5.2.0 |
| **Build approach** | Approved content first, then lookup, then chat |

> This is a general reference design based on an agent I built, tested and put into use. It doesn't describe any organization's environment, and the tools listed are examples.

## 1. Problem

Before an assessment, teams have to show evidence that each security control is in place. The question sounds simple: **what evidence is good enough?**

Finding the answer often means opening several documents:

- NIST SP 800-53 for what the control requires
- NIST SP 800-53A for how it's assessed
- NIST SP 800-53B for which baseline it belongs to
- Your organization's own rules, which can be stricter

That takes about 5 minutes per control, and Revision 5 has more than 1,000 active controls and enhancements. People also read the same control differently, so evidence gets rejected and collected again.

## 2. Solution overview

People ask in plain language, such as "What evidence do I need for AC-2?" The agent asks a few questions about the system, looks up approved guidance and replies in the same format every time.

```mermaid
flowchart TD
    A[Person asks about a control] --> B[Agent asks about the system]
    B --> C[Tidy up the control ID]
    C --> D[Look up approved guidance]
    D --> E{Found?}
    E -->|No| F[Say so and point to a person]
    E -->|Yes| G[Reply with evidence and sources]
    G --> H[Person reviews before using it]
```

**The key design choice:** the agent looks up approved content. It doesn't invent an answer from general AI knowledge. The AI understands the question and presents the answer, while the facts come from a controlled list.

When sources differ, a set order decides which one leads:

1. Your organization's own requirements
2. Requirements from a parent organization or regulator
3. NIST guidance

A useful answer looks like this:

| Part | Example for AC-2, Account Management |
|---|---|
| **What it asks for** | Accounts are approved, tracked, reviewed and removed when no longer needed |
| **Evidence to collect** | Account procedure, current account list, a recent review, sample approvals and removals |
| **How it's checked** | Reading documents, talking to staff and testing the process |
| **Source** | Which document the guidance came from |

*A simplified example in my own words. Always check the official NIST text.*

## 3. What you need

**Tools**

| Need | Example options |
|---|---|
| Agent builder | Microsoft Copilot Studio or another approved AI agent platform |
| Approved content store | SharePoint lists, a database or a spreadsheet with controlled access |
| Lookup step | Agent flows, Power Automate or an API |
| Content preparation | Excel, with scripts for large tables |

**Licenses**

- An agent platform license or usage plan. Copilot Studio, for example, [measures use in Copilot Credits](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management), so estimate how many questions you expect.
- Access to the content store for everyone who will use the agent.

**Permissions**

- Approval to use AI with this type of content, under your organization's AI policy.
- Read-only access for the agent, limited to the approved lists.
- Edit access to the content for a small group of GRC owners.

**Data sources**

- [NIST SP 800-53 controls in spreadsheet and other formats](https://csrc.nist.gov/projects/risk-management/sp800-53-controls/downloads)
- [NIST's machine-readable catalog](https://github.com/usnistgov/oscal-content), which includes the assessment procedures
- Your organization's own control requirements, if you have them

**People**

- A GRC lead who approves the content, a few test users, and an owner who keeps it current

## 4. How to build it

**Phase 1: Set the boundaries**

1. **Write down what the agent should and shouldn't answer.** For example, it can explain evidence, but it can't decide that a control passes.
2. **Decide what content stays out.** Keep restricted or sensitive material out of the tool completely.
3. **Choose the few questions the agent must ask,** such as the system's impact level and any special data types.

**Phase 2: Prepare the content**

4. **Start from the current NIST release.** Note the version, so you know when it needs updating.
5. **Keep your original wording.** Add new guidance beside it and never overwrite it.
6. **Label where each entry came from:** your organization, NIST or an AI-assisted draft.
7. **Have a GRC expert review every AI-assisted draft** before anyone relies on it.
8. **Use one row per control** with consistent IDs and column names.

**Phase 3: Build the lookup**

9. **Get the lookup working without AI first.** Enter an ID and confirm that the right row comes back.
10. **Handle the ways people type IDs.** "AC-2", "AC-02" and "ac2" should all find the same control.
11. **Decide what happens when nothing is found.** The agent should say so, not guess.

**Phase 4: Add the agent**

12. **Write clear instructions:** use only the lookup results, show the source and keep a fixed format.
13. **Test with real questions.** Include several controls at once, misspelled IDs, missing details and questions it should refuse.
14. **Pilot with a small group,** then fix what confuses them.

**Phase 5: Keep it trustworthy**

15. **Show a reminder** that a person must review the answer.
16. **Review the content** when NIST or your own rules change.
17. **Track questions it couldn't answer.** They show you what to add next.

## 5. Outcome

| Measure | Manual | With the agent | Basis |
|---|---|---|---|
| Time per control | About 5 min | About 2 min | **Estimate** |
| Reduction in time | | About 60% | **Estimate** |

The 2 minutes include under 1 minute for the answer and about 1 minute for a person to review it. These are my own estimates, not a timed test. For a set of 100 controls, that would save about 5 hours.

Other benefits of this design:

- **Consistency:** everyone gets the same guidance for the same control.
- **Faster learning:** new staff can ask questions without waiting for an expert.
- **Less rework:** teams know what to collect before they start.
- **Traceable answers:** each reply shows its source.

To measure your own results, time ten lookups each way and have an expert check the answers. Speed only counts if the answers are right.

## 6. Lessons learned

**Key decisions**

- **Look up, don't generate.** For compliance questions, a controlled answer is worth more than a clever one.
- **Ask before answering.** Two or three questions about the system make the guidance fit.
- **Put the stricter rule first.** Teams that follow only the general guidance may miss a local requirement.
- **Protect the original wording.** Local guidance often holds knowledge that isn't written anywhere else.
- **Launch small.** Leave extra features, such as file uploads, for a later version.

**Common pitfalls**

- **Trusting drafts because they read well.** AI-written guidance can sound right and still be wrong. Expert review isn't optional.
- **IDs that don't match.** A leading zero can make a control look missing.
- **Column names that aren't what they seem.** The internal name in a list can differ from the one on screen, and lookups then come back blank.
- **Instructions for features you don't have.** Agent platforms change quickly and vary by organization. Confirm what's available before you design around it.
- **Combined questions.** A question that names both a control and a baseline is harder than either one alone. Test these early.

## What comes next

This agent is a starting point. The longer-term idea is a small set of GRC agents that each do one job well and work from the same approved content. Possible next steps include:

- **Document drafting:** fill in standard authorization documents from a system's own records.
- **Policy questions:** answer common security questions from approved documents. [This one is in development](sharepoint-answer-agent.md).
- **Record checks:** point out missing or outdated information before an assessment.

The same rules apply to each one: approved sources, clear limits and a person who makes the final decision.

## How it was built

I designed and built this myself with AI-assisted development. I come from security and GRC, not software development, so I used AI tools (mainly Claude) to help draft guidance, code and build steps, and Copilot Studio to run the agent.

I set the goal, the questions it asks, the order of sources and the limits on what it can use. I tested the lookups, found why some came back blank or didn't match, and corrected them.

## Related

- [GRC automation with browser scripts and notification flows](grc-automation.md)
- [Vulnerability data enrichment and daily tag sync](vulnerability-data-enrichment.md)

---

*The views here are my own. This page isn't affiliated with or endorsed by NIST. Product names belong to their owners, and mentioning them is not an endorsement.*
