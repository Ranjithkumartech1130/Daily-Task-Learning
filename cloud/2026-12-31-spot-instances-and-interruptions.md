# Spot Instances: Cheap Compute That Can Be Taken Back

**Date:** 2026-12-31 · **Category:** Cloud

## What it is
**Spot Instances** (AWS EC2; GCP and Azure call theirs Spot VMs) run on spare
cloud capacity at a large discount. AWS states savings of **up to 90%** compared
with On-Demand prices. The catch: the provider can **interrupt** (terminate, stop
or hibernate) the instance when it needs the capacity back. On EC2 you get a
**two-minute warning** before that happens.

## Why it matters
Batch jobs, CI runners, data processing, ML training with checkpoints and
stateless web workers behind a load balancer can often run on Spot and cut the
compute bill sharply. Knowing how to handle interruptions is what makes that safe.

## Key points
- **Good fits**: work that is stateless, retryable or checkpointed. **Bad fits**:
  a single database server, anything that can't lose a node without downtime.
- **Two signals on EC2**:
  - *Rebalance recommendation*: the instance is at elevated risk; you may get it
    earlier than the interruption notice, so you can start moving work.
  - *Interruption notice*: about two minutes before the action.
  Both are visible in instance metadata and as Amazon EventBridge events.
- **Diversify**: allow many instance types and every Availability Zone. AWS's best
  practices suggest being flexible across at least 10 instance types per workload
  and using the `price-capacity-optimized` allocation strategy in Auto Scaling
  groups, which picks the pools least likely to be interrupted at a low price.
- **Mix** On-Demand for the minimum baseline with Spot for the rest.
- Make work **resumable**: checkpoint training to S3 every N minutes, keep job
  queues outside the instance (SQS), and drain from the load balancer on notice.

## Example: watching for an interruption from inside the instance
```bash
#!/usr/bin/env bash
# spot-watch.sh - poll instance metadata (IMDSv2) and drain on interruption
set -euo pipefail
IMDS=http://169.254.169.254/latest

token() {
  curl -s -X PUT "$IMDS/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600"
}

while true; do
  TOKEN=$(token)
  # 404 = no interruption scheduled; 200 = JSON like {"action":"terminate","time":"..."}
  code=$(curl -s -o /tmp/action.json -w '%{http_code}' \
         -H "X-aws-ec2-metadata-token: $TOKEN" "$IMDS/meta-data/spot/instance-action")
  if [ "$code" = "200" ]; then
    echo "interruption notice: $(cat /tmp/action.json)"
    systemctl stop my-worker        # worker saves a checkpoint on SIGTERM
    exit 0
  fi
  # earlier warning: elevated risk of interruption
  if curl -sf -H "X-aws-ec2-metadata-token: $TOKEN" \
       "$IMDS/meta-data/events/recommendations/rebalance" >/dev/null; then
    echo "rebalance recommendation received, stop taking new jobs"
  fi
  sleep 5
done
```
Worked case: a nightly training job takes 6 hours. Saving a checkpoint every 15
minutes means an interruption loses at most 15 minutes of work, and a replacement
Spot instance picks up from the last checkpoint. Even after a couple of
interruptions, running on Spot can still cost far less than one On-Demand run.

## Takeaway
Spot is the same hardware at a deep discount, with the condition that it can be
reclaimed. Use it for interruptible work, spread across many instance types and
zones, and treat the rebalance and two-minute signals as "checkpoint and drain now".
