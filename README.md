# Cloud Security Hardening (AWS)

## 📌 Goal
Secure a simple AWS workload by enforcing least-privilege IAM, enabling GuardDuty, and applying WAF protections.

## 🛠 Services
- **IAM** (users/roles/policies), **CloudTrail**, **GuardDuty**, **AWS WAF**, **S3**, **EC2/ALB** (as needed)

## 🔐 Hardening Tasks
1. Enable **CloudTrail** and centralize logs to S3 (with SSE).
2. Enable **GuardDuty** and export findings (JSON) to `GuardDuty-reports/`.
3. Apply **WAF** rules (SQLi/XSS) to ALB/CloudFront.
4. Enforce **IAM least privilege** with custom policies.
5. Configure **security groups** and restrict public access.
6. Turn on **MFA** for IAM users; use **IAM roles** for services.

## 📁 Structure
```
Cloud-Security-Hardening/
├── IAM-policies/
│   ├── readonly-policy.json
│   └── s3-restrict-bucket-policy.json
├── GuardDuty-reports/
│   └── sample_finding.json
├── WAF/
│   ├── managed_ruleset_notes.md
│   └── sample_ipset.json
├── docs/
│   └── runbook.md
└── README.md
```
