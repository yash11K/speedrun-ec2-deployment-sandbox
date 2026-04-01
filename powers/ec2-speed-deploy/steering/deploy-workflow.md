# Deploy Workflow — Step by Step

Complete deploy flow from pre-flight to a live app on EC2.

- AWS operations: use `call_aws` from the `aws-api` MCP server
- SSH and remote commands: use the agent's shell tool to run `ssh` commands directly

---

## Phase 1: Pre-flight

### Step 1 — Check Git Remote

```bash
git remote -v
```

- If a remote exists, capture the clone URL (prefer HTTPS for EC2 simplicity)
- If no remote, ask the user to add one: `git remote add origin https://github.com/user/repo.git`

### Step 2 — Validate AWS Credentials

```
call_aws: aws sts get-caller-identity
```

- On success: note account ID and ARN, continue
- On failure: guide user through `aws configure`

### Step 3 — Check Permissions

```
call_aws: aws ec2 describe-instances --max-results 5
call_aws: aws elbv2 describe-load-balancers --page-size 1
```

- If both succeed: continue
- If AccessDenied: tell user which permissions are missing (see POWER.md)

### Step 4 — SSH Key Pair

```
call_aws: aws ec2 describe-key-pairs --key-names speed-deploy-key
```

- If found: ask user to confirm which local `.pem` file matches
- If not found, create one:

```
call_aws: aws ec2 create-key-pair --key-name speed-deploy-key --query KeyMaterial --output text
```

Save the output to a `.pem` file and set permissions:

```bash
chmod 400 ~/.ssh/speed-deploy-key.pem
```

---

## Phase 2: Infrastructure

### Step 5 — Security Group

```
call_aws: aws ec2 describe-security-groups --filters Name=group-name,Values=speed-deploy-sg
```

If not found, create:

```
call_aws: aws ec2 create-security-group --group-name speed-deploy-sg --description "EC2 Speed Deploy" --vpc-id <vpc-id>
```

Then add ingress rules:

```
call_aws: aws ec2 authorize-security-group-ingress --group-id <sg-id> --ip-permissions '[{"IpProtocol":"tcp","FromPort":22,"ToPort":22,"IpRanges":[{"CidrIp":"0.0.0.0/0"}]},{"IpProtocol":"tcp","FromPort":80,"ToPort":80,"IpRanges":[{"CidrIp":"0.0.0.0/0"}]},{"IpProtocol":"tcp","FromPort":443,"ToPort":443,"IpRanges":[{"CidrIp":"0.0.0.0/0"}]}]'
```

### Step 6 — Launch Instance

Find latest Amazon Linux 2023 AMI:

```
call_aws: aws ec2 describe-images --owners amazon --filters Name=name,Values=al2023-ami-*-x86_64 Name=state,Values=available --query 'sort_by(Images,&CreationDate)[-1].ImageId' --output text
```

Launch:

```
call_aws: aws ec2 run-instances --image-id <ami-id> --instance-type t3.micro --key-name speed-deploy-key --security-group-ids <sg-id> --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=speed-deploy}]' --count 1
```

### Step 7 — Wait for Running

```
call_aws: aws ec2 wait instance-running --instance-ids <instance-id>
```

Get the public IP:

```
call_aws: aws ec2 describe-instances --instance-ids <instance-id> --query 'Reservations[0].Instances[0].[PublicIpAddress,PublicDnsName]' --output text
```

Tell the user: "Instance is running at `<public_ip>`"

---

## Phase 3: SSH Connection & Environment Setup

### Step 8 — Connect via SSH

**IMPORTANT — SSH Retry Policy:**
1. Build the SSH command from the key path and public IP gathered in previous steps.
2. Attempt the SSH command ONCE via the shell tool.
3. If it fails (connection refused, timeout, permission denied, or any error):
   - Do NOT retry automatically. Do NOT loop.
   - Show the user the instance ID, public IP, and the exact SSH command you tried.
   - Ask: "SSH failed with: `<error>`. Here's the instance ID: `<instance-id>`. Can you verify the correct SSH command and key path? Paste the working command and I'll continue from there."
4. Only proceed once the user confirms a working SSH command or provides a corrected one.

First attempt:

```bash
ssh -o StrictHostKeyChecking=no -o ConnectTimeout=10 -i ~/.ssh/speed-deploy-key.pem ec2-user@<public_ip> "echo 'SSH OK'"
```

- For Amazon Linux AMIs: user is `ec2-user`
- For Ubuntu AMIs: user is `ubuntu`
- For other AMIs: ask the user

Once SSH is confirmed working, store the full SSH prefix for reuse in all subsequent steps:

```
SSH_CMD="ssh -o StrictHostKeyChecking=no -o ConnectTimeout=10 -i <key_path> <user>@<public_ip>"
```

### Step 9 — Verify Internet Connectivity

```bash
$SSH_CMD "ping -c 2 -W 3 google.com"
```

If ping succeeds → skip to Phase 4.

If ping fails → proceed to Step 10 (DNS troubleshooting).

### Step 10 — DNS Troubleshooting (if needed)

Common issue on EC2, especially with systemd-resolved. Run commands via SSH one at a time.

**Step 10a — Check current DNS state:**

```bash
$SSH_CMD "resolvectl status 2>/dev/null || cat /etc/resolv.conf"
```

**Step 10b — Simple fix (write resolv.conf directly):**

```bash
$SSH_CMD "sudo bash -c 'cat > /etc/resolv.conf << EOF
nameserver 169.254.169.253
nameserver 8.8.8.8
nameserver 1.1.1.1
options timeout:2 attempts:3 rotate
EOF'"
```

- `169.254.169.253` = AWS VPC DNS resolver (always first)
- `8.8.8.8` / `1.1.1.1` = public fallbacks

**Step 10c — Test again:**

```bash
$SSH_CMD "ping -c 2 -W 3 google.com"
```

If works → continue to Phase 4.

**Step 10d — If still failing, disable systemd-resolved:**

```bash
$SSH_CMD "sudo systemctl disable systemd-resolved --now"
$SSH_CMD "sudo rm -f /etc/resolv.conf && sudo bash -c 'cat > /etc/resolv.conf << EOF
nameserver 169.254.169.253
nameserver 8.8.8.8
nameserver 1.1.1.1
options timeout:2 attempts:3 rotate
EOF'"
```

**Step 10e — Alternative: configure systemd-resolved properly (if it must stay):**

```bash
$SSH_CMD "sudo bash -c 'cat > /etc/systemd/resolved.conf << EOF
[Resolve]
DNS=169.254.169.253 8.8.8.8 1.1.1.1
FallbackDNS=8.8.4.4
EOF' && sudo systemctl restart systemd-resolved"
```

**Step 10f — Final verification:**

```bash
$SSH_CMD "ping -c 2 -W 3 google.com && echo 'DNS OK'"
```

If still failing: check security group allows outbound traffic (default yes) and subnet has an internet gateway.

---

## Phase 4: Deploy the App

### Step 11 — Install Git

```bash
$SSH_CMD "which git || sudo yum install -y git 2>/dev/null || sudo apt-get install -y git 2>/dev/null"
```

### Step 12 — Detect Runtime

Inspect the workspace locally for runtime indicators:

1. `package.json` → Node.js
2. `requirements.txt` or `pyproject.toml` → Python
3. `Gemfile` → Ruby
4. `go.mod` → Go
5. `Dockerfile` → Docker
6. `pom.xml` or `build.gradle` → Java

Use the Runtime Detection Guide in POWER.md for setup and start commands. If nothing matches, ask the user.

### Step 13 — Install Runtime on Instance

Run the appropriate setup commands via SSH. Example for Node.js:

```bash
$SSH_CMD "curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo bash - && sudo yum install -y nodejs"
```

### Step 14 — Clone and Install

```bash
$SSH_CMD "git clone <repo-url> /opt/app && cd /opt/app && npm install"
```

Use `/opt/app` as the deploy directory — clean, standard location.

### Step 15 — Create a systemd Service

Generate a service unit file and write it to the instance. Adapt `ExecStart` based on the detected runtime from Step 12.

```bash
$SSH_CMD "sudo bash -c 'cat > /etc/systemd/system/app.service << EOF
[Unit]
Description=Speed Deploy App
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/app
ExecStart=/usr/bin/node /opt/app/index.js
Restart=on-failure
RestartSec=5
Environment=NODE_ENV=production PORT=<port>
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF'"
```

Adapt `ExecStart` per runtime:

| Runtime | ExecStart example |
|---|---|
| Node.js | `/usr/bin/node /opt/app/index.js` or `/usr/bin/npm start` (use full path) |
| Python | `/usr/bin/python3 /opt/app/main.py` |
| Go | `/opt/app/<binary>` |
| Java | `/usr/bin/java -jar /opt/app/target/app.jar` |
| Docker | `/usr/bin/docker run --rm -p <port>:<port> app` |

Also adapt `Environment=` to set the right env vars for the runtime (e.g., `FLASK_APP`, `PYTHONUNBUFFERED=1`, etc.).

### Step 16 — Start the Service

```bash
$SSH_CMD "sudo systemctl daemon-reload && sudo systemctl enable app.service && sudo systemctl start app.service"
```

Check it's running:

```bash
$SSH_CMD "sudo systemctl status app.service --no-pager"
```

If it failed, check logs:

```bash
$SSH_CMD "sudo journalctl -u app.service --no-pager -n 30"
```

Common fixes:
- Wrong `ExecStart` path → find the binary with `which node`, `which python3`, etc.
- Missing env vars → add them to the `Environment=` line
- Permission issues → ensure the app directory is readable

### Step 17 — Verify

```bash
$SSH_CMD "curl -s http://localhost:<port>/ | head -20"
```

Tell the user: "Your app is live at `http://<public_ip>:<port>`"

Useful commands for the user:
- `sudo systemctl restart app.service` — restart the app
- `sudo systemctl stop app.service` — stop the app
- `sudo journalctl -u app.service -f` — tail logs live

---

## Phase 5: Update Script

After a successful deploy, generate an `update.sh` script in the workspace root so the user can push updates without re-running the full flow.

Write this file using `fsWrite` to the workspace:

```bash
#!/bin/bash
set -euo pipefail

# --- EC2 Speed Deploy — Update Script ---
# Generated by the deploy workflow. Run this to pull latest code and restart.

KEY="<key_path>"
USER="<user>"
HOST="<public_ip>"
APP_DIR="/opt/app"
SERVICE="app.service"

echo ">>> Connecting to $HOST..."
ssh -o StrictHostKeyChecking=no -o ConnectTimeout=10 -i "$KEY" "$USER@$HOST" << 'EOF'
set -euo pipefail

echo ">>> Pulling latest code..."
cd /opt/app
git pull

echo ">>> Installing dependencies..."
# Adapt this line to the runtime:
# Node.js:
npm install --production
# Python:
# pip3 install -r requirements.txt
# Go:
# go build -o app
# Java:
# mvn package -DskipTests

echo ">>> Restarting service..."
sudo systemctl restart app.service

echo ">>> Checking status..."
sleep 2
sudo systemctl status app.service --no-pager

echo ">>> Update complete!"
EOF
```

**Important:** Before writing the script, fill in the actual values for `KEY`, `USER`, `HOST`, and uncomment/adapt the correct dependency install line for the detected runtime. Remove the commented alternatives.

Tell the user:
- "I've created `update.sh` in your project root. After pushing changes to git, run `bash update.sh` to deploy the update."
- Make it executable: `chmod +x update.sh`
- Remind them to add `update.sh` to `.gitignore` since it contains the key path and host IP.

---

## Phase 6: Expose via ALB (Optional)

If the user wants a stable URL, proceed to the **alb-setup** steering file.

---

## Phase 7: Revert / Teardown

If the user asks to revert or tear down the deployment, clean up ALL created resources in reverse order. Track what was created during the deploy and only delete those.

### Step A — Stop and Remove the App

```bash
$SSH_CMD "sudo systemctl stop app.service && sudo systemctl disable app.service"
$SSH_CMD "sudo rm -f /etc/systemd/system/app.service && sudo systemctl daemon-reload"
$SSH_CMD "sudo rm -rf /opt/app"
```

### Step B — Delete ALB Resources (if created)

Delete in this order — dependencies matter:

```
call_aws: aws elbv2 delete-load-balancer --load-balancer-arn <alb-arn>
```

Wait ~10 seconds for ALB to fully delete, then:

```
call_aws: aws elbv2 delete-target-group --target-group-arn <tg-arn>
```

### Step C — Terminate the EC2 Instance

```
call_aws: aws ec2 terminate-instances --instance-ids <instance-id>
```

### Step D — Delete Security Group (optional, ask user)

Security groups can be reused. Ask the user before deleting:

```
call_aws: aws ec2 delete-security-group --group-id <sg-id>
```

Note: This will fail if the instance hasn't fully terminated yet. Wait for termination or retry after a minute.

### Step E — Delete Key Pair (optional, ask user)

```
call_aws: aws ec2 delete-key-pair --key-name speed-deploy-key
```

Also remind the user to delete the local `.pem` file:

```bash
rm -f ~/.ssh/speed-deploy-key.pem
```

### Step F — Clean Up Local Files

- Delete `update.sh` from the workspace if it was created
- Remove any other generated files

Tell the user: "All AWS resources from this deployment have been cleaned up. No further charges will accrue."

**Revert checklist** (only delete what was actually created):

| Resource | Created in Step | Delete command |
|---|---|---|
| systemd service | Step 15 | `systemctl stop/disable` + `rm` unit file |
| App directory | Step 14 | `rm -rf /opt/app` |
| ALB listener | ALB Step 5 | Deleted with ALB |
| ALB | ALB Step 4 | `delete-load-balancer` |
| Target group | ALB Step 2 | `delete-target-group` |
| EC2 instance | Step 6 | `terminate-instances` |
| Security group | Step 5 | `delete-security-group` |
| Key pair | Step 4 | `delete-key-pair` + delete local `.pem` |
| `update.sh` | Phase 5 | Delete from workspace |

---

## Troubleshooting Quick Reference

| Problem | Fix |
|---|---|
| SSH connection refused | Do NOT retry in a loop. Show instance ID + command to user, ask for verification. |
| DNS not resolving on instance | Follow Step 10 DNS troubleshooting |
| `sudo yum` not found | Instance is Ubuntu-based, use `sudo apt-get` instead |
| App starts but not reachable externally | Check SG allows inbound on the app port |
| Instance won't launch | Check vCPU quota, try different instance type |
| Key pair permission denied | `chmod 400 <key>.pem` |
| `update.sh` fails | Check instance is still running, IP hasn't changed (use ALB for stability) |
| Security group won't delete | Instance still terminating — wait and retry |
