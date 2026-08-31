# Case NN — [Short descriptive title]

**Project:** [which of your 9 projects this happened on]
**Date:** [when]

## Symptom
What was actually observed — the error, the behavior, what a user/monitor reported. Be specific (exact error text, pod status, alert name).

## Investigation
Step-by-step what you checked, in order, with the actual commands used:
```bash
kubectl describe pod <name>
kubectl logs <name> --previous
kubectl get events --sort-by=.lastTimestamp
```
Include what each command told you and what it ruled out — this is the part interviewers care about most, not just the fix.

## Root Cause
The actual underlying issue, one or two sentences. Not "pod crashed" — the *why*: e.g. "OOMKilled — memory limit set to 128Mi but model loading at startup needs ~400Mi peak."

## Fix
What you changed, with the actual diff/yaml if relevant.

## Prevention
What you changed going forward so this class of issue doesn't recur — a resource limit review process, an added liveness probe, an alert threshold, a runbook entry.

---

*Delete this instruction block before publishing a real case:*
*Fill one case per file (`01-<slug>.md`, `02-<slug>.md`...). Keep company/client specifics generic if the project was paid work — describe the technical problem, not internal names.*
