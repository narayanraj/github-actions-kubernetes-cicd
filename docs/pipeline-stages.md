# Pipeline Stages

## Objective

The CI/CD pipeline automates application delivery from source code commit to production deployment.

Automation improves deployment speed, consistency, and reliability.

---

# Stage 1 – Source Control

Developers push code to GitHub.

Benefits:

* Version Control
* Collaboration
* Traceability

Every deployment starts from a commit.

---

# Stage 2 – Build Validation

The pipeline validates source code.

Checks include:

* Syntax validation
* Dependency validation
* Build verification

The objective is early failure detection.

---

# Stage 3 – Unit Testing

Automated tests execute.

Benefits:

* Prevent regressions
* Validate functionality
* Increase confidence

Deployment stops if tests fail.

---

# Stage 4 – Security Scanning

Security validation includes:

* Dependency scanning
* Secret scanning
* Container image scanning

Security is integrated into the delivery process rather than performed after deployment.

---

# Stage 5 – Docker Build

The application is packaged as a container image.

Benefits:

* Portability
* Consistency
* Reproducibility

Every environment receives the same artifact.

---

# Stage 6 – Publish to ECR

Images are stored in Amazon ECR.

Benefits:

* Versioning
* Secure storage
* EKS integration

Images become deployment artifacts.

---

# Stage 7 – Deployment

Helm deploys the application into EKS.

Deployment strategy:

Rolling Update

Benefits:

* Zero downtime
* Controlled rollout
* Reduced risk

---

# Stage 8 – Verification

Deployment verification includes:

* Pod readiness
* Service health
* Endpoint validation

The deployment is considered successful only after verification completes.

---

# Stage 9 – Monitoring

Monitoring begins immediately.

Metrics:

* Error rates
* Response time
* Resource consumption
* Availability

Observability completes the deployment lifecycle.
