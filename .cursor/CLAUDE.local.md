# Local Preferences

## RCA Template

When creating RCA documents, use this structure:

```markdown
# RCA: [Incident Title]

## Affected Systems

| Field       | Value |
|-------------|-------|
| Cluster     | arn:aws:eks:region:account:cluster/name or gke_project_zone_cluster |
| Environment | Name (e.g., stg07-insight-eu) |
| Namespace   | namespace-name |
| Deployments | affected-deployment-names |
| URL         | https://affected-url.com |

## Summary of the Problem

Brief description of what happened, when it was detected, and the user impact.

## Investigation

Document the complete troubleshooting process with commands and their output:

```bash
k get pods -n namespace
```

```
NAME                    READY   STATUS    RESTARTS   AGE
app-xyz-123             0/1     Error     5          2h
```

(continue with each investigation step...)

## Resolution

What was done to fix the issue:

```bash
k scale deployment app --replicas=2 -n namespace
```

Verified service restored:

```bash
curl -s -o /dev/null -w "%{http_code}" https://affected-url.com
```

```
200
```

### Permanent Fix (if applicable)

**PR:** https://bitbucket.org/repo/pull-requests/####

| File | Change |
|------|--------|
| filename.yaml | Description of change |
```

## RCA Writing Style
- No timeline sections, lessons learned, or preventive measures unless requested
- No celebratory language or status checkmarks
- Keep it concise and factual

## Command Shortcuts

```bash
# Quick pod status
k get pods -n $NS -o wide

# Pod logs with tail
k logs -n $NS $POD --tail=100 -f

# Describe with events
k describe pod -n $NS $POD | tail -20

# Service endpoints check
k get endpoints $SVC -n $NS

# Helm release status
helm3 list -n $NS

# Rollout restart
k rollout restart deployment $DEPLOY -n $NS

# Scale deployment
k scale deployment $DEPLOY --replicas=2 -n $NS
```

## Common Debugging Patterns

```bash
# Check service selector vs pod labels
k get svc $SVC -n $NS -o jsonpath='{.spec.selector}' | jq
k get pods -n $NS --show-labels | grep -i $LABEL

# DNS resolution test from pod
k exec -n $NS $POD -- nslookup $HOSTNAME

# Check recent events
k get events -n $NS --sort-by='.lastTimestamp' | tail -20

# Resource usage
k top pods -n $NS --sort-by=memory
```
