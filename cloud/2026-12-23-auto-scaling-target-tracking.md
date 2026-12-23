# Auto Scaling with Target Tracking Policies

**Date:** 2026-12-23 · **Category:** Cloud

## What it is
**Auto scaling** adds or removes servers automatically as load changes. With a
**target tracking** policy you pick a metric and a target value, for example "keep
average CPU at 50%", and the cloud provider adjusts capacity to hold the metric near that
target, much like a thermostat holds a room temperature. On AWS this is an EC2 Auto
Scaling group (ASG) policy; the same idea appears in ECS service scaling, DynamoDB
capacity and Kubernetes' Horizontal Pod Autoscaler.

## Why it matters
Sizing for peak traffic wastes money most of the day; sizing for average traffic falls
over at peak. Target tracking gives you capacity that follows demand with one number to
tune, instead of hand-writing many "if CPU > X add N" rules.

## How it works
- The ASG has **min**, **max** and **desired** capacity. Scaling only moves desired
  capacity between min and max, so set max as a cost guardrail and min for baseline
  availability (at least 2 across Availability Zones).
- The policy creates and manages CloudWatch alarms for you; don't edit or delete them.
- It **scales out quickly and scales in more cautiously**, to avoid removing capacity you
  are about to need again.
- Built-in metrics for EC2 ASGs: average CPU (`ASGAverageCPUUtilization`), average
  network in/out per instance, and request count per target behind an Application Load
  Balancer (`ALBRequestCountPerTarget`). You can also use a custom CloudWatch metric.
- Choose a metric that **rises and falls in proportion to the number of instances**.
  CPU or requests per target work well; total queue length does not (use backlog *per
  instance* instead).
- New instances need time to boot and warm up. Use a launch template with a fast-starting
  image, health checks from the load balancer, and the instance warm-up setting so new
  instances don't skew the average before they're serving.
- Leave headroom: a 50–70% CPU target absorbs a sudden spike while new instances launch.
- For predictable daily patterns, combine with **scheduled** or **predictive** scaling.

## Example
Attach a policy that keeps an ASG's average CPU near 50% (AWS CLI):
```bash
cat > config.json <<'EOF'
{
  "TargetValue": 50.0,
  "PredefinedMetricSpecification": {
    "PredefinedMetricType": "ASGAverageCPUUtilization"
  }
}
EOF

aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-asg \
  --policy-name cpu50-target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://config.json

# Check the policy and recent scaling activity
aws autoscaling describe-policies --auto-scaling-group-name web-asg
aws autoscaling describe-scaling-activities --auto-scaling-group-name web-asg --max-items 5
```
Worked case: 4 instances average 80% CPU against a 50% target. Load spread over more
instances drops roughly in proportion, so the policy aims for about 4 × 80 / 50 = 6.4 →
7 instances (capped by max). When the evening traffic drops and CPU sits around 20%, it
gradually removes instances, never going below min.

## Takeaway
Pick one metric that tracks load per instance, set a target with headroom, and let the
provider do the arithmetic. Min, max and fast boot times matter as much as the target.
