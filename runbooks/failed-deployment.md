# Failed Deployment Runbook

## Symptoms

Deployment completes but application unavailable.

---

## Investigation

Check:

kubectl get pods

kubectl describe pod

kubectl logs

---

## Common Causes

CrashLoopBackOff

Missing Secrets

ImagePullBackOff

Configuration Errors

---

## Recovery

Rollback deployment.

Restore previous version.

Validate service health.

---

## Prevention

Pre-deployment validation.

Health checks.

Deployment testing.