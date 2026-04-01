# ALB Setup — Expose Your App Publicly

Create an Application Load Balancer for a stable, public DNS endpoint.

All AWS operations use `call_aws` from the `aws-api` MCP server.

## Why ALB?

- EC2 public IPs change on restart — ALB DNS is stable
- Health checks route traffic only to healthy instances
- Easy HTTPS termination later (ACM certificate)
- Path to scaling: add more instances to the target group

## Prerequisites

- A running EC2 instance with your app deployed (complete deploy-workflow first)
- The instance ID and the port your app listens on
- The security group ID used for the instance

## Step 1 — Get VPC and Subnets

```
call_aws: aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text
```

```
call_aws: aws ec2 describe-subnets --filters Name=vpc-id,Values=<vpc-id> --query 'Subnets[*].[SubnetId,AvailabilityZone]' --output table
```

Need at least 2 subnets in different AZs.

## Step 2 — Create Target Group

```
call_aws: aws elbv2 create-target-group --name <app>-tg --protocol HTTP --port <port> --vpc-id <vpc-id> --target-type instance --health-check-protocol HTTP --health-check-path / --health-check-interval-seconds 30 --healthy-threshold-count 2 --unhealthy-threshold-count 3
```

Save the `TargetGroupArn`.

## Step 3 — Register Instance

```
call_aws: aws elbv2 register-targets --target-group-arn <tg-arn> --targets Id=<instance-id>,Port=<port>
```

## Step 4 — Create ALB

```
call_aws: aws elbv2 create-load-balancer --name <app>-alb --subnets <subnet-1> <subnet-2> --security-groups <sg-id> --scheme internet-facing --type application --ip-address-type ipv4
```

Save `LoadBalancerArn` and `DNSName`.

## Step 5 — Create Listener

```
call_aws: aws elbv2 create-listener --load-balancer-arn <alb-arn> --protocol HTTP --port 80 --default-actions Type=forward,TargetGroupArn=<tg-arn>
```

## Step 6 — Wait and Verify

ALB takes 2-3 minutes to become active.

```
call_aws: aws elbv2 describe-load-balancers --load-balancer-arns <alb-arn> --query 'LoadBalancers[0].State.Code' --output text
```

- `provisioning` → wait and check again
- `active` → ready

Tell user: "Your app is at http://<dns_name> — this URL is stable."

## HTTPS (Optional)

```
call_aws: aws elbv2 create-listener --load-balancer-arn <alb-arn> --protocol HTTPS --port 443 --certificates CertificateArn=<cert-arn> --default-actions Type=forward,TargetGroupArn=<tg-arn>
```

## Teardown

Delete in order (dependencies matter):

```
call_aws: aws elbv2 delete-load-balancer --load-balancer-arn <alb-arn>
```

Wait a few seconds, then:

```
call_aws: aws elbv2 delete-target-group --target-group-arn <tg-arn>
```

Only then terminate the EC2 instance.

## Troubleshooting

| Problem | Fix |
|---|---|
| ALB stuck in "provisioning" | Normal, takes 2-3 min. Keep polling. |
| Target "unhealthy" | Check app is running: `ssh -i <key> ec2-user@<ip> "curl localhost:<port>/"` |
| Subnet AZ error | ALB needs 2+ subnets in different AZs |
| DNS not resolving | Wait for ALB to be "active", try `nslookup <dns>` |
