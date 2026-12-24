---
layout: default
title: "Enterprise log pipeline rollout"
description: "A reusable blueprint for rolling out log collection agents to a large server fleet in phases, with tested batches, clear approvals and proof that logs arrive."
---

# Enterprise log pipeline rollout

**A blueprint for rolling out log collection to a large server fleet in phases, so problems show up on a few servers instead of all of them.**

| At a glance | |
|---|---|
| **Who it's for** | Teams that need consistent security logs from many servers |
| **Skills shown** | Logging architecture, automation, change management, leading across teams |
| **Public guidance** | OMB M-26-14, CISA logging guidance |
| **Build approach** | Test group first, then approved batches with a check after each one |

> This is a general reference design based on my experience. It doesn't describe any organization's environment, and the tools listed are examples.

## 1. Problem

Security teams can only investigate what they can see. In a large environment, logs are often collected in different ways, by different teams, in different formats. That leads to gaps, high storage costs and slow investigations.

Federal requirements add pressure. [OMB M-26-14](https://www.whitehouse.gov/wp-content/uploads/2026/05/M-26-14-Ensuring-Effective-and-Efficient-Agency-Logging-and-Network-Visibility-to-Defend-Against-Evolving-Cyber-Threats.pdf) sets expectations for keeping logs searchable and retrievable, and asks agencies to focus on risk.

A log pipeline solves this with one agent on each server and one place to route the data. The hard part is the rollout. Installing software on a large server fleet involves several teams, approval boards and operating systems, and a bad change can affect many servers at once.

## 2. Solution overview

An agent on each server collects logs and sends them to a central pipeline. The pipeline filters and routes them, so high-value security logs go to the SIEM and the rest go to lower-cost storage.

**How the logs move**

```mermaid
flowchart TD
    A[Servers with a log agent] --> B[Central pipeline]
    B --> C{Needed for detection?}
    C -->|Yes| D[SIEM]
    C -->|No| E[Lower-cost storage]
```

**How the rollout works**

```mermaid
flowchart TD
    A[Confirm the server list] --> B[Test on a few servers]
    B --> C[Get change approval]
    C --> D[Deploy one batch]
    D --> E{Agents healthy and logs arriving?}
    E -->|No| F[Pause, fix and retest]
    F --> D
    E -->|Yes| G{More batches?}
    G -->|Yes| D
    G -->|No| H[Compare with the server list and close gaps]
```

The rule that makes this safe: **no new batch starts until the last one is confirmed healthy.**

## 3. What you need

**Tools**

| Need | Example options |
|---|---|
| Log agent and pipeline | Cribl Edge and Stream, Fluent Bit, Vector, OpenTelemetry Collector |
| Deployment for Linux | Ansible or a similar automation tool |
| Deployment for Windows | Microsoft Configuration Manager, Intune or Group Policy |
| Destinations | A SIEM such as Microsoft Sentinel or Splunk, plus long-term storage |
| Package source | An internal repository, such as Nexus or Artifactory, that your servers can reach |

**Licenses**

- A pipeline license that fits your daily data volume and number of agents. Free tiers can work for a test but [have limits](https://docs.cribl.io/shared/licensing/).
- SIEM and storage capacity for the extra data. Estimate this before you start.

**Permissions**

- Change approval for each phase.
- A deployment account that can install software on the target servers.
- Firewall rules from the servers to the pipeline, and from the pipeline to its destinations.
- Certificates for encrypted connections.

**People**

- System administrators for each operating system, the network team, the SIEM team, application owners and someone who owns the whole rollout

## 4. How to build it

**Phase 1: Plan**

1. **Decide which logs matter and why.** Tie each source to a detection, an investigation need or a requirement.
2. **Build a trusted server list.** Combine more than one source, because any single list will be missing something.
3. **Group the servers** by operating system, environment and importance.
4. **Agree on who does what,** including who gets called if something goes wrong.
5. **Host the install package internally.** Well-protected servers often can't reach the public internet, so an install that downloads from the vendor's site will fail. Put an approved copy in an internal repository and verify its checksum.

**Phase 2: Test**

6. **Check that servers meet the agent's requirements** for memory, disk space and operating system version.
7. **Install on a few servers of each type.** Watch processor, memory and network use.
8. **Confirm that logs reach the destination.** "Installed" and "connected" aren't enough.
9. **Write and test the removal steps** before you need them.

**Phase 3: Get approval**

10. **Bring test results to the change board,** along with the plan, the schedule and the removal steps.
11. **Tell system owners** what's changing, when, and how to report a problem.

**Phase 4: Deploy in batches**

12. **Start with test and development servers,** then move to production.
13. **Make each batch bigger than the last** as confidence grows.
14. **Make the job survive a failed server.** Set up the automation file (a YAML playbook in Ansible) so that a server that fails is logged and skipped while the rest continue. Ansible's [error handling settings](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_error_handling.html) cover this, and can also stop the run if too many servers fail.
15. **Record every server that fails and why,** then fix them as a group.

**Phase 5: Close the gaps and maintain it**

16. **Compare what's deployed with the server list.** Remove retired servers and add the ones nobody listed.
17. **Alert when a server stops sending logs.**
18. **Plan upgrades and certificate renewals** the same way: test, batch, check.
19. **Document it and train a backup owner.**

## 5. Outcome

| Measure | One server at a time | One bulk task | Basis |
|---|---|---|---|
| Setup time per batch, using 300 servers as an example | 5–15 hours | 1–3 minutes | **Estimate** |
| Reduction in setup time | | Over 99% | **Estimate** |

**What this does and doesn't measure.** It covers only the time a person spends setting up the deployment task, at 1–3 minutes per server or per bulk task. It doesn't include testing, approvals, the time the job takes to run or fixing failed servers. Those take most of the effort in a real rollout.

This approach has worked for a large fleet of Windows and Linux servers, delivered in approved phases with a health check after each one.

Other benefits of this design:

- **Lower risk:** a problem affects one batch, not every server.
- **Better investigations:** logs arrive in one place in a consistent way.
- **Cost control:** only the logs needed for detection go to the most expensive storage.
- **A better inventory:** comparing lists finds servers that no one was tracking.

To measure your own results, track the share of servers sending logs, the failure rate per batch and the time taken to fix failures.

## 6. Lessons learned

**Key decisions**

- **Small batches beat one big push.** They take longer to schedule, but they're much easier to troubleshoot.
- **Change one thing at a time.** Don't mix a first install with a version upgrade.
- **Route logs by value.** Sending everything to the SIEM is expensive and buries the useful events.
- **Give the work one owner.** When several teams share a rollout, someone has to keep it moving.
- **Bring evidence to the change board.** Test results answer most questions before they're asked.

**Two problems worth planning for**

| | One failure stopped the whole run | Servers couldn't download the package |
|---|---|---|
| **What happened** | A download failed on one server, and the bulk job ended for every server after it | The original setup pulled the package from the internet, which protected servers couldn't reach |
| **Fix** | Changed the playbook so a failed server is skipped and the run continues | Moved the package to an internal repository and pointed the playbook there |
| **Lesson** | Test the failure path, not just the success path. A first fix can simply move the failure to the next step | Check how servers get software before the rollout. Blocked internet access is good security, so work with it |

**Common pitfalls**

- **Trusting one server list.** Expect retired servers that are still listed and active servers that aren't.
- **Confusing "connected" with "working".** A server can look healthy and still send nothing.
- **Skipping the comparison.** When some servers work and others don't, compare the two side by side. The difference usually points to the cause.
- **Renewing a certificate in only one place.** List every component that uses it and update them all.

## How it was delivered

I led this rollout across several teams, including system administrators, platform engineers and the change board. I planned the phases, presented the change for approval, ran Linux deployments with Ansible, worked with Windows administrators on theirs, and led troubleshooting with the vendor.

I used AI tools (mainly Claude) to help troubleshoot errors, adjust deployment scripts and draft documents. I checked each suggestion against the real environment and with the people who run it, and some of those suggestions turned out to be wrong.

## Related

- [Automated CISA KEV response workflow](kev-response-workflow.md)
- [Visibility of security findings across thousands of code repositories](code-repository-findings.md)

---

*The views here are my own. Product names belong to their owners, and mentioning them is not an endorsement. Check the current text of any federal requirement before relying on it.*
