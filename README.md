# AWS S3 Deep Dive — The Complete Guide to Amazon Simple Storage Service

> **Complete AWS S3 tutorial** — everything you need to master Amazon Simple Storage Service: storage classes, bucket policies, IAM security, versioning, cross-region replication, lifecycle rules, presigned URLs, static website hosting, event notifications, multipart upload, CloudWatch monitoring, cost optimization, AWS CLI cheatsheet, and Python boto3 SDK examples — all with step-by-step instructions and diagrams. *(Updated June 2026)*

![AWS S3 Architecture Overview showing buckets, objects, regions and availability zones](images/s3-overview.svg)

---

## Why This Guide

Most AWS S3 tutorials stop at `aws s3 cp`. This guide goes deeper:

- **Beginner-friendly start** — install CLI, create your first bucket in minutes
- **Production-grade security** — IAM least-privilege, bucket policies, encryption, VPC endpoints, MFA Delete
- **Cost control** — lifecycle policies, Intelligent-Tiering, S3 Inventory, Storage Lens
- **Real code** — every concept paired with working CLI commands and Python (boto3) examples
- **Visual diagrams** — 11 SVG diagrams explaining architecture, security layers, versioning, replication, and more

**Who this is for:** backend developers, DevOps/SRE engineers, cloud architects, and anyone preparing for the AWS Solutions Architect, Developer, or SysOps certifications.

---

## Table of Contents

1. [What is S3?](#1-what-is-s3)
2. [Core Concepts](#2-core-concepts)
3. [Getting Started](#3-getting-started)
4. [Bucket Operations](#4-bucket-operations)
5. [Object Operations](#5-object-operations)
6. [Storage Classes](#6-storage-classes)
7. [Security & Access Control](#7-security--access-control)
8. [Versioning](#8-versioning)
9. [Replication](#9-replication)
10. [Lifecycle Policies](#10-lifecycle-policies)
11. [Pre-signed URLs](#11-pre-signed-urls)
12. [Static Website Hosting](#12-static-website-hosting)
13. [Event Notifications](#13-event-notifications)
14. [Multipart Upload & Performance](#14-multipart-upload--performance)
15. [Monitoring & Logging](#15-monitoring--logging)
16. [Cost Optimization](#16-cost-optimization)
17. [CLI Quick Reference](#17-cli-quick-reference)
18. [SDK Examples (Python/boto3)](#18-sdk-examples-pythonboto3)
19. [Common Errors & Troubleshooting](#19-common-errors--troubleshooting)
20. [FAQ](#20-faq)

---

## 1. What is S3?

**Amazon S3 (Simple Storage Service)** is AWS's scalable object storage service. You store files — called *objects* — inside containers called *buckets*, and access them over HTTPS using a REST API. S3 is not a file system or a block device: it is a flat key-value store built for unlimited scale. Data is automatically replicated across at least three Availability Zones, delivering **99.999999999% (11 nines) durability** — it is the backbone of AWS data storage and one of the most-used services in the cloud.

**Key numbers to memorize:**

| Property | Value |
|---|---|
| Durability | **99.999999999% (11 nines)** — one file lost per 10 million stored for 10,000 years |
| Availability | 99.99% (Standard) |
| Max object size | **5 TB** |
| Max single PUT | 5 GB (use multipart for anything larger) |
| Buckets per account | 100 (soft limit, can be raised to 1,000) |
| Objects per bucket | Unlimited |
| Key (path) length | 1,024 bytes UTF-8 |

### Common S3 Use Cases

- **Static website hosting** — serve HTML/CSS/JS from S3 + CloudFront (free SSL, global CDN)
- **Data lake storage** — store raw data in S3; query with Athena, Redshift Spectrum, or EMR
- **Backup and archive** — replace tape with Glacier Deep Archive at $0.00099/GB/month
- **Application file uploads** — user-uploaded images, videos, and documents
- **Log aggregation** — CloudWatch, ALB, CloudFront, and VPC Flow Logs all ship to S3
- **Big data pipelines** — ingest → S3 → Glue/Spark → S3 → Athena/Redshift
- **Disaster recovery** — Cross-Region Replication for geo-redundant copies
- **Software distribution** — binary artifacts, installers, container image layers

### S3 vs EBS vs EFS — When to Use Which

| Feature | S3 | EBS | EFS |
|---|---|---|---|
| **Type** | Object storage | Block storage | File storage (NFS) |
| **Access** | HTTPS REST API | Single EC2 only | Shared across EC2s |
| **Best for** | Unstructured data, backups, static sites | OS volumes, databases | Shared file systems |
| **Max size** | Unlimited | 64 TB per volume | Unlimited |
| **Latency** | Milliseconds (API) | Sub-millisecond | Low |
| **Price (us-east-1)** | $0.023/GB/month | $0.08/GB/month (gp3) | $0.30/GB/month |
| **Durability** | 11 nines (3+ AZ) | Snapshot-based | Regional |
| **Global access** | Yes (HTTPS) | No (AZ-bound) | No (region-bound) |

> **Rule of thumb:** Use S3 for *things* (files, objects), EBS for *disks* (OS, databases), EFS for *shares* (shared workloads).

![S3 Architecture Overview](images/s3-overview.svg)

---

## 2. Core Concepts

### Buckets

A **bucket** is a container for objects. It has a **globally unique name** across all AWS accounts and all regions.

```
Naming rules:
- 3–63 characters
- Lowercase letters, numbers, hyphens, and dots (periods)
- Must start/end with letter or number
- Avoid dots in bucket names used with SSL virtual-hosted style — the wildcard cert
  (*.s3.amazonaws.com) does not match multi-label names like my.bucket.s3.amazonaws.com
- Cannot be formatted as an IP address (e.g. 192.168.1.1)
```

Buckets live in a specific **region**. Data never leaves that region unless you configure replication.

### Objects

An **object** = **key** + **value** + **metadata**.

| Part | Description |
|---|---|
| **Key** | Full "path" string: `images/2024/photo.jpg`. S3 is flat — "folders" are just key prefixes |
| **Value** | The binary data (0 bytes to 5 TB) |
| **Version ID** | Populated when versioning is enabled |
| **Metadata** | System metadata (Content-Type, ETag, Last-Modified) + up to 2 KB user metadata |
| **Tags** | Up to 10 key-value pairs; used for billing, lifecycle, access control |
| **ETag** | MD5 of the object data (or a composite hash for multipart uploads) |

### S3 Endpoints

```
Virtual-hosted style (recommended):
  https://<bucket>.s3.<region>.amazonaws.com/<key>

Path style (legacy):
  https://s3.<region>.amazonaws.com/<bucket>/<key>

Accelerated (Transfer Acceleration):
  https://<bucket>.s3-accelerate.amazonaws.com/<key>

Website endpoint:
  http://<bucket>.s3-website-<region>.amazonaws.com
```

### Consistency Model

Since December 2020 S3 provides **strong read-after-write consistency** for all operations — no eventual consistency surprises.

- PUT → immediately visible to subsequent GETs
- DELETE → immediately consistent
- List operations are also strongly consistent

---

## 3. Getting Started

### Install & Configure AWS CLI

```bash
# macOS
brew install awscli

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

# Windows (PowerShell)
winget install Amazon.AWSCLI

# Verify
aws --version
```

### Configure credentials

```bash
# Interactive setup (recommended for dev)
aws configure

# You will be prompted for:
# AWS Access Key ID:      AKIA...
# AWS Secret Access Key:  ....
# Default region:         us-east-1
# Default output format:  json

# Credentials stored at: ~/.aws/credentials
# Config stored at:      ~/.aws/config
```

**Preferred for production:** Use **IAM Roles** on EC2/ECS/Lambda — no keys stored anywhere.

```bash
# Check which identity is in use
aws sts get-caller-identity
```

### Create your first bucket

```bash
# Create bucket (region required outside us-east-1)
aws s3 mb s3://my-first-bucket --region us-east-1

# Upload a file
aws s3 cp hello.txt s3://my-first-bucket/

# List bucket contents
aws s3 ls s3://my-first-bucket/

# Download the file
aws s3 cp s3://my-first-bucket/hello.txt ./hello-downloaded.txt

# Delete the file
aws s3 rm s3://my-first-bucket/hello.txt

# Remove the bucket (must be empty)
aws s3 rb s3://my-first-bucket
```

---

## 4. Bucket Operations

### Create a bucket

```bash
# us-east-1 (no LocationConstraint needed)
aws s3api create-bucket \
  --bucket my-app-bucket \
  --region us-east-1

# Any other region — must specify LocationConstraint
aws s3api create-bucket \
  --bucket my-app-bucket-eu \
  --region eu-west-1 \
  --create-bucket-configuration LocationConstraint=eu-west-1
```

### Block Public Access (always set for private data)

```bash
aws s3api put-public-access-block \
  --bucket my-app-bucket \
  --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
```

**What the 4 settings do:**

| Setting | Effect |
|---|---|
| `BlockPublicAcls` | Reject PUT requests that grant public access via ACLs |
| `IgnorePublicAcls` | Ignore any existing public ACLs on objects/bucket |
| `BlockPublicPolicy` | Reject bucket policies that grant public access |
| `RestrictPublicBuckets` | Block public and cross-account access to buckets with public policies |

### Bucket tags

```bash
aws s3api put-bucket-tagging \
  --bucket my-app-bucket \
  --tagging 'TagSet=[{Key=env,Value=production},{Key=team,Value=backend}]'
```

### Enable default encryption

```bash
# SSE-S3 (AES-256, free)
aws s3api put-bucket-encryption \
  --bucket my-app-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      },
      "BucketKeyEnabled": true
    }]
  }'

# SSE-KMS (use your own KMS key, audit trail)
aws s3api put-bucket-encryption \
  --bucket my-app-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:us-east-1:123456789:key/your-key-id"
      },
      "BucketKeyEnabled": true
    }]
  }'
```

> **Bucket Key** (`BucketKeyEnabled: true`): Dramatically reduces KMS API calls and cost by generating a short-lived bucket-level key used to encrypt objects, rather than calling KMS per object.

### Enforce HTTPS-only access

```bash
aws s3api put-bucket-policy \
  --bucket my-app-bucket \
  --policy '{
    "Version": "2012-10-17",
    "Statement": [{
      "Sid": "DenyNonHTTPS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-app-bucket",
        "arn:aws:s3:::my-app-bucket/*"
      ],
      "Condition": {
        "Bool": { "aws:SecureTransport": "false" }
      }
    }]
  }'
```

### List all buckets

```bash
aws s3 ls
# or
aws s3api list-buckets --query "Buckets[].Name" --output text
```

### Delete a non-empty bucket

```bash
# Remove all objects (including versions)
aws s3 rm s3://my-app-bucket --recursive

# Delete all object versions (if versioning was enabled)
aws s3api delete-objects \
  --bucket my-app-bucket \
  --delete "$(aws s3api list-object-versions \
    --bucket my-app-bucket \
    --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' \
    --output json)"

# Then delete the bucket
aws s3 rb s3://my-app-bucket
```

---

## 5. Object Operations

### Upload objects

```bash
# Single file
aws s3 cp local-file.txt s3://my-bucket/prefix/file.txt

# With metadata and storage class
aws s3 cp report.pdf s3://my-bucket/reports/report.pdf \
  --storage-class STANDARD_IA \
  --metadata "author=alice,project=q4" \
  --content-type "application/pdf"

# Entire directory (recursive)
aws s3 cp ./local-dir/ s3://my-bucket/data/ --recursive

# Sync (like rsync — only uploads changed/new files)
aws s3 sync ./local-dir/ s3://my-bucket/data/ \
  --exclude "*.tmp" \
  --delete  # removes objects in S3 not in local dir
```

### Download objects

```bash
# Single object
aws s3 cp s3://my-bucket/data/file.txt ./file.txt

# Entire prefix
aws s3 cp s3://my-bucket/data/ ./local-data/ --recursive

# Byte-range fetch (partial object)
aws s3api get-object \
  --bucket my-bucket \
  --key large-file.bin \
  --range "bytes=0-1048575" \
  part1.bin
```

### List objects

```bash
# Basic list
aws s3 ls s3://my-bucket/prefix/

# Recursive list with human-readable sizes
aws s3 ls s3://my-bucket/ --recursive --human-readable --summarize

# Low-level with pagination and filtering
aws s3api list-objects-v2 \
  --bucket my-bucket \
  --prefix "logs/2024/" \
  --delimiter "/" \
  --max-items 1000 \
  --query "Contents[].{Key:Key,Size:Size,LastModified:LastModified}"
```

### Object metadata

```bash
# Get metadata (HEAD request — no download)
aws s3api head-object \
  --bucket my-bucket \
  --key data/file.txt

# Copy object and change storage class (server-side, no download)
aws s3api copy-object \
  --bucket my-bucket \
  --copy-source my-bucket/data/old-file.txt \
  --key data/old-file.txt \
  --storage-class GLACIER_IR \
  --metadata-directive COPY

# Add/update user metadata (requires copy, cannot update in place)
aws s3api copy-object \
  --bucket my-bucket \
  --copy-source my-bucket/data/file.txt \
  --key data/file.txt \
  --metadata "version=2,status=reviewed" \
  --metadata-directive REPLACE
```

### Object tags

```bash
# Put tags on an object
aws s3api put-object-tagging \
  --bucket my-bucket \
  --key data/file.txt \
  --tagging 'TagSet=[{Key=env,Value=prod},{Key=confidential,Value=true}]'

# Get tags
aws s3api get-object-tagging --bucket my-bucket --key data/file.txt

# Delete tags
aws s3api delete-object-tagging --bucket my-bucket --key data/file.txt
```

---

## 6. Storage Classes

![AWS S3 storage classes comparison table: Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant, Glacier Flexible, Deep Archive — with cost, retrieval time, and minimum duration](images/s3-storage-classes.svg)

### Choosing the Right Class

```
Access frequency:
  > 1x/month       → S3 Standard
  Unknown           → S3 Intelligent-Tiering
  < 1x/month        → S3 Standard-IA or One Zone-IA
  < 1x/quarter      → Glacier Instant Retrieval
  < 1x/year         → Glacier Flexible Retrieval
  Compliance only   → Glacier Deep Archive
```

### Intelligent-Tiering Tiers

| Tier | Access Pattern | Monitoring Fee |
|---|---|---|
| Frequent Access | > 30 days inactive → moves down | $0.0025/1000 objects/month |
| Infrequent Access | 30–90 days inactive | (included) |
| Archive Instant Access | 90+ days inactive | (included) |
| Archive Access (opt-in) | 90–180+ days | (included) |
| Deep Archive Access (opt-in) | 180+ days | (included) |

> Objects smaller than 128 KB are always billed at Frequent Access rates regardless of tier.

### Set storage class on upload

```bash
aws s3 cp file.txt s3://my-bucket/ --storage-class INTELLIGENT_TIERING
```

Available values:
- `STANDARD` (default)
- `REDUCED_REDUNDANCY` (deprecated — avoid)
- `STANDARD_IA`
- `ONEZONE_IA`
- `INTELLIGENT_TIERING`
- `GLACIER` (Flexible Retrieval)
- `GLACIER_IR` (Instant Retrieval)
- `DEEP_ARCHIVE`

---

## 7. Security & Access Control

![AWS S3 security model diagram: IAM identity → IAM policy → bucket policy → encryption layers including SSE-S3, SSE-KMS, SSE-C and in-transit TLS](images/s3-security.svg)

### IAM Policy Example — Least Privilege

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadFromSpecificPrefix",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion"],
      "Resource": "arn:aws:s3:::my-bucket/reports/*"
    },
    {
      "Sid": "AllowListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-bucket",
      "Condition": {
        "StringLike": { "s3:prefix": ["reports/*"] }
      }
    }
  ]
}
```

### Bucket Policy — Cross-Account Access

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCrossAccountRead",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT-B-ID:role/DataReaderRole"
      },
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/*"
      ]
    }
  ]
}
```

### Bucket Policy — IP Allowlist

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
      "Condition": {
        "NotIpAddress": {
          "aws:SourceIp": ["203.0.113.0/24", "192.168.1.100/32"]
        }
      }
    }
  ]
}
```

### VPC Endpoint Policy (restrict to VPC only)

```bash
# Create VPC Gateway Endpoint for S3
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-1234567890abcdef0 \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids rtb-1234567890abcdef0

# Add condition to bucket policy:
# "aws:sourceVpce": "vpce-xxxxx"
```

### Encryption in transit — enforce TLS

Add this to your bucket policy (see section 4 above). To verify:

```bash
# Should succeed
curl -k https://my-bucket.s3.amazonaws.com/

# Should fail with HTTP 403 if policy is set
curl http://my-bucket.s3.amazonaws.com/
```

### MFA Delete

```bash
# Enable MFA Delete (requires versioning + root account + physical MFA)
aws s3api put-bucket-versioning \
  --bucket my-bucket \
  --versioning-configuration Status=Enabled,MFADelete=Enabled \
  --mfa "arn:aws:iam::123456789:mfa/root-account-mfa-device 123456"
```

---

## 8. Versioning

![S3 object versioning lifecycle: PUT creates new version, soft DELETE adds delete marker, restoring by deleting the marker, permanent delete by version ID](images/s3-versioning.svg)

### Enable Versioning

```bash
aws s3api put-bucket-versioning \
  --bucket my-bucket \
  --versioning-configuration Status=Enabled
```

States: `Enabled` → `Suspended` → `Enabled` (cannot go back to unversioned once enabled).

### Working with Versions

```bash
# List all versions of all objects
aws s3api list-object-versions --bucket my-bucket

# List versions of a specific object
aws s3api list-object-versions \
  --bucket my-bucket \
  --prefix "reports/report.pdf"

# Get a specific version
aws s3api get-object \
  --bucket my-bucket \
  --key reports/report.pdf \
  --version-id abc123 \
  ./report-v1.pdf

# Delete a specific version permanently
aws s3api delete-object \
  --bucket my-bucket \
  --key reports/report.pdf \
  --version-id abc123

# Soft-delete (creates delete marker) — no VersionId
aws s3api delete-object \
  --bucket my-bucket \
  --key reports/report.pdf

# Restore by deleting the delete marker
# 1. Find the delete marker's version ID
aws s3api list-object-versions \
  --bucket my-bucket \
  --prefix "reports/report.pdf" \
  --query "DeleteMarkers"

# 2. Delete the marker
aws s3api delete-object \
  --bucket my-bucket \
  --key reports/report.pdf \
  --version-id <delete-marker-version-id>
```

### Clean up all old versions (bulk delete)

```bash
# Delete all non-current versions
aws s3api list-object-versions \
  --bucket my-bucket \
  --query "Versions[?IsLatest==\`false\`].{Key:Key,VersionId:VersionId}" \
  --output json | \
  jq '{Objects: .}' | \
  aws s3api delete-objects --bucket my-bucket --delete file:///dev/stdin
```

---

## 9. Replication

![S3 replication diagram showing Cross-Region Replication (CRR) and Same-Region Replication (SRR) with IAM role, Replication Time Control (RTC), and delete marker replication options](images/s3-replication.svg)

### Prerequisites

1. Versioning enabled on **both** source and destination buckets
2. IAM role granting S3 permission to replicate

### Create the IAM Role

```json
// Trust policy
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "s3.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}

// Permission policy
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetReplicationConfiguration", "s3:ListBucket"],
      "Resource": "arn:aws:s3:::source-bucket"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObjectVersion",
        "s3:GetObjectVersionAcl",
        "s3:GetObjectVersionTagging"
      ],
      "Resource": "arn:aws:s3:::source-bucket/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ReplicateObject",
        "s3:ReplicateDelete",
        "s3:ReplicateTags"
      ],
      "Resource": "arn:aws:s3:::destination-bucket/*"
    }
  ]
}
```

### Configure Replication

```bash
aws s3api put-bucket-replication \
  --bucket source-bucket \
  --replication-configuration '{
    "Role": "arn:aws:iam::123456789:role/S3ReplicationRole",
    "Rules": [{
      "ID": "ReplicateAll",
      "Status": "Enabled",
      "Filter": {},
      "Destination": {
        "Bucket": "arn:aws:s3:::destination-bucket",
        "StorageClass": "STANDARD_IA",
        "ReplicationTime": {
          "Status": "Enabled",
          "Time": { "Minutes": 15 }
        },
        "Metrics": {
          "Status": "Enabled",
          "EventThreshold": { "Minutes": 15 }
        }
      },
      "DeleteMarkerReplication": { "Status": "Enabled" }
    }]
  }'
```

### Replicate existing objects (S3 Batch Replication)

```bash
# Create a Batch Operations job — requires a manifest or inventory
aws s3control create-job \
  --account-id 123456789 \
  --operation '{"S3ReplicateObject": {}}' \
  --manifest '...' \
  --role-arn arn:aws:iam::123456789:role/BatchOpsRole \
  --priority 10 \
  --region us-east-1
```

---

## 10. Lifecycle Policies

![S3 lifecycle policy diagram: automatic transitions from Standard → Standard-IA → Glacier Instant → Glacier Flexible → Deep Archive → Expiration with minimum days and cost per GB](images/s3-lifecycle.svg)

### Apply a lifecycle rule

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-bucket \
  --lifecycle-configuration '{
    "Rules": [
      {
        "ID": "archive-old-logs",
        "Status": "Enabled",
        "Filter": { "Prefix": "logs/" },
        "Transitions": [
          { "Days": 30, "StorageClass": "STANDARD_IA" },
          { "Days": 90, "StorageClass": "GLACIER_IR" },
          { "Days": 365, "StorageClass": "DEEP_ARCHIVE" }
        ],
        "Expiration": { "Days": 730 },
        "NoncurrentVersionTransitions": [
          { "NoncurrentDays": 30, "StorageClass": "STANDARD_IA" },
          { "NoncurrentDays": 90, "StorageClass": "GLACIER_IR" }
        ],
        "NoncurrentVersionExpiration": { "NoncurrentDays": 180 },
        "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
      }
    ]
  }'
```

### Common Lifecycle Patterns

```bash
# Pattern 1: Delete incomplete multipart uploads
{
  "ID": "cleanup-multipart",
  "Status": "Enabled",
  "Filter": {},
  "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
}

# Pattern 2: Auto-delete temp files
{
  "ID": "delete-tmp",
  "Status": "Enabled",
  "Filter": { "Prefix": "tmp/" },
  "Expiration": { "Days": 1 }
}

# Pattern 3: Move everything older than 90 days to Glacier Instant Retrieval
{
  "ID": "cold-storage",
  "Status": "Enabled",
  "Filter": {},
  "Transitions": [
    { "Days": 90, "StorageClass": "GLACIER_IR" }
  ]
}

# Pattern 4: Expire delete markers when no other versions remain
{
  "ID": "cleanup-markers",
  "Status": "Enabled",
  "Filter": {},
  "Expiration": { "ExpiredObjectDeleteMarker": true }
}
```

### Minimum transition durations to remember

> **Two different concepts here — read carefully:**
> - For **Standard-IA / One Zone-IA**: the lifecycle rule itself rejects `Days < 30` (hard API error).
> - For **Glacier tiers**: the lifecycle rule accepts any `Days` value, but S3 bills you for the minimum storage duration regardless of when you transition. Plan your rules to meet these billing minimums to avoid wasted spend.

| From → To | Lifecycle rule min | Billing min at destination |
|---|---|---|
| Standard → Standard-IA | **30 days** (enforced) | 30 days |
| Standard → One Zone-IA | **30 days** (enforced) | 30 days |
| Standard → Glacier IR | No rule minimum | 90 days |
| Standard → Glacier Flexible | No rule minimum | 90 days |
| Standard → Deep Archive | No rule minimum | 180 days |
| Standard-IA → Glacier | **30 days since last transition** | 90 days |

---

## 11. Pre-signed URLs

![S3 presigned URL flow: app server signs URL with AWS credentials, client uses URL directly to GET or PUT objects from S3 without needing AWS credentials](images/s3-presigned-url.svg)

Pre-signed URLs let you share time-limited access to a private object **without exposing your AWS credentials**.

### Generate via CLI

```bash
# GET (download) — expires in 1 hour
aws s3 presign s3://my-bucket/private/report.pdf \
  --expires-in 3600

# Result: https://my-bucket.s3.amazonaws.com/private/report.pdf?X-Amz-Algorithm=...
```

### Generate via Python (boto3)

```python
import boto3
from botocore.config import Config

s3 = boto3.client(
    's3',
    region_name='us-east-1',
    config=Config(signature_version='s3v4')
)

# Download URL
url = s3.generate_presigned_url(
    'get_object',
    Params={'Bucket': 'my-bucket', 'Key': 'private/report.pdf'},
    ExpiresIn=3600  # seconds (max 604800 = 7 days)
)

# Upload URL (client PUTs directly to S3)
url = s3.generate_presigned_url(
    'put_object',
    Params={
        'Bucket': 'my-bucket',
        'Key': 'uploads/user-file.jpg',
        'ContentType': 'image/jpeg'
    },
    ExpiresIn=900  # 15 minutes
)

# Presigned POST (HTML form upload — enforces size limit + conditions)
response = s3.generate_presigned_post(
    Bucket='my-bucket',
    Key='uploads/${filename}',
    Fields={'Content-Type': 'image/jpeg'},
    Conditions=[
        ['content-length-range', 1024, 10485760],  # 1KB – 10MB
        {'Content-Type': 'image/jpeg'}
    ],
    ExpiresIn=900
)
# response = {'url': '...', 'fields': {...}}
# Use in HTML form: <form action=url method=POST enctype=multipart/form-data>
```

### Key rules for pre-signed URLs

- The URL is signed with the **credentials at generation time**. If that IAM role is revoked, the URL stops working.
- If you use a **temporary credential** (role/STS), the URL expires at the earlier of: your specified `ExpiresIn` or the credential's own expiry.
- Max expiry: **7 days** (604,800 seconds) with SigV4.
- Works with **GET, PUT, DELETE, HEAD** operations.

---

## 12. Static Website Hosting

![S3 static website hosting architecture: Route53 → CloudFront CDN → private S3 bucket with Origin Access Control (OAC), index.html and error.html setup](images/s3-website-hosting.svg)

### Step-by-step setup

```bash
# Step 1: Create the bucket
aws s3api create-bucket \
  --bucket my-website-bucket \
  --region us-east-1

# Step 2: Disable Block Public Access (required for public website)
aws s3api put-public-access-block \
  --bucket my-website-bucket \
  --public-access-block-configuration \
    "BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false"

# Step 3: Apply public read bucket policy
aws s3api put-bucket-policy \
  --bucket my-website-bucket \
  --policy '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-website-bucket/*"
    }]
  }'

# Step 4: Enable website hosting
aws s3api put-bucket-website \
  --bucket my-website-bucket \
  --website-configuration '{
    "IndexDocument": { "Suffix": "index.html" },
    "ErrorDocument": { "Key": "error.html" }
  }'

# Step 5: Upload your site
aws s3 sync ./dist/ s3://my-website-bucket/ \
  --cache-control "max-age=86400" \
  --exclude "*.html"

# Upload HTML with no-cache
aws s3 sync ./dist/ s3://my-website-bucket/ \
  --include "*.html" \
  --cache-control "no-cache, no-store, must-revalidate"

# Step 6: Get the website endpoint
aws s3api get-bucket-website --bucket my-website-bucket
# URL: http://my-website-bucket.s3-website-us-east-1.amazonaws.com
```

### Add CloudFront (HTTPS + custom domain)

> The snippet below shows the key fields — a real distribution also needs `CallerReference`, `TargetOriginId` in `DefaultCacheBehavior`, `Aliases` (for custom domain), and an ACM certificate. Use the console or IaC (Terraform/CDK) for production setup.

```bash
# Create CloudFront distribution with OAC (Origin Access Control)
# OAC replaces the legacy OAI — set OriginAccessIdentity to empty string when using OAC
aws cloudfront create-distribution \
  --distribution-config '{
    "CallerReference": "my-site-001",
    "Origins": {
      "Quantity": 1,
      "Items": [{
        "Id": "S3Origin",
        "DomainName": "my-website-bucket.s3.amazonaws.com",
        "S3OriginConfig": { "OriginAccessIdentity": "" },
        "OriginAccessControlId": "your-oac-id"
      }]
    },
    "DefaultCacheBehavior": {
      "TargetOriginId": "S3Origin",
      "ViewerProtocolPolicy": "redirect-to-https",
      "Compress": true,
      "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
      "AllowedMethods": { "Quantity": 2, "Items": ["GET","HEAD"] },
      "ForwardedValues": { "QueryString": false, "Cookies": { "Forward": "none" } },
      "MinTTL": 0
    },
    "DefaultRootObject": "index.html",
    "Enabled": true,
    "Comment": "My website"
  }'
```

> With CloudFront + OAC, your S3 bucket can remain **private** (block all public access). CloudFront gets exclusive access via bucket policy scoped to the CloudFront service principal.

### SPA Routing (React / Vue / Angular)

For single-page apps with client-side routing, configure the error document to `index.html` so 404s are served your app shell:

```bash
aws s3api put-bucket-website \
  --bucket my-website-bucket \
  --website-configuration '{
    "IndexDocument": { "Suffix": "index.html" },
    "ErrorDocument": { "Key": "index.html" }
  }'
```

Or in CloudFront: add a **Custom Error Response** for 403/404 → `/index.html` → HTTP 200.

---

## 13. Event Notifications

![S3 event notifications architecture: S3 triggers fan out to Amazon SQS, SNS, Lambda, and EventBridge on ObjectCreated, ObjectRemoved, and ObjectRestore events](images/s3-event-notifications.svg)

S3 can invoke destinations when objects are created, deleted, or restored.

### Notification Destinations

| Destination | Best for |
|---|---|
| **Amazon SQS** | Reliable buffered processing; consumer polls queue |
| **Amazon SNS** | Fan-out to multiple subscribers (email, SMS, SQS, Lambda) |
| **AWS Lambda** | Instant serverless processing |
| **Amazon EventBridge** | Complex routing, content filtering, replay, cross-account |

### SQS Notification Setup

```bash
# 1. Create SQS queue
aws sqs create-queue --queue-name s3-events-queue

# 2. Get queue ARN
QUEUE_ARN=$(aws sqs get-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/123456789/s3-events-queue \
  --attribute-names QueueArn \
  --query "Attributes.QueueArn" --output text)

# 3. Grant S3 permission to send to SQS
aws sqs set-queue-attributes \
  --queue-url https://sqs.us-east-1.amazonaws.com/123456789/s3-events-queue \
  --attributes '{
    "Policy": "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"s3.amazonaws.com\"},\"Action\":\"sqs:SendMessage\",\"Resource\":\"'"$QUEUE_ARN"'\",\"Condition\":{\"ArnLike\":{\"aws:SourceArn\":\"arn:aws:s3:::my-bucket\"}}}]}"
  }'

# 4. Configure bucket notification
aws s3api put-bucket-notification-configuration \
  --bucket my-bucket \
  --notification-configuration '{
    "QueueConfigurations": [{
      "QueueArn": "'"$QUEUE_ARN"'",
      "Events": ["s3:ObjectCreated:*"],
      "Filter": {
        "Key": {
          "FilterRules": [
            { "Name": "prefix", "Value": "uploads/" },
            { "Name": "suffix", "Value": ".jpg" }
          ]
        }
      }
    }]
  }'
```

### Lambda Notification Setup

```bash
# Grant S3 permission to invoke Lambda
aws lambda add-permission \
  --function-name my-image-processor \
  --statement-id s3-invoke \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::my-bucket \
  --source-account 123456789

# Configure notification
aws s3api put-bucket-notification-configuration \
  --bucket my-bucket \
  --notification-configuration '{
    "LambdaFunctionConfigurations": [{
      "LambdaFunctionArn": "arn:aws:lambda:us-east-1:123456789:function:my-image-processor",
      "Events": ["s3:ObjectCreated:*"],
      "Filter": {
        "Key": {
          "FilterRules": [
            { "Name": "prefix", "Value": "images/" }
          ]
        }
      }
    }]
  }'
```

### EventBridge Integration

```bash
# Enable EventBridge for a bucket (sends all events)
aws s3api put-bucket-notification-configuration \
  --bucket my-bucket \
  --notification-configuration '{"EventBridgeConfiguration": {}}'

# Then create EventBridge rule to filter and route
aws events put-rule \
  --name "s3-new-uploads" \
  --event-pattern '{
    "source": ["aws.s3"],
    "detail-type": ["Object Created"],
    "detail": {
      "bucket": { "name": ["my-bucket"] },
      "object": { "key": [{ "prefix": "uploads/" }] }
    }
  }'
```

### Lambda handler for S3 events

```python
import json
import boto3
import urllib.parse

s3 = boto3.client('s3')

def lambda_handler(event, context):
    for record in event['Records']:
        bucket = record['s3']['bucket']['name']
        key = urllib.parse.unquote_plus(record['s3']['object']['key'])
        size = record['s3']['object']['size']
        event_name = record['eventName']

        print(f"Event: {event_name} | Bucket: {bucket} | Key: {key} | Size: {size}")

        # Get the object metadata
        response = s3.head_object(Bucket=bucket, Key=key)
        content_type = response['ContentType']
        print(f"Content-Type: {content_type}")

        # Your processing logic here...
```

---

## 14. Multipart Upload & Performance

![S3 multipart upload diagram comparing single PUT (fails on large files) vs multipart upload with parallel parts, resumable upload, and up to 5TB object support](images/s3-multipart-upload.svg)

### When to use multipart upload

| Object size | Recommendation |
|---|---|
| < 5 MB | Single PUT |
| 5 MB – 100 MB | Single PUT (or multipart) |
| > 100 MB | **Multipart upload** |
| > 5 GB | Multipart upload **required** |

AWS CLI and SDKs automatically use multipart upload above a configurable threshold.

### CLI multipart upload (manual)

```bash
# Step 1: Initiate
UPLOAD_ID=$(aws s3api create-multipart-upload \
  --bucket my-bucket \
  --key large-file.zip \
  --query "UploadId" --output text)

echo "Upload ID: $UPLOAD_ID"

# Step 2: Split file into parts (example: 100MB chunks)
split -b 100m large-file.zip part_

# Step 3: Upload parts in parallel using background jobs
# ETags from --output text already include the required surrounding quotes (e.g. "\"abc123\"")
aws s3api upload-part \
  --bucket my-bucket --key large-file.zip \
  --upload-id $UPLOAD_ID --part-number 1 \
  --body part_aa --output json > /tmp/part1.json &

aws s3api upload-part \
  --bucket my-bucket --key large-file.zip \
  --upload-id $UPLOAD_ID --part-number 2 \
  --body part_ab --output json > /tmp/part2.json &

wait  # wait for all background jobs to finish

ETag1=$(jq -r '.ETag' /tmp/part1.json)
ETag2=$(jq -r '.ETag' /tmp/part2.json)

# Step 4: Complete — use printf or jq to build JSON safely
# (ETag values contain embedded quotes; do NOT interpolate into a double-quoted shell string)
aws s3api complete-multipart-upload \
  --bucket my-bucket --key large-file.zip \
  --upload-id $UPLOAD_ID \
  --multipart-upload "$(jq -n \
    --arg e1 "$ETag1" --arg e2 "$ETag2" \
    '{"Parts":[{"PartNumber":1,"ETag":$e1},{"PartNumber":2,"ETag":$e2}]}')"

# Abort if something went wrong
aws s3api abort-multipart-upload \
  --bucket my-bucket --key large-file.zip \
  --upload-id $UPLOAD_ID
```

### Python multipart upload (boto3)

```python
import boto3
from boto3.s3.transfer import TransferConfig

s3 = boto3.client('s3')

config = TransferConfig(
    multipart_threshold=8 * 1024 * 1024,      # 8 MB
    multipart_chunksize=8 * 1024 * 1024,       # 8 MB per part
    max_concurrency=10,                         # parallel threads
    use_threads=True
)

# Upload with progress callback
def progress(bytes_transferred):
    print(f"\rUploaded: {bytes_transferred / 1024 / 1024:.1f} MB", end='')

s3.upload_file(
    'large-file.zip',
    'my-bucket',
    'large-file.zip',
    Config=config,
    Callback=progress
)
```

### Transfer Acceleration

Routes uploads through CloudFront edge locations — useful for clients far from the bucket's region.

```bash
# Enable Transfer Acceleration on bucket
aws s3api put-bucket-accelerate-configuration \
  --bucket my-bucket \
  --accelerate-configuration Status=Enabled

# Use the accelerated endpoint
aws s3 cp large-file.zip s3://my-bucket/ \
  --endpoint-url https://my-bucket.s3-accelerate.amazonaws.com
```

### Byte-range fetch (parallel downloads)

Download different byte ranges of the same object in parallel, then reassemble:

```python
import boto3
import concurrent.futures

s3 = boto3.client('s3')

def download_range(bucket, key, start, end, part_num):
    resp = s3.get_object(
        Bucket=bucket,
        Key=key,
        Range=f'bytes={start}-{end}'
    )
    return part_num, resp['Body'].read()

# Download 1 GB file in 100 MB chunks, 10 parallel
CHUNK = 100 * 1024 * 1024
total_size = 1024 * 1024 * 1024

ranges = [(i * CHUNK, min((i+1) * CHUNK - 1, total_size - 1), i)
          for i in range((total_size + CHUNK - 1) // CHUNK)]

with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
    futures = [executor.submit(download_range, 'bucket', 'key', s, e, n)
               for s, e, n in ranges]
    parts = sorted([f.result() for f in futures], key=lambda x: x[0])

with open('output.bin', 'wb') as f:
    for _, data in parts:
        f.write(data)
```

### S3 request rate limits

S3 auto-scales request rate per prefix. Current limits:

| Operation | Rate (per prefix per second) |
|---|---|
| GET / HEAD | **5,500** |
| PUT / COPY / POST / DELETE | **3,500** |

**Tip:** You no longer need to randomize key prefixes for performance (pre-2018 advice). S3 automatically partitions based on prefix hash. Use meaningful prefixes — `year/month/day/` is fine.

---

## 15. Monitoring & Logging

![S3 monitoring overview: CloudWatch request metrics and alarms, S3 server access logs with Athena queries, and CloudTrail management and data event logging](images/s3-monitoring.svg)

### Enable S3 Request Metrics (CloudWatch)

```bash
aws s3api put-bucket-metrics-configuration \
  --bucket my-bucket \
  --id EntireBucket \
  --metrics-configuration '{
    "Id": "EntireBucket",
    "Filter": {}
  }'
```

### Create CloudWatch Alarm for 4xx errors

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name S3-4xx-Errors-my-bucket \
  --alarm-description "Alert on S3 4xx errors" \
  --namespace AWS/S3 \
  --metric-name 4xxErrors \
  --dimensions Name=BucketName,Value=my-bucket Name=FilterId,Value=EntireBucket \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 100 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --alarm-actions arn:aws:sns:us-east-1:123456789:alerts \
  --treat-missing-data notBreaching
```

### Enable S3 Server Access Logging

> **Note:** The old ACL-based log delivery approach (`put-bucket-acl` with `LogDelivery` group) is deprecated. Since April 2023 new buckets have Object Ownership set to `BucketOwnerEnforced` by default, which disables ACLs entirely. Use the bucket policy approach below instead.

```bash
# Step 1: Create a dedicated logging bucket
aws s3api create-bucket \
  --bucket my-bucket-access-logs \
  --region us-east-1

# Step 2: Grant S3 log delivery service principal permission to write logs
# (modern approach — works with Object Ownership: BucketOwnerEnforced)
aws s3api put-bucket-policy \
  --bucket my-bucket-access-logs \
  --policy '{
    "Version": "2012-10-17",
    "Statement": [{
      "Sid": "S3ServerAccessLogsPolicy",
      "Effect": "Allow",
      "Principal": { "Service": "logging.s3.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-bucket-access-logs/logs/my-bucket/*",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::my-bucket" },
        "StringEquals": { "aws:SourceAccount": "YOUR-ACCOUNT-ID" }
      }
    }]
  }'

# Step 3: Enable logging on source bucket
aws s3api put-bucket-logging \
  --bucket my-bucket \
  --bucket-logging-status '{
    "LoggingEnabled": {
      "TargetBucket": "my-bucket-access-logs",
      "TargetPrefix": "logs/my-bucket/"
    }
  }'
```

### Query Access Logs with Athena

```sql
-- Create Athena table over S3 access logs
CREATE EXTERNAL TABLE s3_access_logs (
  bucket_owner STRING,
  bucket STRING,
  request_datetime STRING,
  remote_ip STRING,
  requester STRING,
  request_id STRING,
  operation STRING,
  key STRING,
  request_uri STRING,
  http_status INT,
  error_code STRING,
  bytes_sent BIGINT,
  object_size BIGINT,
  total_time INT,
  turn_around_time INT,
  referrer STRING,
  user_agent STRING,
  version_id STRING
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.RegexSerDe'
WITH SERDEPROPERTIES (
  'input.regex' = '([^ ]*) ([^ ]*) \\[(.*?)\\] ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) (\"[^\"]*\"|-) (-|[0-9]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) ([^ ]*) (\"[^\"]*\"|-) ([^ ]*)(.*)'
)
LOCATION 's3://my-bucket-access-logs/logs/my-bucket/';

-- Top 10 accessed keys
SELECT key, COUNT(*) as hits
FROM s3_access_logs
WHERE http_status = 200
GROUP BY key
ORDER BY hits DESC
LIMIT 10;
```

### Enable CloudTrail Data Events

```bash
aws cloudtrail put-event-selectors \
  --trail-name MyTrail \
  --event-selectors '[{
    "ReadWriteType": "All",
    "IncludeManagementEvents": true,
    "DataResources": [{
      "Type": "AWS::S3::Object",
      "Values": ["arn:aws:s3:::my-sensitive-bucket/"]
    }]
  }]'
```

---

## 16. Cost Optimization

### The 4 cost components

```
Total S3 Cost =
  Storage cost       (GB-month per storage class)
+ Request cost       (per API call)
+ Data transfer out  (to internet / other regions)
+ Management fees    (Intelligent-Tiering monitoring, S3 Inventory, etc.)
```

### Key cost levers

| Action | Savings |
|---|---|
| Move infrequent data to Standard-IA or Glacier | 45–99% on storage |
| Use Intelligent-Tiering for unknown patterns | Auto-saves on IA/Archive tiers |
| Enable Lifecycle policies | Automatic tier-down + deletion |
| Abort incomplete multipart uploads | Avoid phantom storage charges |
| Use S3 Inventory instead of frequent ListObjects | Lower API costs at scale |
| Compress data before upload | Reduce storage + transfer costs |
| Use CloudFront in front of S3 | Free S3 → CloudFront transfer; edge caching reduces origin hits |
| Requester Pays buckets | Shift data transfer costs to consumers |
| S3 Storage Lens | Identify cold data and wasted space at scale |

### S3 Storage Lens (overview dashboard)

```bash
# Enable S3 Storage Lens with advanced metrics
aws s3control put-storage-lens-configuration \
  --account-id 123456789 \
  --config-id my-storage-lens \
  --storage-lens-configuration '{
    "Id": "my-storage-lens",
    "AccountLevel": {
      "ActivityMetrics": { "IsEnabled": true },
      "BucketLevel": {
        "ActivityMetrics": { "IsEnabled": true }
      }
    },
    "IsEnabled": true
  }'
```

### S3 Inventory (replace ListObjects at scale)

```bash
aws s3api put-bucket-inventory-configuration \
  --bucket my-bucket \
  --id weekly-inventory \
  --inventory-configuration '{
    "Id": "weekly-inventory",
    "IsEnabled": true,
    "Destination": {
      "S3BucketDestination": {
        "Bucket": "arn:aws:s3:::my-inventory-bucket",
        "Format": "CSV",
        "Prefix": "inventory/my-bucket/"
      }
    },
    "Schedule": { "Frequency": "Weekly" },
    "IncludedObjectVersions": "Current",
    "OptionalFields": [
      "Size", "LastModifiedDate", "StorageClass",
      "IntelligentTieringAccessTier", "ReplicationStatus"
    ]
  }'
```

### Requester Pays

```bash
# Enable — requester pays for GET requests and data transfer
aws s3api put-bucket-request-payment \
  --bucket my-dataset-bucket \
  --request-payment-configuration '{"Payer": "Requester"}'

# Requester must add this header
aws s3 cp s3://my-dataset-bucket/data.csv . \
  --request-payer requester
```

---

## 17. CLI Quick Reference

```bash
# ── Bucket ──────────────────────────────────────────────────────────────
aws s3 mb s3://bucket                          # create bucket
aws s3 rb s3://bucket                          # remove empty bucket
aws s3 rb s3://bucket --force                  # remove bucket + all objects
aws s3 ls                                      # list all buckets
aws s3 ls s3://bucket/prefix/                  # list prefix
aws s3 ls s3://bucket/ --recursive             # list all objects

# ── Copy / Sync ──────────────────────────────────────────────────────────
aws s3 cp file.txt s3://bucket/key             # upload
aws s3 cp s3://bucket/key ./local              # download
aws s3 cp s3://bucket/key1 s3://bucket/key2   # server-side copy
aws s3 sync ./local s3://bucket/prefix/        # upload changed files
aws s3 sync s3://bucket/prefix/ ./local        # download changed files
aws s3 sync s3://src/ s3://dst/                # bucket-to-bucket sync

# ── Remove ───────────────────────────────────────────────────────────────
aws s3 rm s3://bucket/key                      # delete object
aws s3 rm s3://bucket/prefix/ --recursive      # delete all in prefix

# ── Presign ──────────────────────────────────────────────────────────────
aws s3 presign s3://bucket/key                 # presign URL (1 hour)
aws s3 presign s3://bucket/key --expires-in 86400  # 24 hours

# ── s3api (low-level) ────────────────────────────────────────────────────
aws s3api head-object --bucket b --key k       # object metadata
aws s3api get-object --bucket b --key k out    # download
aws s3api put-object --bucket b --key k --body f  # upload
aws s3api list-objects-v2 --bucket b --prefix p   # list
aws s3api list-object-versions --bucket b      # all versions
aws s3api get-bucket-versioning --bucket b     # versioning state
aws s3api get-bucket-policy --bucket b         # bucket policy
aws s3api get-bucket-lifecycle-configuration --bucket b  # lifecycle
aws s3api get-bucket-replication --bucket b    # replication config

# ── Useful filters ───────────────────────────────────────────────────────
# Total size of a bucket (bytes)
aws s3 ls s3://bucket/ --recursive | awk '{sum+=$3} END {print sum/1024/1024 " MB"}'

# Count objects
aws s3 ls s3://bucket/ --recursive | wc -l

# List objects larger than 1 GB
aws s3api list-objects-v2 --bucket bucket --query "Contents[?Size>\`1073741824\`].{Key:Key,Size:Size}"
```

---

## 18. SDK Examples (Python/boto3)

### Setup

```bash
pip install boto3
```

```python
import boto3
import botocore

# Default credentials (from env, ~/.aws/credentials, IAM role)
s3 = boto3.client('s3', region_name='us-east-1')

# Or explicit credentials (avoid in production — use IAM roles)
s3 = boto3.client(
    's3',
    aws_access_key_id='AKIA...',
    aws_secret_access_key='...',
    region_name='us-east-1'
)

# Resource API (higher-level, OO interface)
s3_resource = boto3.resource('s3')
bucket = s3_resource.Bucket('my-bucket')
```

### Upload & Download

```python
import boto3
from pathlib import Path

s3 = boto3.client('s3')

# Upload from file path
s3.upload_file('local.txt', 'my-bucket', 'remote/key.txt')

# Upload from in-memory bytes
s3.put_object(
    Bucket='my-bucket',
    Key='data/hello.txt',
    Body=b'Hello, S3!',
    ContentType='text/plain',
    Metadata={'author': 'alice', 'version': '1'}
)

# Upload with server-side encryption
s3.put_object(
    Bucket='my-bucket',
    Key='secure/data.json',
    Body=b'{"secret": "value"}',
    ServerSideEncryption='aws:kms',
    SSEKMSKeyId='arn:aws:kms:us-east-1:123:key/...'
)

# Download to file
s3.download_file('my-bucket', 'remote/key.txt', 'local.txt')

# Download to memory
response = s3.get_object(Bucket='my-bucket', Key='data/hello.txt')
content = response['Body'].read()  # bytes
text = content.decode('utf-8')
metadata = response['Metadata']
content_type = response['ContentType']
```

### List objects

```python
def list_all_objects(bucket, prefix=''):
    """Paginate through all objects (handles > 1000 results)."""
    paginator = s3.get_paginator('list_objects_v2')
    pages = paginator.paginate(Bucket=bucket, Prefix=prefix)
    for page in pages:
        for obj in page.get('Contents', []):
            yield obj

for obj in list_all_objects('my-bucket', 'logs/'):
    print(f"{obj['Key']:60s} {obj['Size']:>12,} bytes  {obj['LastModified']}")
```

### Error handling

```python
from botocore.exceptions import ClientError

def safe_get_object(bucket, key):
    try:
        response = s3.get_object(Bucket=bucket, Key=key)
        return response['Body'].read()
    except ClientError as e:
        code = e.response['Error']['Code']
        if code == 'NoSuchKey':
            return None
        elif code == 'NoSuchBucket':
            raise ValueError(f"Bucket {bucket} does not exist")
        elif code == 'AccessDenied':
            raise PermissionError(f"Access denied to s3://{bucket}/{key}")
        else:
            raise  # re-raise unexpected errors

def object_exists(bucket, key):
    try:
        s3.head_object(Bucket=bucket, Key=key)
        return True
    except ClientError as e:
        if e.response['Error']['Code'] == '404':
            return False
        raise
```

### Copy and move

```python
# Server-side copy (no download)
s3.copy_object(
    CopySource={'Bucket': 'src-bucket', 'Key': 'src/key.txt'},
    Bucket='dst-bucket',
    Key='dst/key.txt',
    StorageClass='STANDARD_IA'
)

# "Move" = copy + delete
def move_object(src_bucket, src_key, dst_bucket, dst_key):
    s3.copy_object(
        CopySource={'Bucket': src_bucket, 'Key': src_key},
        Bucket=dst_bucket,
        Key=dst_key
    )
    s3.delete_object(Bucket=src_bucket, Key=src_key)
```

### Bulk delete

```python
def delete_prefix(bucket, prefix):
    """Delete all objects under a prefix."""
    paginator = s3.get_paginator('list_objects_v2')
    for page in paginator.paginate(Bucket=bucket, Prefix=prefix):
        objects = [{'Key': o['Key']} for o in page.get('Contents', [])]
        if objects:
            s3.delete_objects(
                Bucket=bucket,
                Delete={'Objects': objects, 'Quiet': True}
            )
            print(f"Deleted {len(objects)} objects")
```

### Generate pre-signed URL

```python
from botocore.config import Config

s3 = boto3.client(
    's3',
    region_name='us-east-1',
    config=Config(signature_version='s3v4')
)

def get_download_url(bucket, key, expires=3600):
    return s3.generate_presigned_url(
        'get_object',
        Params={'Bucket': bucket, 'Key': key},
        ExpiresIn=expires
    )

def get_upload_url(bucket, key, content_type, expires=900):
    return s3.generate_presigned_url(
        'put_object',
        Params={
            'Bucket': bucket,
            'Key': key,
            'ContentType': content_type
        },
        ExpiresIn=expires
    )
```

### S3 Select — query object contents

```python
# Run SQL against CSV/JSON/Parquet objects — no download needed!
# FileHeaderInfo: 'NONE' → reference columns by index (_1, _2, _3...)
# FileHeaderInfo: 'USE'  → reference columns by header name (e.g. WHERE revenue > '1000')
response = s3.select_object_content(
    Bucket='my-bucket',
    Key='data/sales.csv',
    ExpressionType='SQL',
    Expression="SELECT * FROM S3Object WHERE _5 > '1000'",  # _5 = 5th column (0-indexed from _1)
    InputSerialization={
        'CSV': {
            'FileHeaderInfo': 'NONE',   # no header row; use _N column references
            'RecordDelimiter': '\n',
            'FieldDelimiter': ','
        }
    },
    OutputSerialization={'CSV': {}}
)

for event in response['Payload']:
    if 'Records' in event:
        print(event['Records']['Payload'].decode('utf-8'))
    elif 'Stats' in event:
        stats = event['Stats']['Details']
        print(f"Bytes scanned: {stats['BytesScanned']}")
        print(f"Bytes returned: {stats['BytesReturned']}")
```

---

## 19. Common Errors & Troubleshooting

### 403 Forbidden / AccessDenied

The most common S3 error. Work through this checklist:

1. **IAM policy** — Does the caller's IAM user/role have the required action (e.g. `s3:GetObject`) on the correct ARN?
2. **Bucket policy** — Does a bucket policy `Deny` the action for that principal?
3. **Block Public Access** — Is `RestrictPublicBuckets` or `BlockPublicPolicy` preventing a public-access policy from taking effect?
4. **KMS encryption** — If the object is SSE-KMS encrypted, does the caller have `kms:Decrypt` on the key?
5. **VPC Endpoint policy** — If traffic goes through a VPC Gateway Endpoint, does the endpoint policy allow the action?
6. **Service Control Policy (SCP)** — Check whether an AWS Organizations SCP is blocking the action at the account level.

```bash
# Simulate effective permissions for a role
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789:role/MyRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::my-bucket/my-key
```

### NoSuchKey

The object key does not exist. Common causes:

- **Case sensitivity** — S3 keys are case-sensitive: `Photo.jpg ≠ photo.jpg`
- **Trailing slash** — `images/` and `images` are different keys
- **Race condition** — Object was deleted between list and get; always handle this error in code

### Slow Uploads

- Enable **Transfer Acceleration** — routes uploads through CloudFront edge nodes to AWS backbone
- Use **multipart upload** for files > 100 MB (parallel parts = better throughput)
- Upload from the **same AWS region** as the bucket when possible
- Check client-side network egress — many ISPs throttle upload speeds

### BucketAlreadyExists

Bucket names are **globally unique** across all AWS accounts. If the name is taken, choose a different one. Use a consistent naming pattern: `<company>-<env>-<purpose>` (e.g. `acme-prod-assets`, `acme-dev-logs`).

### Stale / Eventually Consistent Reads

Since December 2020, **S3 provides strong read-after-write consistency** for all operations. If you observe stale reads, the culprit is almost certainly a CDN, proxy cache, or client-side cache — not S3 itself. Check `Cache-Control` headers and CloudFront TTL settings.

### Incomplete Multipart Uploads Accumulating Cost

Abandoned multipart uploads are billed as storage even though no object is visible. Add a lifecycle rule to abort them automatically:

```json
{
  "ID": "abort-incomplete-mpu",
  "Status": "Enabled",
  "Filter": {},
  "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
}
```

### Cross-Region Latency

Requests from a client in one region to a bucket in another region will have higher latency. Mitigations:

- **Cross-Region Replication** — maintain a read replica in the client's region
- **CloudFront** — cache content at 400+ edge locations globally
- **Transfer Acceleration** — optimise large upload paths via AWS backbone

---

## 20. FAQ

### What is Amazon S3?

Amazon S3 (Simple Storage Service) is AWS's scalable object storage service. Files (called *objects*) are stored in containers (called *buckets*) and accessed over HTTPS using a REST API. S3 automatically replicates data across at least three Availability Zones, providing **99.999999999% (11 nines) durability**.

### How much does S3 cost?

S3 pricing has three main components in us-east-1: **storage** ($0.023/GB/month for Standard), **requests** ($0.0004 per 1,000 GET requests), and **data transfer out** ($0.09/GB to the internet). There is no charge for data ingress or for traffic between S3 and other AWS services in the same region. Use the [AWS Pricing Calculator](https://calculator.aws) for a full estimate.

### Is S3 a database?

No. S3 is object storage — not a relational or NoSQL database. You cannot run queries against S3 natively (use Athena for that). For structured data, use RDS, DynamoDB, or Redshift. S3 is best for unstructured or semi-structured data (files, images, JSON, CSV, Parquet).

### Can S3 host a website?

Yes — static sites only. S3 hosts HTML, CSS, JavaScript, and media files. It does not execute server-side code (PHP, Python, Node.js). Combine S3 (static assets) + CloudFront (HTTPS/CDN) + Route 53 (custom domain) for a production-ready static site. See [Section 12](#12-static-website-hosting).

### What is the difference between S3 and a file system?

S3 is a flat key-value store — there are no real directories. `images/2024/photo.jpg` is just a key string with slashes, not a file path. Consequences: no atomic rename (you must copy + delete), no in-place update (upload a new object to replace the old one), no random-write access. These constraints enable massive horizontal scale but make S3 unsuitable as a general-purpose file system.

### What is an S3 bucket policy?

A bucket policy is a JSON access-control document attached to a bucket that specifies who (IAM users, roles, accounts, or the public) can perform which actions (`s3:GetObject`, `s3:PutObject`, etc.) and under what conditions. Bucket policies and IAM identity policies are evaluated together — access requires both to allow and neither to deny. See [Section 7](#7-security--access-control).

### How do I make an S3 object public?

1. Disable Block Public Access on the bucket
2. Attach a bucket policy granting `s3:GetObject` to `"Principal": "*"`

For temporary sharing without making the object permanently public, generate a [pre-signed URL](#11-pre-signed-urls) instead.

### What is S3 Intelligent-Tiering?

Intelligent-Tiering automatically moves objects between Frequent, Infrequent, and Archive tiers based on access patterns — no manual intervention or retrieval fees. A small per-object monitoring fee applies ($0.0025 per 1,000 objects/month). Objects smaller than 128 KB are always billed at the Frequent Access rate. Best choice when access patterns are unknown or unpredictable.

### How do I reduce S3 costs?

1. Move cold data to Standard-IA, Glacier IR, or Deep Archive
2. Set up **Lifecycle Policies** to automate tier transitions and expiration
3. Enable **Intelligent-Tiering** for unpredictable access patterns
4. Enable **S3 Storage Lens** to identify cold and wasted storage
5. Put **CloudFront** in front of S3 — S3-to-CloudFront transfer is free; edge caching cuts origin hits
6. Add a lifecycle rule to abort incomplete multipart uploads

See [Section 16](#16-cost-optimization) for details.

### What is a presigned URL?

A presigned URL is a time-limited, signed URL that grants temporary access to a private S3 object without requiring the recipient to have AWS credentials. You generate it with your IAM credentials via the AWS SDK. The recipient can GET (download) or PUT (upload) directly to S3 using only the URL. Maximum expiry is 7 days with SigV4. See [Section 11](#11-pre-signed-urls).

### Does S3 support versioning?

Yes. When versioning is enabled, S3 retains every version of every object. Deleting an object places a *delete marker* (soft delete) — the object can be restored by removing the marker. Permanently deleting requires specifying the version ID. Versioning protects against accidental deletes and overwrites but increases storage costs. See [Section 8](#8-versioning).

### What AWS certifications cover S3?

S3 is a major topic in the **AWS Certified Solutions Architect – Associate**, **AWS Certified Developer – Associate**, and **AWS Certified SysOps Administrator – Associate** exams. Key areas: storage classes, lifecycle policies, encryption (SSE-S3, SSE-KMS, SSE-C), replication, presigned URLs, and S3 event notifications.

---

## Additional Resources

| Resource | URL |
|---|---|
| S3 User Guide | [docs.aws.amazon.com/s3](https://docs.aws.amazon.com/s3) |
| S3 Pricing | [aws.amazon.com/s3/pricing](https://aws.amazon.com/s3/pricing) |
| S3 FAQs | [aws.amazon.com/s3/faqs](https://aws.amazon.com/s3/faqs) |
| boto3 S3 Docs | [boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html) |
| S3 Best Practices | [docs.aws.amazon.com/AmazonS3/latest/userguide/best-practices.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/best-practices.html) |
| S3 Storage Classes | [aws.amazon.com/s3/storage-classes](https://aws.amazon.com/s3/storage-classes) |
| AWS CLI S3 Reference | [awscli.amazonaws.com/v2/documentation/api/latest/reference/s3](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/index.html) |

---

## Topics

`aws` `amazon-s3` `s3` `object-storage` `cloud-storage` `aws-cli` `boto3` `python`
`aws-tutorial` `aws-guide` `devops` `cloud-computing` `iam` `aws-security`
`aws-certification` `solutions-architect` `serverless` `infrastructure`
`s3-bucket-policy` `s3-lifecycle` `s3-replication` `s3-presigned-url`
`s3-static-website` `s3-event-notifications` `s3-multipart-upload` `s3-versioning`
`aws-s3-best-practices` `aws-s3-pricing` `s3-glacier` `s3-intelligent-tiering`
`s3-vs-ebs` `s3-troubleshooting` `s3-access-denied` `s3-cors`
`aws-developer-associate` `aws-sysops-associate` `aws-solutions-architect`
`cloudfront` `athena` `aws-lambda` `sqs` `sns` `eventbridge`

---

*Diagrams generated as SVGs in the `images/` directory. All CLI examples use AWS CLI v2. Python examples use boto3.*
