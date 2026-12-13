# Awesome-Core-HRIS

## Top Core HRIS Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Employee System of Record, Core HR Administration & Self-Hosted HR Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Core HRIS (Human Resources Information System)**. These tools serve as the authoritative system of record for employee data—covering everything from basic employee directories and org charts to full HR administration platforms that feed payroll, benefits, and talent management downstream.

**Examples** include BambooHR, HiBob, Rippling, Deel HR, Personio, and Frappe HR (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted core HR, open-source employee data management, and community-driven HR administration—ideal for organizations seeking data sovereignty and avoiding per-employee SaaS fees that compound across headcount. The open-source landscape is genuinely mature: **Frappe HR** provides a modern, 100% open-source HR and payroll powerhouse with ERPNext integration [citation:2], **Horilla HRMS** offers a genuinely free, standalone modern HRMS with biometric attendance and salary rules [citation:2], and **Odoo HR** delivers a complete modular ERP suite with recruitment, leaves, and appraisals [citation:2].

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[BambooHR](https://www.bamboohr.com/)**  
  **The SMB standard for core HR with transparent pricing.** **Core: $10/employee/month** includes employee records, custom reports, workflows, time-off management, and hiring/onboarding [citation:3][citation:14]. **Pro: $17** adds performance reviews and recognition; **Elite: $25** adds compensation management and salary benchmarking [citation:3]. **Volume discounts applied automatically**; 15% nonprofit discount [citation:3]. Best for small to mid-sized companies wanting a proven, easy-to-use core HR foundation.

- **[HiBob](https://www.hibob.com/)**  
  **Modern HR platform built for growing companies.** **Core includes the Bob AI Companion, employee database, document management, time off, lifecycle workflows, integrations, analytics, and mobile app** [citation:4]. **Pricing is customized based on company size, needs, and modules selected**—typically per-employee with modular add-ons [citation:4]. Best for scaling organizations wanting a modern, modular HRIS with AI assistance built in.

- **[Rippling](https://www.rippling.com/)**  
  **Unified HR, IT, and Finance platform.** **Starting at $8 per month per user** [citation:5]. Unlike standalone HRIS tools, Rippling manages HR, payroll, benefits, devices, apps, and more in one platform. Best for companies wanting to consolidate HR and IT administration under a single system.

- **[Deel HR](https://www.deel.com/)**  
  **Global-first HRIS built for distributed workforces.** **Deel HR Core: $5 per employee per month** includes worker profiles, org chart, roles, time off, time attendance, job architecture, and global compliance [citation:10]. **Advanced: $19** adds performance reviews, goals, and LMS; **Elite: $29** adds compensation cycles and headcount planning [citation:10]. **No setup fees** [citation:10]. Best for companies with global teams wanting affordable core HR with optional performance and payroll modules.

- **[Personio](https://www.personio.com/)**  
  **European HRIS for SMBs with transparent entry pricing.** **HR plans start at €7.60 per employee/month** for companies with 50+ employees; **for up to 49 employees, HR + Payroll starts at €14 per employee/month** [citation:8]. **Payroll: €5 per employee/month** as an add-on [citation:8]. **12-month minimum term**; one-time setup fee applies [citation:8]. Best for European companies wanting a localized HRIS with payroll integration.

- **[Namely](https://www.namely.com/)**  
  **HR and payroll platform with a published entry point.** **Namely Now: from $9 per employee/month** covers payroll and HR [citation:9]. **Plus, Plus People, and Complete tiers are quoted** and add recruiting, performance, benefits, and managed services [citation:9]. **Implementation fees $5K–$25K** reported by buyers [citation:9]. Best for mid-market companies wanting an integrated HR and payroll platform with flexible contract terms.

- **[Workday HCM](https://www.workday.com/)**  
  **Enterprise HCM standard for large organizations.** **Pricing is quote-only**, based on employee count (FTEs), modules, and contract term [citation:7]. **Implementation costs often equal or exceed first-year subscription** (1–2× annual) [citation:7]. **Multi-year terms (typically 3 years) unlock lower per-employee rates** [citation:7]. Best for enterprises (1,000+ employees) needing comprehensive HCM with deep configurability and scale.

## Open-Source GitHub Projects

- **[Frappe HR](https://github.com/frappe/hrms)**  
  **The most complete open-source HR and payroll platform with ERPNext integration.** **GPL-3.0**, Python/Frappe Framework [citation:2]. **100% open-source with no feature gates**—includes employee lifecycle, onboarding, leave, attendance, expense claims with multi-level approvals, **performance management**, and **automated payroll with salary structures and tax slabs** [citation:2]. **Mobile app** for field check-in and leave approvals. **Seamless ERPNext accounting integration**. **Best for growing teams (20–200 employees)** wanting HR and payroll unified with business operations on a single self-hosted platform.

- **[Horilla HRMS](https://github.com/horilla/horilla-hr)**  
  **The most genuinely free standalone open-source HRMS.** **LGPL-2.1**, Python/Django/PostgreSQL/SQLite [citation:2]. **End-to-end recruitment, biometric attendance, salary rules, leave tracking, and asset management** [citation:2]. **No paid tiers or feature gates**—completely free. **Docker deployment available**. **Best for organizations wanting a modern, fully free HRMS** without enterprise licensing or feature locks.

- **[Odoo HR](https://github.com/odoo/odoo)**  
  **Complete modular ERP suite with full HR capabilities.** **LGPL-3.0**, Python/PostgreSQL/JavaScript [citation:2]. **Recruitment pipeline, employee directory, leaves, expenses, and appraisal workflows** [citation:2]. **Tight integration with Odoo Accounting, Project, and CRM**. **Trade-off**: Community edition lacks payroll and some advanced HR features—those require Odoo Enterprise. **Best for teams already on Odoo** wanting HR integrated with business operations.

- **[OrangeHRM](https://github.com/orangehrm/orangehrm)**  
  **Battle-tested, globally recognized open-source HR platform.** **GPL-2.0**, PHP/Symfony/MySQL [citation:2]. **Core employee records, time tracking, leave administration, and reporting** [citation:2]. **Free Starter edition** with core features; advanced features (recruitment, performance) are part of the paid Advanced tier. **Best for organizations wanting a proven, widely deployed HR foundation** without licensing fees for core functionality.

- **[IceHrm](https://github.com/gicehrm/icehrm)**  
  **Lightweight and straightforward self-hosted HR tool.** **Apache-2.0**, PHP/JavaScript/MySQL [citation:2]. **Employee directory, time card attendance, document management, and basic payroll** [citation:2]. **Best for small teams** wanting a simple core HR system without complexity.

- **[Sentrifugo](https://github.com/sentrifugo/sentrifugo)**  
  **Feature-rich free HRMS with deep configurability.** **GPL-3.0**, PHP/Zend Framework/MySQL [citation:2]. **Appraisal management, candidate background checks, exit interviews, time off, and leave policies** [citation:2]. **No paid tiers or feature gates**. **Best for cost-sensitive organizations** wanting a fully free HRMS with appraisal and exit management features.

### Additional Strong Open-Source Options

- **Ever Gauzy** (AGPL-3.0) — **Full-spectrum business management platform** unifying HR, ATS applicant tracking, employee contracts, time tracking, and project budgeting [citation:2]. Best for organizations wanting HR within a broader business management suite.
- **Wukong HRM** (Apache-2.0 / Commercial Dual) — **Enterprise-grade HR suite** featuring complete hiring lifecycle, candidate management, onboarding workflows, KPI reviews, and compensation [citation:2]. Best for enterprises wanting a feature-rich, dual-licensed HR platform.
- **Headcount** (AGPL-3.0) — **Modern, minimalist headcount and employee directory** with self-service profiles, department org charts, and PTO management [citation:2]. Best for small teams wanting a clean, focused employee directory.
- **iBizEHR** (MIT) — **Modular, model-driven HR platform** for enterprises needing 100% MIT-licensed code for local data sovereignty and custom UI generation [citation:2]. Best for organizations requiring fully permissive licensing.
- **Urlaubsverwaltung** (Apache-2.0) — **Specialized self-hosted leave and absence management** handling vacation allowances, sick leave documentation, and overtime tracking [citation:2]. Best for teams needing focused absence management alongside a core HRIS.

**Frameworks for building custom systems**: Choose **Frappe HR** for a complete HR + payroll platform with ERPNext integration, **Horilla HRMS** for a genuinely free standalone HRMS, or **Odoo HR** for HR within a broader ERP. For lightweight needs, **IceHrm** or **Headcount** provide focused employee directory and attendance tracking.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Core HRIS platforms handle sensitive employee PII including SSNs, bank details, and salary data; enforce encryption at rest and in transit, role-based access, and compliance with applicable employment and data protection regulations.
- **Core HRIS is the system of record—data quality determines project success.** Industry surveys show **78% of HR and HRIS professionals believe data quality deteriorates when an HR system is poorly adopted** [citation:1]. **Interfaces between Core HR and payroll/ERP are a common failure point**—even same-vendor solutions do not simply plug in [citation:1]. **Commercial pricing varies dramatically**: BambooHR publishes **$10–$25/employee/month** [citation:3], Personio starts at **€7.60–€14/employee/month** [citation:8], and Workday is quote-only with **implementation costs often equaling or exceeding first-year subscription** [citation:7]. **Open-source options are genuinely functional**: Frappe HR is the most complete with payroll and ERPNext integration [citation:2], Horilla HRMS is fully free with no feature gates [citation:2], and OrangeHRM offers a proven free Starter edition [citation:2]. Validate whether you need a managed core HRIS (BambooHR, HiBob) or a self-hosted platform (Frappe HR, Horilla) before committing.

---

**Made for HR administrators, people operations teams, and organizations building employee data infrastructure.**  
Let's make Core HRIS more open, accurate, and employee-centric.
