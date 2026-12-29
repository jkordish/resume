# Joseph Kordish

**Distinguished Engineer | SRE, Platform Infrastructure & Applied AI**

San Antonio, TX · Remote · Open to international relocation

[joe@kordish.rs](mailto:joe@kordish.rs) · [kordish.rs](https://kordish.rs) · [github.com/jkordish](https://github.com/jkordish) · [linkedin.com/in/jkordish](https://www.linkedin.com/in/jkordish)

## Summary

Distinguished Engineer with 20+ years in infrastructure and security, including 13+ years across Mandiant, FireEye, and Trellix. Builds and operates multi-region AWS/Kubernetes platforms and production AI tools for SRE. Hands-on technical leadership spans reliability, cloud delivery, distributed data systems, and operational automation, from architecture and implementation through rollout and incident response.

## Skills

- **Cloud & Platform:** AWS, Kubernetes (EKS), Karpenter, multi-region architecture, Linux, networking, IPv6
- **Automation & Delivery:** Terraform, Helm, Ansible, Packer, GitHub Actions, GitOps, CI/CD
- **Reliability & Operations:** SLOs/SLIs, incident response, post-incident reviews, capacity planning, autoscaling, runbooks
- **Observability:** Prometheus, Grafana, CloudWatch, Fluent Bit, New Relic
- **Applied AI:** Amazon Bedrock, MCP tooling, model tiering, AI-assisted triage, human-approved remediation
- **Data Platforms:** Kafka/MSK, Flink, OpenSearch, EMR/Spark, Apache Iceberg, Glue, S3, Lambda
- **Security & Governance:** Cloud governance, FedRAMP-aligned infrastructure controls, PCI DSS, SOC 2, vulnerability assessment
- **Systems Tooling:** Rust, Python, Go, shell scripting, CLI and AWS Lambda automation

## Professional Experience

*Continuous engineering progression across Mandiant, FireEye, and Trellix since July 2013.*

### Distinguished Engineer, Site Reliability / Platform | Trellix
*Jan 2026 - Present*

- Created an AI SRE platform and took it from initial architecture through rollout across all 13 production EKS clusters, integrating Amazon Bedrock and MCP tooling for alert triage, Kubernetes diagnosis, and human-approved remediation.
- Defined the annual platform roadmap and established an engineering RFC process for AWS/Kubernetes infrastructure spanning approximately 19 clusters in seven regions, covering platform lifecycle, delivery automation, resilience, and observability.
- Established a common infrastructure delivery model across 20+ workspaces, with GitHub Actions, OIDC federation, production approval gates, and automated drift detection; modernized the underlying Terraform estate of approximately 100 state files.
- Redesigned a shared configuration API supporting approximately 280 automation jobs, preserving client compatibility while consolidating per-service reads from 9-37 API calls to one.
- Resolved a systemic cloud networking cost regression across 12 production clusters in about a day; validated the production change against approximately 105,000 downloads with zero observed errors.
- Designed a serverless streaming alternative and validated it through an end-to-end, nonproduction Terraform proof of concept using MSK Serverless, EMR Serverless Spark, and Apache Iceberg/Glue; presented the design with AWS.

### Principal Site Reliability Engineer | Trellix
*Jan 2022 - Dec 2025*

- Led multi-region, multi-cluster EKS platform design with IPv6 networking, Karpenter provisioning, and Spot capacity strategies.
- Automated infrastructure provisioning and GitOps delivery with Terraform, Helm, and GitHub Actions.
- Expanded horizontal and vertical pod autoscaling and serverless patterns to reduce manual operations and excess capacity.
- Improved visibility across AWS and Kubernetes with Prometheus, Grafana, CloudWatch, Fluent Bit, and New Relic.
- Built Rust CLI tools and Lambda functions to automate SRE workflows.

### Principal Site Reliability Engineer | FireEye (now Trellix)
*Jan 2021 - Dec 2021*

- Owned reliability for AWS production systems spanning container platforms, CI/CD, and data pipelines.
- Addressed recurring incidents through capacity tuning, safer retry behavior, and simplification of multi-tier services.

### Senior Site Reliability Engineer | FireEye
*Jan 2018 - Jan 2021*

- Migrated legacy services to EKS with immutable deployments and health-based rollout gates.
- Operated multiple EKS clusters supporting critical services with security and compliance requirements.
- Applied serverless patterns to batch and ETL workloads to reduce operational toil and limit failure impact.

### Site Reliability Engineer | FireEye
*Jan 2014 - Jan 2018*

- Automated infrastructure and deployment workflows with Ansible, Terraform, Packer, and Consul.
- Built ETL and data-processing platforms with EMR, AWS Data Pipeline, and Lambda.
- Documented runbooks and operating procedures for deployment and incident response.

### Site Reliability Engineer | Mandiant
*Jul 2013 - Dec 2013*

- Built TeamCity CI/CD pipelines and replaced Bash deployment scripts with Ansible workflows.

## Earlier Experience

### Senior Technologist | Trans-Tel Central
*Apr 2012 - Jul 2013*

- Led PCI assessments and developed repeatable compliance processes for client environments.

### Technology Consultant III | Hewlett-Packard
*Sep 2010 - Mar 2012*

- Managed 1,000+ VMware virtual machines for USAMITC and automated routine operations with PowerCLI.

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

- Develop a native Rust investigator that learns from permitted observations, tests predictions, and retains evidence for later investigations and independently checkable results.
- Implement durable recovery that preserves evidence, authority, and spent work; compare adaptive methods with conventional baselines and document where simpler approaches match or outperform them.

### Guild | Rust/WASM automation runtime (pre-alpha)
https://github.com/jkordish/Guild

- Develop a Rust/Wasmtime automation runtime with capability permissions enforced by the host, durable execution and evidence records, signed bundles, OCI distribution, and a stdio MCP interface.

## Education

- **M.S., Information Assurance & Security (Network Defense)**, Capella University, 2016, *Summa Cum Laude*
- **B.S., Psychology**, Capella University, 2015, *Summa Cum Laude*

## Certifications

CISSP • RHCSA • Security+

## Open Source / Community

Rust Language Release Team volunteer (2018 - 2020): testing, documentation, and community support.
