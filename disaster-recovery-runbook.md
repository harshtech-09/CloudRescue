# Disaster Recovery Runbook

Scenario: the primary Mumbai region (`ap-south-1`) is completely unavailable. The application is recovered in Hyderabad (`ap-south-2`).

## Steps

1. **Identify and confirm the regional failure.**
2. **Initiate the disaster recovery process.**
3. **Recover the application servers in Hyderabad** using AWS Elastic Disaster Recovery.
4. **Restore the database** using the cross-region automated backups.
5. **Recover business files** using S3 Cross-Region Replication.
6. **Configure networking and application connectivity** in the recovery region.
7. **Validate the application.**
8. **Redirect traffic** to the recovered environment (Route 53).

## What protects what

| Resource | Protection | Recovered from |
|---|---|---|
| Application servers (EC2, EBS) | AWS Elastic Disaster Recovery | Recovery instances in Hyderabad |
| Database (RDS MySQL) | Cross-region automated backups | Replicated backups in Hyderabad |
| Business files (S3) | S3 Cross-Region Replication | Replica bucket in Hyderabad |
| Backups of supported resources | AWS Backup cross-region copy | Recovery points in Hyderabad |

## Notes

- S3 replication needs versioning enabled on both the source and destination buckets, and it is asynchronous.
- Cross-region backup replication means recovery by restoring a backup. It is different from a continuously replicated read replica.
- Backup and disaster recovery are not the same thing: a backup is one component of a recovery strategy.
