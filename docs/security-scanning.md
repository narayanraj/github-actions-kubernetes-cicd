# Security Scanning

## Objective

Identify vulnerabilities before software reaches production.

Security should be integrated into the CI/CD pipeline.

---

# Dependency Scanning

Checks:

* Open-source libraries
* Known vulnerabilities
* Outdated packages

Benefits:

* Reduced attack surface
* Improved compliance

---

# Secret Detection

Scans source code for:

* API Keys
* Tokens
* Passwords
* Certificates

Secrets should never be committed to repositories.

---

# Container Image Scanning

Scans Docker images for:

* Vulnerable packages
* Misconfigurations
* Unsupported software

Benefits:

* Reduced production risk

---

# Infrastructure Validation

Terraform code should be validated for:

* Security Groups
* IAM Permissions
* Network Exposure

Infrastructure security is as important as application security.

---

# Security Gates

Deployments should stop when critical vulnerabilities are detected.

The objective is preventing insecure releases rather than detecting them later.
