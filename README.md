# Joseph Kordish

**Distinguished Engineer | SRE, Platform Infrastructure & Applied AI**

San Antonio, TX · Remote · Open to international relocation

[joe@kordish.rs](mailto:joe@kordish.rs) · [kordish.rs](https://kordish.rs) · [github.com/jkordish](https://github.com/jkordish) · [linkedin.com/in/jkordish](https://www.linkedin.com/in/jkordish)

## Summary

Distinguished Engineer with 20+ years in infrastructure and security, including 13+ years across Mandiant, FireEye, and Trellix. Defines platform architecture and builds multi-region AWS/Kubernetes systems, infrastructure delivery controls, and AI tools for incident investigation and human-approved remediation.

## Skills

- **Infrastructure:** AWS, Kubernetes (EKS), Karpenter, Linux, networking, IPv6
- **Delivery & Reliability:** Terraform, GitHub Actions, GitOps, incident response, SLOs/SLIs, Prometheus, Grafana
- **AI & Systems:** Amazon Bedrock, MCP, Rust, Python, shell scripting
- **Data Platforms:** Kafka/MSK, Spark/EMR, Flink, Apache Iceberg, OpenSearch
- **Cloud Security:** IAM, least-privilege design, FedRAMP-aligned infrastructure controls, PCI DSS

## Professional Experience

*Continuous engineering progression across Mandiant, FireEye, and Trellix since July 2013.*

### Distinguished Engineer, Site Reliability / Platform | Trellix
*Jan 2026 - Present*

- Designed and built an AI SRE platform using Amazon Bedrock and MCP tools, taking it from initial architecture to all 13 production EKS clusters; combined read-only investigation with human-approved remediation and chat-based review for on-call engineers.
- Defined the annual platform roadmap and established an engineering RFC process for approximately 19 EKS clusters across seven AWS regions; a design review prompted a redesign from batch provisioning to per-tenant workflows.
- Redesigned a shared configuration API to consolidate per-service reads from 9-37 calls to one, while a compatibility layer kept approximately 280 automation jobs unchanged.
- Consolidated infrastructure delivery across 20+ workspaces into GitHub Actions pipelines with OIDC federation, saved-plan applies, production approval gates, and nightly drift detection; upgraded the underlying Terraform estate of approximately 100 state files.
- Designed and validated a nonproduction streaming proof of concept in Terraform using MSK Serverless, EMR Serverless Spark, and Iceberg/Glue; kept lake writes in Spark and reserved Flink for application logic, then presented the design with AWS.
- Diagnosed and reversed a cloud networking cost regression across 12 production clusters in about a day; validated the change against approximately 105,000 downloads with zero observed errors.

### Principal Site Reliability Engineer | Trellix
*Jan 2022 - Dec 2025*

- Led multi-region EKS platform design around IPv6 networking, Karpenter provisioning, Spot capacity, and workload autoscaling.
- Built repeatable infrastructure provisioning and GitOps delivery with Terraform, Helm, and GitHub Actions.
- Built Rust CLI and Lambda automation for SRE workflows and expanded production observability with Prometheus, Grafana, and CloudWatch.

### Principal Site Reliability Engineer | FireEye (now Trellix)
*Jan 2021 - Dec 2021*

- Owned reliability across AWS container platforms, CI/CD, and data pipelines; addressed recurring failures through capacity tuning, retry behavior changes, and service simplification.

### Senior Site Reliability Engineer | FireEye
*Jan 2018 - Jan 2021*

- Migrated legacy services to EKS with immutable deployments and health-based rollout gates.
- Applied serverless patterns to batch and ETL processing.

### Site Reliability Engineer | FireEye
*Jan 2014 - Jan 2018*

- Automated infrastructure and deployments with Ansible and Terraform; built ETL platforms using EMR, AWS Data Pipeline, and Lambda.

### Site Reliability Engineer | Mandiant
*Jul 2013 - Dec 2013*

- Built TeamCity CI/CD pipelines and replaced Bash deployment scripts with Ansible workflows.

## Earlier Experience

### Senior Technologist | Trans-Tel Central
*Apr 2012 - Jul 2013*

- Led PCI assessments and developed repeatable compliance processes for client environments.

### Technology Consultant III | Hewlett-Packard
*Sep 2010 - Mar 2012*

- Managed 1,000+ VMware virtual machines for USAMITC and automated operations with PowerCLI.

### Computer Security Engineer | TASC Inc.
*Sep 2007 - Sep 2010*

- Designed VMware infrastructure for the U.S. Air Force and conducted enterprise vulnerability assessments.

### Network Security Analyst | MacAulay Brown
*Nov 2006 - Sep 2007*

- Monitored the Air Force Global Information Grid and responded to incidents with AFCERT.

### Information Protection Technician | United States Air Force
*Oct 2000 - Oct 2006*

- Led a team of eight delivering boundary protection, vulnerability assessment, and intrusion detection.

## Selected Projects

### Tend | Independent AI systems research
https://tendlabs.rs

- Develop a native Rust investigator that learns from controlled experiments, retains models and reusable tests, and applies that knowledge to later investigations.
- Implement permission boundaries, separate result checking, and recovery after process interruptions; compare learning mechanisms with conventional baselines and document where simpler methods match or outperform them.

### Guild | Rust/WASM operational automation (pre-alpha)
https://github.com/jkordish/Guild

- Build a Rust/Wasmtime runtime with host-enforced permissions and persistent records of successful, failed, and rejected runs; provide CLI and MCP interfaces for inspecting code identity, permissions, and outcomes.

## Education

- **M.S., Information Assurance & Security (Network Defense)**, Capella University, 2016, *Summa Cum Laude*
- **B.S., Psychology**, Capella University, 2015, *Summa Cum Laude*

## Certifications

CISSP • RHCSA • Security+

## Open Source / Community

Rust Language Release Team volunteer (2018 - 2020): testing, documentation, and community support.
