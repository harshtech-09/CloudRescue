# How to take your own CloudRescue screenshots (about 20 minutes)

Do not upload this file to GitHub. It is for you.

## Before you start
1. Use the AWS Console in a browser window of normal size (not zoomed out).
2. Check the region selector in the top right: **Asia Pacific (Mumbai)** for items 01 to 06, 08, 10 and **Hyderabad** where noted.
3. Take screenshots with **Win + Shift + S** (Windows) or **Cmd + Shift + 4** (Mac).
4. Save as PNG with the exact file names below.

## Hide before you save
- AWS account ID (top right menu, and inside ARNs)
- Email addresses shown in SNS subscriptions
- Any access keys or passwords (there should be none on these pages)

Blur or crop these out. Do not edit anything else in the image.

## What to capture

| File | Console path | Make sure the image shows |
|---|---|---|
| 01-vpc.png | VPC > Your VPCs | name `cloudrescue-primary-vpc` and CIDR `10.10.0.0/16` |
| 02-subnets.png | VPC > Subnets | all six subnets, their CIDRs and AZ column |
| 03-route-tables.png | VPC > Route tables > open each, Routes tab | one image per table or a combined crop; the `0.0.0.0/0` targets |
| 04-nat-gateway.png | VPC > NAT gateways | the `cloudrescue-nat-primary` row and its state |
| 05-security-groups.png | VPC > Security groups > Inbound rules | ports 443, 80, 3306 and their sources |
| 06-rds.png | RDS > Databases > your instance | Public access: No, Encryption: Enabled, Backup retention: 7 days |
| 07-s3-replication.png | S3 > bucket > Management > Replication rules | rule enabled, destination bucket in Hyderabad |
| 08-aws-backup.png | AWS Backup > Backup plans | the plan and its copy-to-region rule |
| 09-drs.png | Elastic Disaster Recovery > Source servers (Hyderabad region) | source server and replication status |
| 10-cloudwatch-sns.png | CloudWatch > Alarms, and SNS > Topics | the alarm and the topic |
| 11-dr-drill.png | EC2 in Hyderabad during the drill | the recovery instance running |

## Rules
- Only take a screenshot of something that exists in your account. If an item is not built yet, delete its row from the README Evidence table rather than leaving a gap.
- Keep the file names exactly as listed, so the README links work.
