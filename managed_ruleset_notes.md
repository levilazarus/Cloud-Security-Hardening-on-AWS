# AWS WAF Notes

- Attach AWS Managed Rule Groups (e.g., `AWSManagedRulesCommonRuleSet`, `AWSManagedRulesSQLiRuleSet`, `AWSManagedRulesKnownBadInputsRuleSet`).
- Add an IPSet for blocking abusive IPs (example JSON below).