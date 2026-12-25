# CloudRescue: Multi-Region Disaster Recovery on AWS

A multi-region disaster recovery (DR) solution for a simulated e-commerce application.

- **Primary region:** Mumbai (`ap-south-1`)
- **Recovery region:** Hyderabad (`ap-south-2`)

## 1. Problem

An e-commerce business that runs its application, database and files in a single AWS region has a single point of failure. If an application server crashes, the database becomes unavailable or the whole region is disrupted, the business faces downtime, lost orders and lost data.

Goals for this project:
- Keep a recoverable copy of application servers, database and files in a second region.
- Limit data loss (RPO) and recovery time (RTO).
- Keep the production network private and least-privilege.

## 2. Solution

| Layer | Approach |
|---|---|
| Network | Custom VPC `10.10.0.0/16`, six subnets across two Availability Zones, Internet Gateway, Regional NAT Gateway, separate route tables |
| Access control | Security Groups chained ALB, app, DB (MySQL 3306 only from the app tier) |
| Compute | EC2 application servers with EBS storage in private subnets |
| Database | Amazon RDS MySQL 8.4 in private DB subnets, encrypted, 7-day automated backups, cross-region backup replication |
| Files | S3 bucket with Cross-Region Replication to Hyderabad |
| Server recovery | AWS Elastic Disaster Recovery replicates servers to Hyderabad |
| Backup | AWS Backup plans with cross-region copy |
| Monitoring | CloudWatch alarms with SNS notifications |
| Failover | Route 53 redirects traffic to the recovered environment |

## 3. Architecture

CloudRescue architecture: [Click Here](./Untitled%20Diagram.gif)

## 4. Network and security details

| Subnet | CIDR | Purpose |
|---|---|---|
| Public 1 / 2 | 10.10.1.0/24, 10.10.2.0/24 | Load balancer |
| App private 1 / 2 | 10.10.11.0/24, 10.10.12.0/24 | EC2 application servers |
| DB private 1 / 2 | 10.10.21.0/24, 10.10.22.0/24 | RDS |

| Route table | Routes |
|---|---|
| Public | `0.0.0.0/0` to Internet Gateway |
| App private | `0.0.0.0/0` to NAT Gateway |
| DB private | Local VPC route only |

| Security Group | Port | Source |
|---|---|---|
| `cloudrescue-alb-sg` | 443 | `0.0.0.0/0` |
| `cloudrescue-app-sg` | 80 | ALB Security Group |
| `cloudrescue-db-sg` | 3306 | App Security Group |

## 5. Design decisions and trade-offs

- **S3 Cross-Region Replication needs versioning** on both buckets, replicates new objects only, and is asynchronous. Existing objects need a separate copy.
- **Backup is not disaster recovery.** AWS Backup gives restorable recovery points. Elastic Disaster Recovery gives a faster way to launch servers in the recovery region. CloudRescue uses both.
- **Cross-region RDS backup replication means restore, not failover.** The database is rebuilt from a replicated backup, so RTO includes restore time.
- **Database subnets have no internet route**, and the DB Security Group accepts only the app tier.
- **Single-AZ RDS** keeps cost down for a simulated workload. A production setup would use Multi-AZ.
- **Cost:** NAT Gateway and cross-region data transfer are the main running costs to watch.

## 6. Challenges and fixes

| # | Challenge | Cause | Fix |
|---|---|---|---|
| 1 | Private EC2 instances could not reach the internet, so updates and package installs failed | The app private route table had no `0.0.0.0/0` route to the NAT Gateway | Added the NAT Gateway route to the app private route table and confirmed the NAT sits in a public subnet routed to the Internet Gateway |
| 2 | Existing files did not appear in the destination S3 bucket | S3 Cross-Region Replication copies only objects uploaded after the rule is created | Uploaded new test objects after enabling the rule to verify replication |
| 3 | S3 replication failed or stayed in pending status | Replication prerequisites were not fully in place (versioning, IAM role permissions or KMS access) | Enabled versioning on both buckets and corrected the replication role permissions |
| 4 | The Elastic Disaster Recovery agent would not install or could not replicate | Missing IAM permissions or blocked outbound connectivity from the source server | Applied the required IAM permissions and allowed outbound access so the agent could reach the service |
| 5 | The cross-region AWS Backup copy failed | The destination vault or encryption key setup in the recovery region was incomplete | Created the destination backup vault in Hyderabad and used a key valid in that region |
| 6 | Recovery took longer than expected | Restoring the database from a replicated backup adds restore time to the overall recovery | Accounted for restore time in the recovery plan and documented it as a trade-off |

## 7. Recovery objectives

| Metric | Design target |
|---|---|
| RPO | Minutes: continuous server replication, asynchronous S3 replication and cross-region database backups |
| RTO | Tens of minutes: mainly the database restore time in the recovery region |

These are design targets based on how the AWS services behave, not measured production figures. The slowest component sets the overall target: the database restore for RTO, and the backup and log-shipping interval for RPO.

## 8. Screenshots

### 1. VPC and Networking

![VPC](Screenshots/01-vpc.png)

### 2. Subnets

![Subnets](Screenshots/02-subnets.png)

### 3. Route Tables

**Public Route Table**

![Public Route Table](Screenshots/03-route-table-public.png)

**Private App Route Table**

![Private App Route Table](Screenshots/03-route-table-private-app.png)

**Private DB Route Table**

![Private DB Route Table](Screenshots/03-route-table-private-db.png)

### 4. NAT Gateway

![NAT Gateway](Screenshots/04-nat-gateway.png)

### 5. Security Groups

**ALB Security Group**

![ALB Security Group](Screenshots/05-security-group-alb.png)

**Application Security Group**

![Application Security Group](Screenshots/05-security-group-app.png)

**Database Security Group**

![Database Security Group](Screenshots/05-security-group-db.png)

### 6. RDS Database

![RDS](Screenshots/06-rds.png)

### 7. S3 Cross-Region Replication

![S3 Replication](Screenshots/07-s3-replication.png)

### 8. AWS Backup

![AWS Backup](Screenshots/08-aws-backup.png)

### 9. Elastic Disaster Recovery

![DRS](Screenshots/09-drs.png)

### 10. CloudWatch and SNS

![CloudWatch SNS](Screenshots/10-cloudwatch-sns.png)

### 11. Disaster Recovery Drill

![DR Drill](Screenshots/11-dr-drill.png) plan, DRS source servers, CloudWatch alarm.

## 9. Disaster recovery runbook

See the [disaster recovery runbook](./disaster-recovery-runbook.md).

## Tech stack

AWS (EC2, VPC, EBS, RDS, S3, AWS Backup, Elastic Disaster Recovery, IAM, CloudWatch, SNS, Route 53), NAT Gateway, Route Tables

## Author

Harshad Kamble
