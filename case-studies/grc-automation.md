---
layout: default
title: "GRC automation with browser scripts and notification flows"
description: "A reusable blueprint for cutting hands-on GRC work by 66–90%, using browser automation for data entry and scheduled flows for reminders."
---

# GRC automation with browser scripts and notification flows

**A blueprint for cutting hands-on GRC work by 66–90%, depending on the task. Two results come from timed tests and two are my estimates.**

| At a glance | |
|---|---|
| **Who it's for** | Teams that manage compliance records in a web-based GRC system |
| **Skills shown** | GRC, process automation, browser automation, measuring results |
| **Public standard** | NIST SP 800-53 |
| **Build approach** | One task at a time, with a person checking every result |

> This is a general reference design based on my experience. It doesn't describe any organization's environment, and the tools listed are examples.

## 1. Problem

Governance, risk and compliance (GRC) work involves a lot of repeated steps in a web system:

- Creating plans of action and milestones (POA&Ms), which track weaknesses until they're fixed
- Entering a statement for each security control that explains how it's met
- Uploading evidence files one at a time
- Checking whether a request is waiting for approval
- Reviewing system records for missing information

None of these steps is hard, but together they take hours from people whose real job is judging risk. Copying and pasting also leads to mistakes, and a request can sit unnoticed if nobody tells the approver.

## 2. Solution overview

Two kinds of automation cover two kinds of work:

| Pattern | Best for | How it works |
|---|---|---|
| **Browser scripts** | Entering data | A script fills in the same web forms a person would, using a prepared spreadsheet |
| **Notification flows** | Noticing things | A scheduled flow checks the data and emails the right person when something needs attention |

**Browser script: data entry**

```mermaid
flowchart TD
    A[Person prepares a spreadsheet] --> B[Person signs in]
    B --> C[Script fills in the web forms]
    C --> D[Script logs what worked and what failed]
    D --> E[Person checks the records]
```

**Notification flow: reminders**

```mermaid
flowchart TD
    F[Scheduled check of GRC data] --> G{Anything waiting or missing?}
    G -->|No| H[Send nothing]
    G -->|Yes| I[Email the right person]
    I --> J[Person takes action]
```

In both patterns, automation handles the typing and the checking. People still write the content, review the records and make the decisions.

## 3. What you need

**Tools**

| Need | Example options |
|---|---|
| Browser automation | Playwright, Selenium, Power Automate Desktop, UiPath |
| Input file | CSV or Excel |
| Scheduled flows | Power Automate or a similar workflow tool |
| Data for reminders | A reporting dataset, such as Power BI, or an approved export or API |

**Licenses**

- [Playwright](https://playwright.dev/python/) is open source, with no per-user fee. Some other options charge per user or per bot.
- A workflow license that covers the connectors you use.
- Access to the reporting tool, if your flows read from it.

**Permissions**

- **Approval from the GRC system's owner before you automate anything.** Confirm that scripts are allowed under the system's rules of use.
- Each person's own account. The script should never give anyone more access than they already have.
- Read access to the reporting data for the notification flows.
- Approval to run scripts on work computers.

**People**

- Someone who does the task today, the GRC system owner, and someone to maintain the scripts

## 4. How to build it

**Phase 1: Choose the right task**

1. **List repeated tasks** and how often each one happens.
2. **Pick one that is frequent, rule-based and easy to check.** Leave out steps that need judgment.
3. **Look for a better route first.** If the system has an API or a bulk import that works for you, use that before automating the screen.
4. **Time the manual version.** You need a baseline to prove the result.

**Phase 2: Build a browser script**

5. **Start with one record** in a test area or on a low-risk item.
6. **Read input from a spreadsheet,** so users never touch the code.
7. **Have the person sign in themselves.** Never store passwords in the script or the spreadsheet.
8. **Wait for the page, not the clock.** Tools like Playwright can [wait until an item is ready](https://playwright.dev/python/docs/locators), which is more reliable than fixed pauses.
9. **Log every record,** and keep going if one fails. List what was skipped at the end.
10. **Leave final submission to a person** until the results have earned trust.

**Phase 3: Build a notification flow**

11. **Define the trigger clearly.** Examples are "waiting for approval" or "required field is blank".
12. **Send test emails only to yourself** until the content and timing are right.
13. **Match each message to one owner and one action.** Say what's needed and where to do it.
14. **Plan for missing owners** with a default recipient.

**Phase 4: Prove it and hand it over**

15. **Run a timed comparison.** Record hands-on time and total run time separately.
16. **Write a one-page guide** for each script.
17. **Check a sample after every run.** Most errors come from the input file.

## 5. Outcome

**Timed tests**

| Task | Manual | Hands-on with script | Less hands-on time |
|---|---|---|---|
| Create 3 POA&Ms | 14:05 | 4:50 | **66%** |
| Enter 5 control statements | 7:50 | 2:12 | **72%** |

*Times are minutes and seconds. This was one small test with the people who do the work, so treat it as an early result.*

**Estimates**

| Task | Manual | With a flow | Less time |
|---|---|---|---|
| Notice a request that needs approval | 5–10 min | 1–2 min | **About 80%** |
| Review a system record for gaps | 5–10 min | Under 1 min | **About 90%** |

*These are my own estimates, comparing the midpoints of each range.*

**Hands-on time isn't the same as total time.** Including the time the script ran by itself, the POA&Ms took 13:16 and the control statements took 5:47. The script isn't much faster from start to finish. The gain is that once it starts, the person can do other work.

Other benefits of this design:

- **Consistency:** every record is entered the same way.
- **Fewer forgotten requests:** approvers hear about them without anyone chasing.
- **Traceability:** each person runs the script under their own account, so the record shows who did what.
- **Better use of skill:** analysts spend more time on risk and less on typing.

## 6. Lessons learned

**Key decisions**

- **Measure hands-on time.** Total run time hides the real benefit, and leaving it out hides the truth. Report both.
- **Use a spreadsheet as the interface.** People already know how to use one, and it can be reviewed before anything is entered.
- **Keep going after a failure.** One bad row shouldn't stop the rest, as long as it's logged.
- **Reuse a flow that works.** Once one notification flow was proven, the same pattern worked for the next one.
- **Compare tools first.** Cost, licensing and what your organization allows matter as much as features.

**Common pitfalls**

- **Bad input, faster.** Automation repeats mistakes at speed. Check the spreadsheet before the run and the records after it.
- **Page changes break scripts.** Expect some upkeep, and keep the manual steps documented as a backup.
- **Sessions and links expire.** Test a full-length run, not just one record.
- **Emails going to the wrong list.** Test every branch of a flow, not only the first one.
- **Automating everything.** Some pages are too complex to be worth it. Leaving a step manual can be the right decision.
- **Too many reminders.** If people get emails they can't act on, they stop reading them.

## How it was built

I designed and built these myself with AI-assisted development. I come from security, not software development, so I used AI coding tools (mainly Claude) to write most of the code.

I chose the tasks, compared the tools, set the requirements, tested each version and fixed what failed. I also ran the timed comparison, because I wanted to show measured results and not just claim them.

## Related

- [Automated CISA KEV response workflow](kev-response-workflow.md)
- [Visibility of security findings across thousands of code repositories](code-repository-findings.md)

---

*The views here are my own. Product names belong to their owners, and mentioning them is not an endorsement.*
