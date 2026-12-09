---
title: "sorona.xyz is not an authorized reporting channel for Erlang ecosystem vulnerabilities"
description: Neither the EEF CNA nor the Erlang/OTP project has authorized sorona.xyz to collect vulnerability reports on their behalf.
author: Jonatan Männchen
---

The website sorona.xyz presents itself as a bug bounty platform for open source projects. Among other projects, it lists Erlang/OTP and offers financial rewards for vulnerabilities found in the OTP distribution. According to the website, findings are validated by the platform before being reported to the security team of the affected project.

The Erlang/OTP project does not operate such a bug bounty program. Neither the Erlang/OTP project nor the Erlang Ecosystem Foundation CNA has any agreement with sorona.xyz.

If you submit a vulnerability to sorona.xyz, you have not reported it to the affected project.

# What happens to your report?

The submission terms of sorona.xyz explicitly reserve the right to "share and sell" submissions "to third parties, including affected vendors, customers, and intelligence partners". The platform also reserves the right to decide "whether, when, and to whom a Submission is disclosed, shared, or sold".

At the same time, the terms prohibit researchers from publicly disclosing their own findings without permission from the platform.

By submitting a vulnerability to sorona.xyz, you give a third party the right to sell information about an unpatched vulnerability without the consent of the affected project. You also give up control over its disclosure.

This is not a process we consider compatible with coordinated vulnerability disclosure.

# Where to report vulnerabilities

We expect security researchers to follow the security policy of the project they are reporting a vulnerability in.

- For Erlang/OTP, follow the [Erlang/OTP security policy](https://github.com/erlang/otp/security/policy).
- For other projects in the ecosystem, consult the `SECURITY.md` file or the Security tab of the respective repository.
- If you cannot find a security contact for a project, contact the [EEF CNA](https://cna.erlef.org). We can help coordinate the disclosure with the maintainers.

# Reporting through third parties

There are legitimate reasons for working with vulnerability clearing houses, and we are open to working with them. However, this requires an agreement on how vulnerability information is handled and how disclosure is coordinated with the affected projects.

We consider submitting an unpublished vulnerability to a clearing house that has no such agreement with the EEF CNA or the affected project to be irresponsible disclosure. Whether or not the clearing house eventually forwards the report to the project does not change that assessment.

Our [policy on intermediaries](https://cna.erlef.org/security-policy#34-reports-through-intermediaries) describes the requirements for working with the EEF CNA.

As with other cases of irresponsible disclosure:

- We will not collaborate with researchers or clearing houses responsible for the irresponsible disclosure.
- We will not credit them in our advisories or CVE records.

The possibility of receiving a financial reward does not absolve a researcher of their responsibilities under coordinated vulnerability disclosure.

# If you have already submitted a report to sorona.xyz

Please report the vulnerability directly to the affected project and let the maintainers know that you have already shared the details with sorona.xyz.

A subsequent report to the project does not undo the irresponsible disclosure, but we still want to receive the report. Our priority is to protect the users of the affected software.

We need to take into account that the vulnerability information may already have been shared with other parties when determining how to handle the disclosure and how urgently a fix needs to be released.
