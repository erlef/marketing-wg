---
title: "The Purpose of a CVE Is Not Your Attribution"
description: A CVE exists to inform users about a vulnerability, not to reward the person who reported it.
author: Jonatan Männchen
---

As part of my work at the Erlang Ecosystem Foundation CNA, I spend a considerable amount of time triaging vulnerability reports. In most cases, this works quite well. We receive a report, assess the vulnerability with the maintainers, coordinate the disclosure and publish a CVE.

What increasingly frustrates me, however, is dealing with reporters after we have decided not to assign a CVE. I regularly spend more time justifying why something is not a vulnerability than I spend actually analysing the report.

## The reports

There are a few recurring patterns in the reports we decline:

- The reported attack requires an absurd combination of configuration options, often explicitly discouraged by the documentation. In some cases, the attacker already needs to be able to execute arbitrary code on the node. At that point, I am not particularly concerned about what else they can do on the node.
- A process crashes in a supervised system, and the reporter claims a critical denial of service without bothering to investigate what impact the crash actually has on the application.

These reports also tend to come with a CVSS score of 9.8 or 10.0. We assess the severity independently anyway, but the amount of effort some reporters put into defending a high score compared to the effort they put into demonstrating the actual impact is quite remarkable.

We also regularly receive reports about bugs that maintainers fixed months ago as part of their normal development process. There is nothing inherently wrong with reporting previously fixed vulnerabilities, and we assign CVEs for those where appropriate. However, the existence of a bug fix does not imply that there was a vulnerability.

When we decline a report, we explain our reasoning. What often follows is a lengthy discussion in which we are pointed to CVEs assigned by other CNAs, quoted sections of the CVE rules or told that we do not understand the severity of the issue.

I have had discussions spanning ten or more messages without receiving a single piece of additional technical information. At some point, I have to wonder whether we are actually discussing a vulnerability or negotiating the publication of a CVE.

Many of these reporters have no prior involvement in our ecosystem and do not themselves use the software they are reporting on. That in itself is perfectly fine. However, in some of these discussions, it becomes obvious that the reporter is more interested in getting their name or their employer's name into a CVE record than in improving the security of the software.

I have no problem with people wanting recognition for their work. I do have a problem with people expecting us to publish CVEs for that purpose.

## Why do we assign CVEs?

We publish CVEs because we want users of the affected software to know about a vulnerability and be able to do something about it.

Having a common identifier allows package registries, vulnerability scanners, security teams and other parties to exchange information about the same vulnerability.

We are happy to give credit to the people involved in finding and fixing vulnerabilities. But having spent time researching a piece of software does not entitle you to a CVE. Neither does having found a bug.

Whether a CVE would look good on your CV or help your company advertise its security research is irrelevant to our decision.

## The cost of a CVE

As a CNA, we spend time analysing reports, reproducing issues, determining affected versions, assessing severity and writing advisories. The maintainers have to spend time investigating and fixing the reported issues as well.

What seems to be entirely absent from many of these discussions is the amount of work we generate for users by publishing a CVE.

For a widely used package, a CVE can trigger alerts in hundreds or thousands of organisations. Each of these organisations potentially has to spend time understanding the vulnerability, determining whether their use of the package is affected, upgrading their dependencies or documenting why an upgrade is not necessary.

When we publish a CVE, we are effectively asking all of these people to spend some of their time on the issue we are describing. I am not willing to waste their time so that somebody can add another CVE to their list of achievements.

There is also a problem with the volume and severity of these alerts. We expect users to take vulnerability advisories seriously, but we make that increasingly difficult if we flood them with irrelevant findings and grossly inflated CVSS scores.

If everything is critical, how exactly do we expect users to prioritise?

## Vulnerability research with LLMs

The amount of effort required to find potential vulnerabilities in a codebase has decreased substantially with the availability of LLMs. Dan Janowski has already written about some of the implications of this in [Transparency Is A Security Feature](/wg/sec/2026/10/17/transparency-is-security.html).

We receive plenty of legitimate vulnerability reports that were produced with the help of LLMs, and I am happy that these issues are being found and fixed.

Unfortunately, it has also become very cheap to produce a convincing-looking report about something that is not a vulnerability. Someone still has to understand the code, evaluate the attack scenario and determine whether there is an actual security impact. Increasingly, it seems that some reporters expect us to do that part of their research for them.

If you can generate dozens of findings in an afternoon, I would expect you to spend some of the time you saved on actually validating those findings before submitting them.

The fact that you can now produce reports at a fraction of the previous cost does not mean that the rest of us have an obligation to spend our time on all of them.

## When we decline a report

We assess reports based on the CVE program rules and our own CNA policy, which is available on the [EEF CNA website](https://cna.erlef.org).

We do make mistakes, and there have been cases where additional information from a reporter has changed our assessment. If we overlooked an attack scenario or misunderstood how a library is used in practice, we absolutely want to hear about it.

However, disagreeing with our decision is not a reason for us to reassess a report. Neither is sending us an increasingly long version of the same argument. The fact that you managed to get another CNA to assign a CVE for a similar issue does not oblige us to do the same.

Our time is better spent dealing with actual vulnerabilities than having the same discussion for the tenth time.

I would encourage anyone doing security research to consider the users of the software when writing their reports. What would you want a user to do differently after reading the advisory? What is the actual risk to their application?

If the only thing that would change as a result of publishing a CVE is the number of CVEs attributed to you, we have no business publishing it.
