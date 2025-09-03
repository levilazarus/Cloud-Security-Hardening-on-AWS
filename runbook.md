# Cloud Security Runbook

## Enroll Account
1. Enable CloudTrail (multi-region). Send logs to S3 with SSE and bucket policy.
2. Enable GuardDuty (link to master if org). Create findings export to S3.

## IAM Baselines
- Enforce MFA. Disable root access keys. Use roles over users.
- Apply least privilege with custom policies (see `IAM-policies/`).

## Network & WAF
- Restrict SGs to necessary ports. No 0.0.0.0/0 unless justified.
- Add WAF to ALB/CloudFront; turn on managed rule groups.

## Monitoring
- CloudWatch alarms on GuardDuty high-sev findings.
- Log metric filters for auth failures and policy changes.
