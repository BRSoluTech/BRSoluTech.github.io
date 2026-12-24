---
layout: default
title: "Visibility of security findings across thousands of code repositories"
description: "A reusable blueprint for turning security results scattered across thousands of code repositories into one report, in about 8 hours of unattended run time."
---

# Visibility of security findings across thousands of code repositories

**A blueprint for turning results scattered across thousands of repositories into one report. By hand it isn't practical. By script it takes about 8 hours, mostly unattended.**

| At a glance | |
|---|---|
| **Who it's for** | Security teams that support many development teams |
| **Skills shown** | DevSecOps, API integration, scripting, reporting, governance |
| **Public data** | CISA KEV catalog, CISA Vulnrichment |
| **Build approach** | Read-only scripts, tested on a few projects before a full run |

> This is a general reference design based on my experience. It doesn't describe any organization's environment, and the tools listed are examples.

## 1. Problem

Code platforms can scan for vulnerable dependencies, insecure code, exposed secrets and container issues. The results usually live inside each project, where the development team can see them.

A security team has to answer bigger questions:

- What are the most urgent findings across **all** projects?
- Which findings are in production?
- Is scanning turned on everywhere, and did it actually run?
- Who owns each fix, and when is it due?

With a few projects, you can open each one and look. With thousands, each with its own branches and pipeline settings, that isn't realistic. By the time someone finished, the first results would be out of date.

**Check first:** your platform may already do part of this. GitLab Ultimate, for example, has [group security dashboards](https://docs.gitlab.com/user/application_security/security_dashboard/) and a [security inventory](https://docs.gitlab.com/user/application_security/security_inventory/). Custom scripts make sense when your license doesn't include those views, or when you need all branches, your own definition of production, or your own due dates.

## 2. Solution overview

A set of read-only scripts uses the platform's API to list every project, collect findings and scanner status, and combine them into one report.

```mermaid
flowchart TD
    A[List all projects] --> B[Find branches and production targets]
    B --> C[Collect security findings]
    B --> D[Check scanner settings and last run]
    C --> E[Add CISA risk data and due dates]
    E --> F[Combine into one report]
    D --> F
    F --> G[Security team reviews]
    G --> H[Send each team its own findings]
    G --> I[Report trends to leadership]
```

It has four building blocks:

| Block | Question it answers |
|---|---|
| **Discovery** | What projects exist, and which branches or environments are production? |
| **Findings** | What vulnerabilities has the platform found, and where? |
| **Coverage** | Is each scanner turned on, and did it run in the latest pipeline? |
| **Reporting** | What needs attention first, who owns it and when is it due? |

Coverage matters as much as findings. A project with zero findings may be clean, or it may not have been scanned. The report should show which one it is.

## 3. What you need

**Tools**

| Need | Example options |
|---|---|
| Code platform with an API | GitLab, GitHub, Azure DevOps |
| Scripting language | PowerShell or Python |
| Report | Excel, Power BI or a dashboard |
| Place to run it | A server or scheduled job that can run for several hours |

**Licenses**

- A platform license that includes security scanning and API access to the results. In GitLab, for example, security findings through the API need the [Ultimate tier](https://docs.gitlab.com/api/vulnerability_findings/).

**Permissions**

- A dedicated read-only account that can see every project. GitLab's [auditor user](https://docs.gitlab.com/administration/auditor_users/) is one example on self-managed versions.
- An access token with read-only scope and an expiry date, stored in a secrets vault and never in the script.

**Data sources**

- Your code platform's API
- [CISA KEV data files](https://github.com/cisagov/kev-data) and [CISA Vulnrichment](https://github.com/cisagov/vulnrichment)
- A list of project owners

**People**

- A platform administrator, a contact in each development group, and someone in security who owns the report

## 4. How to build it

**Phase 1: Plan**

1. **Decide which questions the report must answer.** Collect only the data that answers them.
2. **Define "production" with the development teams.** It could be a branch name, a protected branch or a deployment environment.
3. **Agree on access.** Ask for read-only, and explain what the scripts will and won't do.

**Phase 2: Start small**

4. **Test the API on two or three projects you know well.** Compare the output with what you see on screen.
5. **Build discovery first.** Every other step depends on a complete project list, so handle [paged results](https://docs.gitlab.com/api/rest/) correctly.
6. **Collect findings.** Keep the project, branch, scanner, severity, CVE, status and date for each one.

**Phase 3: Add coverage and context**

7. **Check scanner status.** Record whether each scanner is turned on and whether it ran in the latest pipeline.
8. **Add CISA data and due dates.** Match on CVE ID, then apply your deadline rules, such as [BOD 26-04](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk).
9. **Label the reason for every blank.** "No findings", "not scanned" and "no access" mean very different things.

**Phase 4: Scale up**

10. **Split the full run into batches.** Save progress so a stopped run can pick up where it left off.
11. **Respect the platform.** Add short pauses and retries, and run it outside busy hours.
12. **Log errors and keep going.** One failed project shouldn't stop the rest.

**Phase 5: Put it to use**

13. **Share results with owners first.** Give teams time to check their findings before leadership sees totals.
14. **Write a short guide and hand it over.** Someone other than the builder should be able to run it.
15. **Repeat on a schedule** and track the trend, not just the count.

## 5. Outcome

| Measure | Manual | Automated | Basis |
|---|---|---|---|
| Full review | Not practical | About 8 hours, mostly unattended | **Observed**, not a timed test |
| What each run checks | A sample at best | Every project, its branches and its latest pipeline | Design scope |

I don't give a percentage saved, because there's no realistic manual version to compare it with. Your run time will depend on the number of projects, branches and API limits.

Other benefits of this design:

- **One view:** security can see all projects without opening them one by one.
- **Better priorities:** known exploited vulnerabilities in production rise to the top.
- **Clear coverage:** the report separates "clean" from "not scanned".
- **Shared facts:** security and development teams work from the same list.

To estimate your own manual effort, time a full review of five projects and multiply by your project count.

## 6. Lessons learned

**Key decisions**

- **Stay read-only.** The scripts report and never change a project. That makes access easier to approve and trust easier to earn.
- **Report coverage next to findings.** Without it, a quiet project looks like a safe one.
- **Keep each script to one job.** Discovery, findings and coverage are easier to test and rerun separately.
- **Hand it over.** A tool that only its builder can run is a risk of its own.

**Common pitfalls**

- **Treating an empty report as good news.** An API can answer successfully and return nothing because the account lacks permission. Always include a project with known findings as a check.
- **Trusting one definition of production.** Teams change how they deploy. Review the definition regularly, and keep tracking older findings until they're really fixed.
- **Checking only the default branch.** Production code may live somewhere else.
- **Running for hours on a laptop.** Sleep and shutdown settings can end the run. Use a server or save progress as you go.
- **Building on an API that may change.** Check the documentation for deprecation notices before you start.

## How it was built

I led this effort: I identified the problem, designed the approach, set the requirements, tested the scripts and handed them over for a team to run. I come from security, not software development, so I used AI coding tools, including Claude, to write most of the code.

When a report came back blank, I tested the API directly, showed that the request worked but returned no data, and worked with administrators to find the cause.

## Related

- [Automated CISA KEV response workflow](kev-response-workflow.md)
- [Vulnerability data enrichment and daily tag sync](vulnerability-data-enrichment.md)

---

*The views here are my own. Product names belong to their owners, and mentioning them is not an endorsement. Check the current text of BOD 26-04 before relying on any deadline.*
