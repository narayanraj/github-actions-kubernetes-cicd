# Rollback Procedure

## Step 1

Identify deployment causing issue.

---

## Step 2

Review monitoring dashboards.

---

## Step 3

Execute rollback.

Helm:

helm rollback app 1

Kubernetes:

kubectl rollout undo deployment app

---

## Step 4

Verify:

Pods Healthy

Endpoints Reachable

Error Rates Normal

---

## Step 5

Document incident.

Perform RCA.

Implement corrective actions.