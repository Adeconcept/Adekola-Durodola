# Application Security | Product Security | DevSecOps

I’m Adekola Durodola, a CompTIA Security+ certified practitioner with more than six years in digital product design. Working in product design taught me to ask who can take an action, what can go wrong for the customer, and what evidence a team would need to investigate. I bring those questions to application security reviews and release decisions.

**Contact** · [LinkedIn](https://www.linkedin.com/in/dk12/) · [Personal website](https://adekoladurodola.com)

## Baseline

I built Baseline for founders who want to run their first security review and know what to fix next. A founder can record a gap, give the follow-up an owner and a due date, then record what they checked after the fix. The app runs locally with Node.js and stores the workspace in SQLite. Codex helped with implementation and automated testing. [Source and local setup](https://github.com/Adeconcept/baseline-security)

## Velora Secure Commerce

Could one customer read another customer’s order? Could Operations establish who marked a disputed order as shipped? I set the requirements for a local Flask storefront with synthetic accounts, then tested those questions in Burp Suite, Firefox and SQLite. Codex helped me implement the controls, tests and CI workflow and prepare the documentation. [Project and local setup](https://github.com/Adeconcept/velora-appsec-devsecops)

- **Customer privacy.** I confirmed that Morgan could open her own order (200) before requesting the same order as Avery (404). The denied response contained none of Morgan’s private order details. I exercised 11 of 12 assessment cases manually and mapped selected controls to OWASP ASVS. [Manual comparisons](https://github.com/Adeconcept/velora-appsec-devsecops/blob/main/reports/manual-security-validation.md) · [ASVS mapping](https://github.com/Adeconcept/velora-appsec-devsecops/blob/main/docs/assessment/asvs-traceability.csv)
- **Release decisions.** Five required GitHub Actions jobs cover regressions, dependency auditing, dependency changes, Python CodeQL and passive ZAP scanning. The final fulfillment revision passed all five, including 56 regression tests. [Fulfillment CI run](https://github.com/Adeconcept/velora-appsec-devsecops/actions/runs/47188287688)
- **Browser controls.** Across the same four public requests, ZAP’s missing CSP, framing and nosniff counts fell from 3, 2 and 4 to zero each. Four server-version disclosures and one informational attribute reflection remained. [Before-and-after comparison](https://github.com/Adeconcept/velora-appsec-devsecops/blob/main/portfolio/browser-security-hardening.md)
- **Shipment accountability.** The status change and its audit event commit together. After a successful shipment, I checked the stored order reference, operator account, transition from processing to shipped and UTC timestamp. Automated tests separately exercised rollback and competing requests. [Transaction and evidence](https://github.com/Adeconcept/velora-appsec-devsecops/blob/main/portfolio/fulfillment-auditability.md)

## Cloud security and identity governance

**AWS Cloud Security Posture Review.** I inspected IAM, S3 and CloudTrail in my authorized AWS learning account, using a fictional business context to prioritize the findings. A long-lived administrative key and a missing multi-region trail raised different risks. The key could provide persistent access, while the missing trail limited investigation history. I documented owners, proposed changes and closure checks. All four findings remain open in the published register. [Findings register](https://github.com/Adeconcept/Velora-GmbH/blob/project/AWS-Cloud-security-posture-review/Findings/Cloud-posture-findings.csv) · [Retest plan](https://github.com/Adeconcept/Velora-GmbH/blob/project/AWS-Cloud-security-posture-review/Reports/AWS-cloud-security-posture-report.md)

**Identity and Access Governance.** I reviewed 25 synthetic identities for issues such as enabled leavers, expired guest access and privileges retained after a role change. The committed register contains 27 review rows, including two simulated business-owner decisions. An enabled leaver called for disabling access. Deciding whether a finance user should retain former support privileges required comparing the role with the business need. [Access decisions](https://github.com/Adeconcept/Velora-GmbH/blob/project/Identity-and-access-governance/Registers/Access-review-result.csv) · [PowerShell review logic](https://github.com/Adeconcept/Velora-GmbH/blob/project/Identity-and-access-governance/Scripts/Invoke-IdentityAccessReview.ps1)

## Governance, risk and compliance

In a simulated security program assessment, I turned a risk register into a 90-day treatment plan with an owner and completion evidence for each action. In a separate fictional vendor review, I recommended holding expanded user-level analytics until the vendor supplied missing evidence and privacy owners reviewed the proposed processing. [Risk treatment plan](https://github.com/Adeconcept/Velora-GmbH/blob/project/Security-program-risk-assessment-project/Reports/90-day-risk-treatment-plan.md) · [Vendor decision memo](https://github.com/Adeconcept/Velora-GmbH/blob/project/Control-and-compliance-vendor-review/Vendor/Vendor-decision-memo.md)

## Additional security experience

In my Home SOC lab I used Sysmon to inspect Windows endpoint activity, Splunk to test threat-hunting hypotheses and Wireshark to investigate network traffic. In a separate authorized Ubuntu lab, I compared credentialed Nessus scans before and after a firewall change. [Home SOC lab](https://github.com/Adeconcept/Home-SOC-Lab) · [Vulnerability management and rescan](https://github.com/Adeconcept/Velora-GmbH/blob/project/Vulnerability-management/Reports/Baseline-versus-rescan-evaluation-table.md)

## Skills and direction

My strongest work is in [application testing and security gates](#velora-secure-commerce), [cloud configuration and access review](#cloud-security-and-identity-governance), and [risk and control evaluation](#governance-risk-and-compliance). I’m interested in Application Security, Product Security and DevSecOps roles, alongside Cloud Security and IAM. I’m studying AI Security and will add that work when I have evidence to share.
