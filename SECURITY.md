# Security

## Reporting a vulnerability

Do not open a public issue for secrets, credential leaks, or exploitable defects. Report them privately:

https://github.com/sanjeev0120test/k8AWS/security/advisories/new

## Merge policy

The `main` ruleset requires a pull request plus `validate` and `secrets scan`.
`validate` runs Terraform fmt/validate, TFLint, yamllint, and kubeconform.
Dependabot security fixes merge only after checks succeed. Non-security major updates stay open.
Direct pushes to `main` are blocked.
