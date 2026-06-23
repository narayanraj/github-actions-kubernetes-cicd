# Architecture Overview

## Objective

Provide a repeatable deployment mechanism for cloud-native applications.

The architecture automates application delivery from source code commit to production deployment.

---

# Source Control Layer

GitHub stores:

* Application Source Code
* Infrastructure Code
* Deployment Manifests

All changes are tracked and auditable.

---

# CI Layer

GitHub Actions executes:

* Build Validation
* Unit Testing
* Security Scanning
* Artifact Creation

The objective is early issue detection.

---

# Container Layer

Docker packages applications into immutable artifacts.

Benefits:

* Consistency
* Portability
* Predictability

---

# Registry Layer

Amazon ECR stores versioned container images.

Provides:

* Version Control
* Secure Storage
* Kubernetes Integration

---

# Deployment Layer

Helm deploys applications into Amazon EKS.

Benefits:

* Reusability
* Versioning
* Rollbacks

---

# Operations Layer

Monitoring validates deployment success and application health.

This closes the feedback loop for continuous delivery.
