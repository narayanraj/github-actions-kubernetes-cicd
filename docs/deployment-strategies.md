# Deployment Strategies

## Objective

Deployment strategies determine how new versions are introduced into production.

The goal is minimizing risk while maintaining availability.

---

# Recreate Deployment

Old version removed.

New version deployed.

Advantages:

* Simple

Disadvantages:

* Downtime

Typically unsuitable for production systems.

---

# Rolling Deployment

Default Kubernetes strategy.

Process:

Old Pods
↓
New Pods
↓
Traffic Shift

Advantages:

* No downtime
* Controlled rollout

This is the primary strategy used in this project.

---

# Blue Green Deployment

Two environments exist simultaneously.

Blue = Current Version

Green = New Version

Traffic switches only after validation.

Advantages:

* Instant rollback
* Reduced risk

Disadvantages:

* Increased infrastructure cost

---

# Canary Deployment

Small percentage of traffic receives the new version.

Example:

10%
↓
25%
↓
50%
↓
100%

Advantages:

* Lower deployment risk
* Early issue detection

Disadvantages:

* More operational complexity

---

# Deployment Strategy Selection

For most workloads:

Rolling Deployment

For high-risk releases:

Blue Green

For business-critical systems:

Canary

The strategy should align with risk tolerance and operational maturity.
