---
layout: default
title: "AI agent for answering questions from SharePoint"
description: "In development: a blueprint for a chat agent that answers other departments' security questions from approved SharePoint content and points them to the right page or person."
---

# AI agent for answering questions from SharePoint

**In development. A blueprint for a chat agent that answers other departments' security questions from approved SharePoint content, and points them to the right page or person.**

| At a glance | |
|---|---|
| **Status** | In development, not yet deployed. No results to report yet |
| **Who it's for** | Security or support teams that answer the same questions again and again |
| **Skills shown** | AI agent design, knowledge management, AI governance, leading a team |
| **Build approach** | Organize the content first, then test with a small group |

> This is a general reference design based on work in progress. It doesn't describe any organization's environment, and the tools listed are examples.

## 1. Problem

A security team's SharePoint site often holds the answers people need: policies, forms, guides and contacts. People outside the team still struggle to find them, because the site is organized around how the security team works and not around the questions others ask.

So they send an email or a chat message instead. That causes problems on both sides:

- People wait for answers that are already written down.
- The security team answers the same questions repeatedly.
- Different people may give different answers.
- Outdated copies of documents keep getting shared.

## 2. Solution overview

People ask a question in plain language. The agent searches approved content, gives a short answer with a link to the source, and offers a contact when it can't help.

```mermaid
flowchart TD
    A[Person asks a question] --> B[Agent matches it to a topic area]
    B --> C[Search approved SharePoint content]
    C --> D{Clear answer found?}
    D -->|Yes| E[Short answer with a link to the source]
    D -->|No| F[Point to the right page or contact]
    F --> G[Log the question as a content gap]
    G --> H[Content owner adds or fixes the page]
```

Three ideas shape the design:

| Idea | Why it matters |
|---|---|
| **A directory list** | One list of topics, pages and owners tells the agent where each answer lives |
| **Separate topic areas** | Keeping subjects such as compliance and vulnerability management apart helps the agent avoid mixing them up |
| **Existing permissions** | The agent should only show people what they can already open |

## 3. What you need

**Tools**

| Need | Example options |
|---|---|
| Agent builder | Microsoft Copilot Studio or another approved AI agent platform |
| Content | SharePoint pages, document libraries and lists |
| Where people ask | Teams, SharePoint or an internal web page |
| Tracking | A simple list of unanswered questions |

**Licenses**

- An agent platform license or usage plan. Check what each person needs in order to use the agent, because [rules for SharePoint content vary](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/knowledge-sources).

**Permissions**

- Approval to use AI with this content, under your organization's AI policy.
- Sign-in for every user. In Copilot Studio, SharePoint answers are [based on what the signed-in person can access](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio).
- A permissions review of the site before launch. If a file is shared too widely, an agent makes it easier to find.

**People**

- A project lead, one or two builders, a content owner for each topic area, and test users from outside the team

## 4. How to build it

**Phase 1: Understand the questions**

1. **Collect real questions** from recent emails and chats, with names and sensitive details removed.
2. **Group them by topic** and pick the most common ones to start with.
3. **Write down what the agent won't handle,** such as incident reports, approvals and exceptions.

**Phase 2: Prepare the content**

4. **Clean up first.** Remove old versions, duplicates and drafts.
5. **Create the directory list.** For each topic, record the page, a short description, the owner and the last review date.
6. **Fix permissions** on anything that is shared too widely.
7. **Fill the obvious gaps** with short, plain-language pages.

**Phase 3: Build**

8. **Connect the directory list and one topic area.** Get it working before adding more.
9. **Write clear instructions:** use only approved content, always link to the source, and say when the answer isn't there.
10. **Add a handoff** so people can reach a person easily.

**Phase 4: Test**

11. **Test with the real questions from Phase 1.** Have content owners mark each answer right, partly right or wrong.
12. **Test with different access levels** to confirm nobody sees content they shouldn't.
13. **Pilot with people outside the team.** They ask questions in ways the builders don't expect.

**Phase 5: Launch and maintain**

14. **Launch with a few topics** and add more over time.
15. **Review unanswered questions regularly** and update the content.
16. **Check review dates** so old pages don't become wrong answers.

## 5. Outcome

**There are no results yet, because this agent hasn't been deployed.** I'll add measured results after launch.

These are the measures I'd use to judge it:

| Measure | How to track it |
|---|---|
| Correct answers | Content owners check a sample |
| Questions answered without a person | Agent usage reports |
| Repeat questions to the team | Count for two weeks before launch and two weeks after |
| Content gaps closed | The list of unanswered questions |

## 6. Lessons so far

**Key decisions**

- **Content comes before AI.** An agent can't fix a messy site. It only makes the mess easier to reach.
- **Give it a map.** A directory list gives the agent, and people, one reliable place to start.
- **Keep topic areas separate.** It's easier to test and correct one subject at a time.
- **Design for people outside the team.** They don't know the acronyms or who does what.
- **Reuse what worked.** The [evidence guidance agent](nist-evidence-agent.md) set the pattern: approved content, clear limits and human review.

**Risks to plan for**

- **Confident wrong answers.** Always show the source so people can check.
- **Sharing too much.** Review permissions before launch, not after.
- **Old content.** Without owners and review dates, answers go stale.
- **Low use.** Put the agent where people already ask questions.

## How it's being built

I'm leading this work and directing the team members who are building the agent. I defined the purpose and how the content is organized, and I compared the effort with an earlier agent I built. I used AI tools (Claude) to help think through the design.

## Related

- [AI agent for NIST SP 800-53 evidence guidance](nist-evidence-agent.md)
- [GRC automation with browser scripts and notification flows](grc-automation.md)

---

*The views here are my own. Product names belong to their owners, and mentioning them is not an endorsement.*
