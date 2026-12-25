# Submission

Fork URL: https://github.com/ax-va/ironhack-devops-lab-aws-rds-multi-az

## Files to commit

- [x] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Force a failover and paste the zone before and after, and the event messages. What stayed the same for the application and why does that matter?

**Your answer:**

Before failover:

- Primary AZ: us-east-1d
- Standby AZ: us-east-1b
- Private IP: 172.31.63.12

After failover:

- Primary AZ: us-east-1b
- Private IP: 172.31.19.209
- Status: available

Observed RDS API output:

23:56:32
available       us-east-1d
23:56:43
available       us-east-1d
23:56:55
available       us-east-1d
23:57:07
available       us-east-1b
23:57:18
available       us-east-1b
23:57:30
available       us-east-1b
23:57:41
available       us-east-1b

RDS event messages (UTC):

2026-12-25T22:51:48.232000+00:00
Multi-AZ instance failover started.

2026-12-25T22:52:05.388000+00:00
DB instance restarted

2026-12-25T22:52:33.130000+00:00
Multi-AZ instance failover completed

2026-12-25T22:52:33.131000+00:00
The user requested a failover of the DB instance.

The DNS endpoint remained unchanged despite the IP address changing. This allows the application to reconnect to the new primary without changing its configuration.

### Q2. Multi-AZ and a read replica both create a copy. Which one is for availability and which one is for scaling reads, and can a Multi-AZ standby serve queries?

**Your answer:**

Multi-AZ provides high availability and automatic failover, while read replicas scale read workloads. 
A Multi-AZ DB instance standby cannot serve queries; a read replica can:

| SQL Command | Primary | Read Replica |
|-------------|---------|--------------|
| SELECT      | Yes     | Yes          |
| INSERT      | Yes     | No           |
| UPDATE      | Yes     | No           |
| DELETE      | Yes     | No           |
| CREATE      | Yes     | No           |

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```console
$ ./verify.sh
== Your repository ==
PASS  no AWS key or database password in the repository
== The database ==
PASS  a database named clippy-db-dev-delorian exists and is available
PASS  engine PostgreSQL, a small class (db.t3 or db.t4g) and gp3 or gp2 storage
PASS  Multi-AZ is on (a standby in a second zone)
PASS  storage is encrypted
PASS  the database is NOT publicly accessible
PASS  automated backups are kept at least 7 days
PASS  the master password is managed by AWS (Secrets Manager), not typed by you
PASS  tagged lab=aws-rds-multi-az and student=dev-delorian
PASS  the subnet group covers at least 2 availability zones
== The network around it ==
PASS  the database accepts exactly one thing: port 5432 from the clippy-app-dev-delorian security group
PASS  nothing is open to a CIDR range (no 0.0.0.0/0, no /16)
== The failover you forced ==
PASS  RDS recorded a completed Multi-AZ failover for clippy-db-dev-delorian in the last 24 hours

ALL CHECKS PASSED (13/13)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```console
$ ./verify-teardown.sh
Checking account 686699774218 (handle dev-delorian), region us-east-1
PASS  no database clippy-db-dev-delorian (a running database bills every hour)
PASS  no database snapshot or automated backup of clippy-db-dev-delorian
PASS  no DB subnet group clippy-db-dev-delorian
PASS  no security groups named clippy-db-dev-delorian or clippy-app-dev-delorian
PASS  no secret left from the database (RDS-managed master password)

TEARDOWN VERIFIED (5/5) in account 686699774218
```