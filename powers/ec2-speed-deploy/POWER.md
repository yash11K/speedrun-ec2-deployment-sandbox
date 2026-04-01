---
name: "ec2-speed-deploy"
displayName: "EC2 Speed Deploy"
description: "Fast-track app deployment to AWS EC2 with automated pre-flight checks, SSH-based deploy, and optional ALB exposure. Runtime and framework agnostic — picks up context from the workspace."
keywords: ["ec2", "aws", "deploy", "alb", "ssh"]
author: "Kiro Power Builder"
---

# EC2 Speed Deploy

## Overview

EC2 Speed Deploy is a Kiro Power that gives the agent everything it needs to deploy any application to AWS EC2 — fast. It handles the full lifecycle: pre-flight validation, instance launch, SSH-based deployment, and optional ALB exposure for a stable public URL.

The power is runtime and framework agnostic. It discovers the app details (language, dependencies, start command) from whatever workspace it's installed in.

## Architecture

- **aws-api** — The official AWS API MCP Server. Handles all AWS operations (EC2, ELBv2, STS) via the `call_aws` tool.
- **Shell commands** — SSH connections and remote commands are executed via the agent's shell tool. No custom MCP server needed.
- **Steering files** — Guide the agent through the deploy workflow, DNS troubleshooting, and ALB setup.

## Available Steering Files

- **deploy-workflow** — Complete step-by-step deploy flow from pre-flight to live app, including SSH setup, DNS resolution fixes, and app deployment
- **alb-setup** — ALB creation, target group registration, and exposing the app publicly

## Onboarding

### Prerequisites

- AWS account with programmatic access
- AWS CLI installed and configured (`aws configure`)
- `uv` installed (for the AWS API MCP Server via `uvx`)
- SSH client available on PATH
- A git remote configured on the project you want to deploy

### Credential Setup

Ensure one of these is in place:

1. AWS CLI profile: `aws configure` (sets up `~/.aws/credentials`)
2. Environment variables: `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`
3. IAM role (if running on an EC2 instance or ECS task)

### Required IAM Permissions

The AWS user/role needs these permissions at minimum:

- `ec2:RunInstances`, `ec2:DescribeInstances`, `ec2:StartInstances`, `ec2:StopInstances`, `ec2:TerminateInstances`
- `ec2:CreateKeyPair`, `ec2:DescribeKeyPairs`
- `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:DescribeSecurityGroups`
- `ec2:DescribeVpcs`, `ec2:DescribeSubnets`, `ec2:DescribeImages`
- `elasticloadbalancingv2:*` (for ALB features)
- `sts:GetCallerIdentity`

## Runtime Detection Guide

Inspect the workspace to determine the runtime:

| File Found | Runtime | Setup Commands | Start Command |
|---|---|---|---|
| `package.json` | Node.js | `curl -fsSL https://rpm.nodesource.com/setup_lts.x \| sudo bash - && sudo yum install -y nodejs && npm install` | `npm start` or `node <main>` |
| `requirements.txt` | Python | `sudo yum install -y python3-pip && pip3 install -r requirements.txt` | `python3 <main>` |
| `Gemfile` | Ruby | `sudo yum install -y ruby ruby-devel && bundle install` | `bundle exec <start>` |
| `go.mod` | Go | `sudo yum install -y golang && go build` | `./<binary>` |
| `Dockerfile` | Docker | `sudo yum install -y docker && sudo systemctl start docker && sudo docker build -t app .` | `sudo docker run -d -p 80:<port> app` |
| `pom.xml` | Java/Maven | `sudo yum install -y java-17-amazon-corretto maven && mvn package` | `java -jar target/*.jar` |

If none match, ask the user for setup and start commands.

## Best Practices

- Always run pre-flight checks before deploying
- Use `t3.micro` or `t3.small` for quick deploys and testing
- Tag instances with meaningful names
- Use the ALB for anything beyond quick testing — raw EC2 IPs change on restart
- Clean up resources after testing to avoid unexpected charges
- Use a dedicated security group per deployment
- Keep SSH key files with 400 permissions and never commit them to git

## MCP Config

Only the `aws-api` server is needed. Override region or profile in `mcp.json`:

```json
{
  "env": {
    "AWS_REGION": "us-west-2",
    "AWS_PROFILE": "my-deploy-profile"
  }
}
```
