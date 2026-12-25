## Part 0

```console
$ export AWS_DEFAULT_REGION=us-east-1
$ export AWS_PAGER=""
```

```console
$ H=$(bash "./.lab/handle.sh")
```

```console
$ ./setup.sh
Created security group clippy-app-dev-delorian (sg-0ceec078bbe4636fb) in the default VPC vpc-0c191489f702038c7.
Your database goes in the same VPC, in subnets of at least two availability zones.
```

AWS Console:

Aurora and RDS → Datenbanken → Datenbank erstellen

Think:
The template "Free tier" and the template "Production" change many defaults at once 
(Multi-AZ, public access, backup retention, deletion protection). 
Why is it dangerous to start from a template without reading what it changed?

- RDS templates are predefined configurations, 
not guarantees of security, availability, or cost efficiency.

- Selecting a template changes multiple settings at once. 
- Without reviewing these settings, you might:

  - Deploy a Single-AZ database instead of a Multi-AZ database,
    reducing availability and resilience to infrastructure failures.
  - Enable public access unintentionally, increasing the attack surface.
  - Configure insufficient backup retention, limiting recovery options.
  - Leave deletion protection disabled, increasing the risk of accidental database deletion.
  - Enable expensive instance classes, additional monitoring features,
    or other services, resulting in unexpected AWS costs.

- During the console walkthrough, the Production template had Enhanced Monitoring enabled 
and proposed creating an additional IAM role, neither of which was required for this lab.

- Templates should be treated as starting points. 
- Every setting should be reviewed against the workload's security, 
availability, recovery, and budget requirements before deployment.

- Using the AWS CLI makes the explicitly specified configuration choices 
visible, reproducible, and easier to review. 
- However, parameters that are omitted still rely on AWS defaults.

## Part 1: The network around the database

Get Default VPC ID:

```console
$ VPC=$(aws ec2 describe-vpcs \
  --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' \
  --output text)
$ echo $VPC
vpc-0c191489f702038c7
```

List Subnets:

```console
$ aws ec2 describe-subnets \
  --filters Name=vpc-id,Values="${VPC}" \
  --query 'Subnets[].[SubnetId,AvailabilityZone]' \
  --output text
subnet-02c64c878381ed53d        us-east-1a
subnet-0873b0d9b11896d17        us-east-1c
subnet-0b4d51e4d20ed7013        us-east-1b
subnet-05df739d2c4ca2cca        us-east-1a
subnet-07d42128a5a0a9f9d        us-east-1d
```

| Subnet ID                | Availability Zone |
|--------------------------|-------------------|
| subnet-02c64c878381ed53d | us-east-1a        |
| subnet-0873b0d9b11896d17 | us-east-1c        |
| subnet-0b4d51e4d20ed7013 | us-east-1b        |
| subnet-05df739d2c4ca2cca | us-east-1a        |
| subnet-07d42128a5a0a9f9d | us-east-1d        |

Create DB Subnet Group:

```console
$ aws rds create-db-subnet-group \
  --db-subnet-group-name "clippy-db-${H}" \
  --db-subnet-group-description "Clippy database" \
  --subnet-ids \
    subnet-02c64c878381ed53d \
    subnet-0873b0d9b11896d17 \
    subnet-0b4d51e4d20ed7013 \
    subnet-05df739d2c4ca2cca \
    subnet-07d42128a5a0a9f9d \
  --tags Key=lab,Value=aws-rds-multi-az Key=student,Value="${H}"
{
    "DBSubnetGroup": {
        "DBSubnetGroupName": "clippy-db-dev-delorian",
        "DBSubnetGroupDescription": "Clippy database",
        "VpcId": "vpc-0c191489f702038c7",
        "SubnetGroupStatus": "Complete",
        "Subnets": [
            {
                "SubnetIdentifier": "subnet-07d42128a5a0a9f9d",
                "SubnetAvailabilityZone": {
                    "Name": "us-east-1d"
                },
                "SubnetOutpost": {},
                "SubnetStatus": "Active"
            },
            {
                "SubnetIdentifier": "subnet-05df739d2c4ca2cca",
                "SubnetAvailabilityZone": {
                    "Name": "us-east-1a"
                },
                "SubnetOutpost": {},
                "SubnetStatus": "Active"
            },
            {
                "SubnetIdentifier": "subnet-0b4d51e4d20ed7013",
                "SubnetAvailabilityZone": {
                    "Name": "us-east-1b"
                },
                "SubnetOutpost": {},
                "SubnetStatus": "Active"
            },
            {
                "SubnetIdentifier": "subnet-0873b0d9b11896d17",
                "SubnetAvailabilityZone": {
                    "Name": "us-east-1c"
                },
                "SubnetOutpost": {},
                "SubnetStatus": "Active"
            },
            {
                "SubnetIdentifier": "subnet-02c64c878381ed53d",
                "SubnetAvailabilityZone": {
                    "Name": "us-east-1a"
                },
                "SubnetOutpost": {},
                "SubnetStatus": "Active"
            }
        ],
        "DBSubnetGroupArn": "arn:aws:rds:us-east-1:686699774218:subgrp:clippy-db-dev-delorian",
        "SupportedNetworkTypes": [
            "IPV4"
        ]
    }
}
```

Get Application Security Group ID:

```console
$ APP_SG_ID=$(aws ec2 describe-security-groups \
  --filters \
    Name=group-name,Values="clippy-app-${H}" \
    Name=vpc-id,Values="${VPC}" \
  --query 'SecurityGroups[0].GroupId' \
  --output text)
$ echo $APP_SG_ID
sg-0ceec078bbe4636fb
```

Create Database Security Group:

```console
$ DB_SG_ID=$(aws ec2 create-security-group \
  --group-name "clippy-db-${H}" \
  --description "Clippy database security group" \
  --vpc-id "${VPC}" \
  --tag-specifications \
    "ResourceType=security-group,Tags=[{Key=lab,Value=aws-rds-multi-az},{Key=student,Value=${H}}]" \
  --query 'GroupId' \
  --output text)
$ echo $DB_SG_ID
sg-037b39a4d6ee020a4
```

Configure Inbound Rule:

```console
$ aws ec2 authorize-security-group-ingress \
  --group-id "${DB_SG_ID}" \
  --protocol tcp \
  --port 5432 \
  --source-group "${APP_SG_ID}"
{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-02c4e294ce304f057",
            "GroupId": "sg-037b39a4d6ee020a4",
            "GroupOwnerId": "686699774218",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 5432,
            "ToPort": 5432,
            "ReferencedGroupInfo": {
                "GroupId": "sg-0ceec078bbe4636fb",
                "UserId": "686699774218"
            },
            "SecurityGroupRuleArn": "arn:aws:ec2:us-east-1:686699774218:security-group-rule/sgr-02c4e294ce304f057"
        }
    ]
}
```

Verify Inbound Rule:

```console
$ aws ec2 describe-security-groups \
  --group-ids "${DB_SG_ID}" \
  --query 'SecurityGroups[0].IpPermissions' \
  --output json
[
    {
        "IpProtocol": "tcp",
        "FromPort": 5432,
        "ToPort": 5432,
        "UserIdGroupPairs": [
            {
                "UserId": "686699774218",
                "GroupId": "sg-0ceec078bbe4636fb"
            }
        ],
        "IpRanges": [],
        "Ipv6Ranges": [],
        "PrefixListIds": []
    }
]
```

Think:
In production the app servers change all the time (new instances, new IPs). 
What does referencing a security group instead of an address buy you?

- Referencing a security group decouples network access control from individual IP addresses.

- Application servers can be replaced, scaled out, or assigned new private IP addresses 
without requiring changes to the database security group.

- New instances associated with the application security group
are automatically covered by the database's inbound rule.

- This provides several benefits:

  - Dynamic access control.
  - Support for Auto Scaling.
  - Reduced administrative overhead.
  - Fewer configuration errors.
  - Better enforcement of the principle of least privilege.

- Instead of maintaining a list of individual IP addresses, we define 
which application tier is allowed to communicate with the database on TCP port 5432.

- The security group reference permits network traffic 
but does not replace routing or database authentication.

## Part 2: The database

Explore AWS CLI Help:

```console
$ aws rds create-db-instance help
```

Create RDS Multi-AZ Instance:

```console
$ aws rds create-db-instance \
  --db-instance-identifier "clippy-db-${H}" \
  --engine postgres \
  --db-instance-class db.t3.micro \
  --allocated-storage 20 \
  --storage-type gp3 \
  --storage-encrypted \
  --multi-az \
  --no-publicly-accessible \
  --db-subnet-group-name "clippy-db-${H}" \
  --vpc-security-group-ids "${DB_SG_ID}" \
  --backup-retention-period 7 \
  --master-username clippy \
  --manage-master-user-password \
  --tags Key=lab,Value=aws-rds-multi-az Key=student,Value="${H}"
{
    "DBInstance": {
        "DBInstanceIdentifier": "clippy-db-dev-delorian",
        "DBInstanceClass": "db.t3.micro",
        "Engine": "postgres",
        "DBInstanceStatus": "creating",
        "MasterUsername": "clippy",
        "AllocatedStorage": 20,
        "PreferredBackupWindow": "05:29-05:59",
        "BackupRetentionPeriod": 7,
        "DBSecurityGroups": [],
        "VpcSecurityGroups": [
            {
                "VpcSecurityGroupId": "sg-037b39a4d6ee020a4",
                "Status": "active"
            }
        ],
        "DBParameterGroups": [
            {
                "DBParameterGroupName": "default.postgres18",
                "ParameterApplyStatus": "in-sync"
            }
        ],
        "DBSubnetGroup": {
            "DBSubnetGroupName": "clippy-db-dev-delorian",
            "DBSubnetGroupDescription": "Clippy database",
            "VpcId": "vpc-0c191489f702038c7",
            "SubnetGroupStatus": "Complete",
            "Subnets": [
                {
                    "SubnetIdentifier": "subnet-07d42128a5a0a9f9d",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1d"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                },
                {
                    "SubnetIdentifier": "subnet-05df739d2c4ca2cca",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1a"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                },
                {
                    "SubnetIdentifier": "subnet-0b4d51e4d20ed7013",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1b"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                },
                {
                    "SubnetIdentifier": "subnet-0873b0d9b11896d17",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1c"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                },
                {
                    "SubnetIdentifier": "subnet-02c64c878381ed53d",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1a"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                }
            ]
        },
        "PreferredMaintenanceWindow": "fri:09:24-fri:09:54",
        "UpgradeRolloutOrder": "second",
        "PendingModifiedValues": {},
        "MultiAZ": true,
        "EngineVersion": "18.3",
        "AutoMinorVersionUpgrade": true,
        "ReadReplicaDBInstanceIdentifiers": [],
        "LicenseModel": "postgresql-license",
        "Iops": 3000,
        "StorageThroughput": 125,
        "OptionGroupMemberships": [
            {
                "OptionGroupName": "default:postgres-18",
                "Status": "in-sync"
            }
        ],
        "PubliclyAccessible": false,
        "StorageType": "gp3",
        "DbInstancePort": 0,
        "StorageEncrypted": true,
        "KmsKeyId": "arn:aws:kms:us-east-1:686699774218:key/57c11335-654c-486b-8000-efe6f8122fa4",
        "DbiResourceId": "db-JM4JBPBZXNOANYA6RSLYPA7CK4",
        "CACertificateIdentifier": "rds-ca-rsa2048-g1",
        "DomainMemberships": [],
        "CopyTagsToSnapshot": false,
        "MonitoringInterval": 0,
        "DBInstanceArn": "arn:aws:rds:us-east-1:686699774218:db:clippy-db-dev-delorian",
        "IAMDatabaseAuthenticationEnabled": false,
        "DatabaseInsightsMode": "standard",
        "PerformanceInsightsEnabled": false,
        "DeletionProtection": false,
        "AssociatedRoles": [],
        "TagList": [
            {
                "Key": "lab",
                "Value": "aws-rds-multi-az"
            },
            {
                "Key": "student",
                "Value": "dev-delorian"
            }
        ],
        "CustomerOwnedIpEnabled": false,
        "NetworkType": "IPV4",
        "BackupTarget": "region",
        "CertificateDetails": {
            "CAIdentifier": "rds-ca-rsa2048-g1"
        },
        "MasterUserSecret": {
            "SecretArn": "arn:aws:secretsmanager:us-east-1:686699774218:secret:rds!db-75ab88e9-4576-40cb-bba9-e55d0e789492-Sf2oQR",
            "SecretStatus": "creating",
            "KmsKeyId": "arn:aws:kms:us-east-1:686699774218:key/64c19a75-7925-4fc0-9a7c-7a46c39fb8c2"
        },
        "DedicatedLogVolume": false,
        "EngineLifecycleSupport": "open-source-rds-extended-support",
        "VPCNetworkingEnabled": true
    }
}
```

Wait until the database is available:

```console
$ aws rds wait db-instance-available \
  --db-instance-identifier "clippy-db-${H}"
```

Think: 
`--manage-master-user-password` created a secret you did not name. 
Where is it (`aws secretsmanager list-secrets`), 
and what happens to it when you delete the database? 
What does it save you compared with a password you invented?

- When the `--manage-master-user-password` option is enabled,
Amazon RDS automatically generates a password and stores it in AWS Secrets Manager 
under an automatically generated secret name.

- The secret can be located using `aws secretsmanager list-secrets`.
Its ARN is also available in the RDS instance metadata under `MasterUserSecret.SecretArn`.

- When the DB instance is deleted, RDS also deletes the managed secret and its associated metadata.

- Compared with a manually created password, this approach provides several benefits:

  - Automatically generated strong passwords.
  - Encrypted credential storage.
  - Automatic password rotation.
  - Access control through IAM permissions.
  - Reduced risk of exposing credentials in shell history,
    configuration files, scripts, or Git repositories.
  - Automatic management of the secret lifecycle.

- This reduces administrative overhead and the risk of credential leakage or forgotten password rotation.

- AWS Secrets Manager incurs additional costs, but it removes the need to implement 
  password generation, secure storage, and rotation manually.

## Part 3: Look at what you built

Inspect RDS Instance:

```console
$ aws rds describe-db-instances \
  --db-instance-identifier "clippy-db-${H}" \
  --query 'DBInstances[0].[DBInstanceStatus,AvailabilityZone,SecondaryAvailabilityZone,MultiAZ,StorageEncrypted,PubliclyAccessible,BackupRetentionPeriod,Endpoint.Address]' \
  --output text
available       us-east-1d      us-east-1b      True    True    False   7       clippy-db-dev-delorian.c8dksii68r5i.us-east-1.rds.amazonaws.com
```

| Parameter                 | Expected value |
|---------------------------|----------------|
| DBInstanceStatus          | available      |
| AvailabilityZone          | Primary AZ     |
| SecondaryAvailabilityZone | Standby AZ     |
| MultiAZ                   | True           |
| StorageEncrypted          | True           |
| PubliclyAccessible        | False          |
| BackupRetentionPeriod     | 7              |
| Endpoint.Address          | RDS DNS name   |

Resolve RDS Endpoint:

```console
$ DB_ENDPOINT=$(aws rds describe-db-instances \
  --db-instance-identifier "clippy-db-${H}" \
  --query 'DBInstances[0].Endpoint.Address' \
  --output text)
$ echo $DB_ENDPOINT
clippy-db-dev-delorian.c8dksii68r5i.us-east-1.rds.amazonaws.com
```

```console
$ python3 -c "import socket,sys; print(socket.gethostbyname(sys.argv[1]))" "${DB_ENDPOINT}"
172.31.63.12
```

| Operation                | Possible from local VM |
|--------------------------|------------------------|
| Resolve RDS DNS name     | Yes                    |
| Discover Private IP      | Yes                    |
| Connect directly via Internet | No                |
| Execute SQL queries      | No                     |

## Part 4: Game day - cause the failure

Record the baseline:

```console
$ dig +trace "${DB_ENDPOINT}" A
...
;; Received 245 bytes from 205.251.195.34#53(ns-802.awsdns-36.net) in 50 ms
```

- Private IP: 172.31.63.12
- DNS TTL: 5 seconds

```console
$ aws rds describe-db-instances \
  --db-instance-identifier "clippy-db-${H}" \
  --query 'DBInstances[0].{Status:DBInstanceStatus,PrimaryAZ:AvailabilityZone,StandbyAZ:SecondaryAvailabilityZone}' \
  --output table
-------------------------------------------
|           DescribeDBInstances           |
+------------+--------------+-------------+
|  PrimaryAZ |  StandbyAZ   |   Status    |
+------------+--------------+-------------+
|  us-east-1d|  us-east-1b  |  available  |
```

Before Failover:

- Primary AZ: us-east-1d
- Standby AZ: us-east-1b
- Private IP: 172.31.63.12
- DNS TTL: 5 seconds
- Failover initiated: 2026-12-25 23:51:33 CET
- Status after reboot request: rebooting

Force a failover:

```console
$ date '+%Y-%m-%d %H:%M:%S %Z'

aws rds reboot-db-instance \
  --db-instance-identifier "clippy-db-${H}" \
  --force-failover
2026-12-25 23:51:33 CET
{
    "DBInstance": {
        "DBInstanceIdentifier": "clippy-db-dev-delorian",
        "DBInstanceClass": "db.t3.micro",
        "Engine": "postgres",
        "DBInstanceStatus": "rebooting",
        "MasterUsername": "clippy",
        "Endpoint": {
            "Address": "clippy-db-dev-delorian.c8dksii68r5i.us-east-1.rds.amazonaws.com",
            "Port": 5432,
            "HostedZoneId": "Z2R2ITUGPM61AM"
        },
        "AllocatedStorage": 20,
        "InstanceCreateTime": "2026-12-25T21:25:31.250000+00:00",
        "PreferredBackupWindow": "05:29-05:59",
        "BackupRetentionPeriod": 7,
        "DBSecurityGroups": [],
        "VpcSecurityGroups": [
            {
                "VpcSecurityGroupId": "sg-037b39a4d6ee020a4",
                "Status": "active"
            }
        ],
        "DBParameterGroups": [
            {
                "DBParameterGroupName": "default.postgres18",
                "ParameterApplyStatus": "in-sync"
            }
        ],
        "AvailabilityZone": "us-east-1d",
        "DBSubnetGroup": {
            "DBSubnetGroupName": "clippy-db-dev-delorian",
            "DBSubnetGroupDescription": "Clippy database",
            "VpcId": "vpc-0c191489f702038c7",
            "SubnetGroupStatus": "Complete",
            "Subnets": [
                {
                    "SubnetIdentifier": "subnet-07d42128a5a0a9f9d",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1d"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                },
                {
                    "SubnetIdentifier": "subnet-05df739d2c4ca2cca",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1a"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                },
                {
                    "SubnetIdentifier": "subnet-0b4d51e4d20ed7013",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1b"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                },
                {
                    "SubnetIdentifier": "subnet-0873b0d9b11896d17",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1c"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                },
                {
                    "SubnetIdentifier": "subnet-02c64c878381ed53d",
                    "SubnetAvailabilityZone": {
                        "Name": "us-east-1a"
                    },
                    "SubnetOutpost": {},
                    "SubnetStatus": "Active"
                }
            ]
        },
        "PreferredMaintenanceWindow": "fri:09:24-fri:09:54",
        "UpgradeRolloutOrder": "second",
        "PendingModifiedValues": {},
        "LatestRestorableTime": "2026-12-25T22:46:45+00:00",
        "MultiAZ": true,
        "EngineVersion": "18.3",
        "AutoMinorVersionUpgrade": true,
        "ReadReplicaDBInstanceIdentifiers": [],
        "LicenseModel": "postgresql-license",
        "Iops": 3000,
        "StorageThroughput": 125,
        "OptionGroupMemberships": [
            {
                "OptionGroupName": "default:postgres-18",
                "Status": "in-sync"
            }
        ],
        "SecondaryAvailabilityZone": "us-east-1b",
        "PubliclyAccessible": false,
        "StorageType": "gp3",
        "DbInstancePort": 0,
        "StorageEncrypted": true,
        "KmsKeyId": "arn:aws:kms:us-east-1:686699774218:key/57c11335-654c-486b-8000-efe6f8122fa4",
        "DbiResourceId": "db-JM4JBPBZXNOANYA6RSLYPA7CK4",
        "CACertificateIdentifier": "rds-ca-rsa2048-g1",
        "DomainMemberships": [],
        "CopyTagsToSnapshot": false,
        "MonitoringInterval": 0,
        "DBInstanceArn": "arn:aws:rds:us-east-1:686699774218:db:clippy-db-dev-delorian",
        "IAMDatabaseAuthenticationEnabled": false,
        "DatabaseInsightsMode": "standard",
        "PerformanceInsightsEnabled": false,
        "DeletionProtection": false,
        "AssociatedRoles": [],
        "TagList": [
            {
                "Key": "lab",
                "Value": "aws-rds-multi-az"
            },
            {
                "Key": "student",
                "Value": "dev-delorian"
            }
        ],
        "CustomerOwnedIpEnabled": false,
        "NetworkType": "IPV4",
        "BackupTarget": "region",
        "CertificateDetails": {
            "CAIdentifier": "rds-ca-rsa2048-g1",
            "ValidTill": "2027-12-25T21:24:13+00:00"
        },
        "MasterUserSecret": {
            "SecretArn": "arn:aws:secretsmanager:us-east-1:686699774218:secret:rds!db-75ab88e9-4576-40cb-bba9-e55d0e789492-Sf2oQR",
            "SecretStatus": "active",
            "KmsKeyId": "arn:aws:kms:us-east-1:686699774218:key/64c19a75-7925-4fc0-9a7c-7a46c39fb8c2"
        },
        "DedicatedLogVolume": false,
        "EngineLifecycleSupport": "open-source-rds-extended-support",
        "VPCNetworkingEnabled": true
    }
}
```

Monitor:

```console
$ while true; do
  date +%T

  aws rds describe-db-instances \
    --db-instance-identifier "clippy-db-${H}" \
    --query 'DBInstances[0].[DBInstanceStatus,AvailabilityZone]' \
    --output text

  sleep 10
done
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
```

```console
$ aws rds describe-events \
  --source-identifier "clippy-db-${H}" \
  --source-type db-instance \
  --duration 60 \
  --query 'Events[].[Date,Message]' \
  --output table
-------------------------------------------------------------------------------------------
|                                     DescribeEvents                                      |
+-----------------------------------+-----------------------------------------------------+
|  2026-12-25T22:51:48.232000+00:00 |  Multi-AZ instance failover started.                |
|  2026-12-25T22:52:05.388000+00:00 |  DB instance restarted                              |
|  2026-12-25T22:52:33.130000+00:00 |  Multi-AZ instance failover completed               |
|  2026-12-25T22:52:33.131000+00:00 |  The user requested a failover of the DB instance.  |
+-----------------------------------+-----------------------------------------------------+
```

```console
$ python3 -c "import socket,sys; print(socket.gethostbyname(sys.argv[1]))" "${DB_ENDPOINT}"
172.31.19.209
```

| Parameter       | Before Failover | After Failover |
|-----------------|-----------------|----------------|
| Primary AZ      | us-east-1d      | us-east-1b     |
| Private IP      | 172.31.63.12    | 172.31.19.209  |
| DNS Endpoint    | Unchanged       | Unchanged      |

Think: 
How long was the database unavailable? 
What does your application need to survive a failover 
(retries with a back-off, not caching the resolved IP forever)? 
Why would an app that connects with a hard-coded IP never recover?

- According to RDS events, the failover took approximately 45 seconds (44.898 seconds). 
- However, the actual database downtime was not measured 
because no continuous database connection test was performed during the failover.

- To survive a failover, an application needs to:

  - Handle temporary database connection failures.
  - Retry failed connections using exponential backoff and preferably jitter.
  - Respect the DNS TTL instead of caching the resolved IP address indefinitely.
  - Re-establish broken database connections and refresh stale connections in the connection pool.
  - Handle interrupted transactions safely.

- In our experiment, the private IP address changed from 172.31.63.12 to 172.31.19.209, 
while the RDS DNS endpoint remained unchanged.

- An application using a hard-coded IP address would continue 
trying to connect to the old primary's IP address. 
- Retrying alone would not help because the application would still target the wrong address.

- By using the RDS DNS endpoint, the application can resolve the new primary's IP address 
and automatically reconnect without changing its configuration.

## Part 5: Prove it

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

## Teardown

```console
$ ./teardown.sh
Deleting the database clippy-db-dev-delorian (no final snapshot). This takes several minutes...
  database deleted
Waiting for AWS to remove the automated backup (usually 1 to 3 minutes)...
  backup removed
deleted subnet group clippy-db-dev-delorian
deleted security group clippy-db-dev-delorian (sg-037b39a4d6ee020a4)
deleted security group clippy-app-dev-delorian (sg-0ceec078bbe4636fb)
Now run ./verify-teardown.sh
```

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