# Securing and Monitoring Resources with AWS



> A comprehensive security implementation project for AnyCompany Financial, securing S3, VPCs, and data at rest while implementing robust monitoring.

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Security](https://img.shields.io/badge/Security-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![VPC](https://img.shields.io/badge/VPC-Network-blue?style=for-the-badge)
![KMS](https://img.shields.io/badge/KMS-Encryption-red?style=for-the-badge)

---

## Table of Contents

- [Project Overview](#project-overview)
- [How I Did It](#how-i-did-it)
- [Phase 1: Securing data in Amazon S3](#phase-1-securing-data-in-amazon-s3)
- [Phase 2: Securing VPCs](#phase-2-securing-vpcs)
- [Phase 3: Securing AWS resources by using AWS KMS](#phase-3-securing-aws-resources-by-using-aws-kms)
- [Phase 4: Monitoring and logging](#phase-4-monitoring-and-logging)
- [Evidence Integrity](#evidence-integrity)
- [File Inventory](#file-inventory)
- [Summary & Next Steps](#summary--next-steps)
- [Appendices](#appendices)

---

## Project Overview

This project simulates a real-world scenario for **AnyCompany Financial**, where I acted as a Cloud Security Specialist. The objective was to secure the company's AWS infrastructure, specifically focusing on protecting Personally Identifiable Information (PII) and ensuring compliance with internal and external security standards.

**Key Objectives:**
-   **Secure S3 Storage:** Implement strict access controls, versioning, and logging for customer data.
-   **Network Security:** Harden Virtual Private Clouds (VPCs) using Security Groups, Network ACLs, and AWS Network Firewall.
-   **Data Encryption:** Implement data-at-rest encryption using AWS KMS for S3 buckets, EBS volumes, and Secrets Manager.
-   **Monitoring & Compliance:** Establish a surveillance system using CloudTrail, CloudWatch, and AWS Config to detect and remediate security incidents.

**AWS Services Used:**
-   **Storage:** Amazon S3
-   **Compute:** Amazon EC2
-   **Networking:** VPC, Internet Gateway, Route Tables, Network ACLs, Security Groups, AWS Network Firewall
-   **Security & Identity:** IAM, AWS KMS, AWS Secrets Manager
-   **Management & Governance:** CloudTrail, CloudWatch, AWS Config, Amazon Athena, Systems Manager



---

## How I Did It

My workflow followed a structured, phased approach to layer security controls across the infrastructure.

1.  **Identity & Access Management:** I started by verifying IAM roles and users (Paulo, Mary, Sofia) to understand the baseline permissions.
2.  **Storage Hardening:** I created S3 buckets and applied restrictive **Bucket Policies** to enforce least privilege. I enabled **Versioning** and **Server Access Logging** to track data changes and access requests.
3.  **Network Defense:** I audited the existing VPC (`LabVPC`) and identified security gaps. I implemented **VPC Flow Logs** to capture traffic data. I then reconfigured **Route Tables** and **Security Groups** to allow only necessary traffic (HTTP/SSH) and blocked unauthorized access using **Network ACLs**.
4.  **Advanced Firewalling:** For the `NetworkFirewallVPC`, I deployed the **AWS Network Firewall**. I defined stateful rule groups to inspect traffic at a granular level, allowing specific protocols while dropping others.
5.  **Encryption Implementation:** I created **Customer Managed Keys (CMKs)** in AWS KMS. I used these keys to encrypt S3 buckets, EC2 root volumes, and secrets in Secrets Manager. I also performed **Envelope Encryption** manually via the CLI to understand the underlying mechanics.
6.  **Monitoring & Remediation:** Finally, I set up **CloudTrail** to log API activity and used **Athena** to query these logs. I configured **CloudWatch Alarms** to alert on suspicious SSH activity and used **AWS Config** to automatically remediate non-compliant S3 buckets.

**Key Commands Used:**

```bash
# Testing connectivity
nc -vz <WebServer-public-IP> 80

# Generating a data key with KMS
aws kms generate-data-key --key-id alias/MyKMSKey --key-spec AES_256

# Encrypting data with OpenSSL
openssl enc -aes-256-cbc -salt -pbkdf2 -in data_unencrypted.txt -out data_encrypted -pass file:data_key_plaintext_encrypted
```

---

<details>
<summary><h2>Phase 1 — Securing data in Amazon S3 (click to expand)</h2></summary>

### Summary of Goals
The goal of this phase was to secure customer PII stored in Amazon S3. This involved creating a dedicated data bucket, restricting access to specific IAM users (Paulo and Sofia) while denying others (Mary), and enabling comprehensive logging and inventory features.

### Tasks Completed
-   [x] Created `data-bucket` and applied a restrictive Bucket Policy.
-   [x] Verified access controls for users Paulo (allowed) and Mary (denied).
-   [x] Enabled S3 Versioning to protect against accidental deletion.
-   [x] Enabled Server Access Logging and S3 Inventory.
-   [x] Used Amazon Athena to query S3 access logs.

### Visual Evidence

**Phase 1 Architecture**
![Phase 1 Overview](Phase%201%20-/Architecture%20Diagrams/phase1overview.png)
*High-level architectural overview of the secured S3 environment.*

**Task 1.1: Bucket Creation & Policy**
![Creating the bucket](Phase%201%20-/Screenshots/Task%201.1%20-%20(1)%20Created%20A%20Bucket.png)
*Created the data bucket for sensitive information.*

![Applying Bucket Policy](Phase%201%20-/Screenshots/Task%201.1%20-%20(2)%20Applied%20the%20Bucket%20Policy.png)
*Applied a bucket policy to restrict access to authorized principals only.*

**Task 1.1: Access Testing**
![Testing Access (Mary)](Phase%201%20-/Screenshots/Task%201.1%20-%20(3)%20Tested%20Access%20using%20Mary's%20account.png)
*Confirmed that user Mary is correctly denied access to the bucket.*

**Task 1.2: Versioning & Logging**
![Enabling Versioning](Phase%201%20-/Screenshots/Task%201.2%20-%20(1)%20Enabled%20versioning%20on%20a%20bucket.png)
*Enabled versioning to keep multiple variants of an object.*

![Enabling Logging](Phase%201%20-/Screenshots/Task%201.2%20-%20(2)%20Enabled%20object-level%20logging%20on%20a%20bucket.png)
*Configured object-level logging to track access requests.*

**Task 1.3: S3 Inventory**
![S3 Inventory](Phase%201%20-/Screenshots/Task%201.3%20-%20Implemented%20the%20S3%20Inventory%20feature%20on%20a%20bucket.png)
*Implemented S3 Inventory for daily reports on bucket objects.*

**Task 1.4: Versioning Confirmation**
![Versioning Confirmation](Phase%201%20-/Screenshots/Task%201.4%20-%20Confirmed%20that%20versioning%20works%20as%20intended.png)
*Verified that uploading a new file creates a new version ID.*

**Task 1.5: Athena Analysis**
![Athena Table Creation](Phase%201%20-/Screenshots/Task%201.5%20-%20(2)%20Created%20an%20Athena%20table%20from%20the%20access%20logs.png)
*Created an Athena table to parse S3 access logs.*

![Athena Query Results](Phase%201%20-/Screenshots/Task%201.5%20-%20(4)%20Query%20Result.png)
*Successfully queried access logs to identify requester activity.*

### Queries & Scripts

**Bucket Policy (`bucketpolicy.json`)**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSpecificPrincipals",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::data-bucket-04a6f154061010994",
        "arn:aws:s3:::data-bucket-04a6f154061010994/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:PrincipalArn": [
            "arn:aws:iam::058264255615:role/voclabs",
            "arn:aws:iam::058264255615:user/paulo",
            "arn:aws:iam::058264255615:user/sofia"
          ]
        }
      }
    },
    {
      "Sid": "DenyAllOthers",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::data-bucket-04a6f154061010994",
        "arn:aws:s3:::data-bucket-04a6f154061010994/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:PrincipalArn": [
            "arn:aws:iam::058264255615:role/voclabs",
            "arn:aws:iam::058264255615:user/paulo",
            "arn:aws:iam::058264255615:user/sofia"
          ]
        }
      }
    }
  ]
}
```

**Customer Data Sample (`customers.csv`)**
```csv
CustomerID,First Name,Last Name,Join Date,Street Address,City,State,Phone
1,Alejandro,Rosalez,12/12/2013,123 Main St.,Any Town,MD,301-555-0158
2,Jane,Doe,10/5/2014,456 State St.,Anywhere,WA,360-555-0163
3,John,Stiles,9/20/2016,1980 8th St.,Nowhere,NY,914-555-0122
4,Li,Juan,6/29/2011,1323 22nd Ave.,Anytown,NY,914-555-0149
```

### Results & Testing
-   **Access Control:** Verified that Paulo could access the bucket while Mary received "Access Denied" errors.
-   **Logging:** Confirmed that actions taken by both users were logged and queryable via Athena.

### Missing Items
-   None.

</details>

---

<details>
<summary><h2>Phase 2 — Securing VPCs (click to expand)</h2></summary>

### Summary of Goals
This phase focused on network security. I remediated an insecure VPC (`LabVPC`) by configuring Flow Logs, Route Tables, Security Groups, and Network ACLs. I then built a secure network architecture from scratch in `NetworkFirewallVPC` using the AWS Network Firewall to inspect and filter traffic.

### Tasks Completed
-   [x] Analyzed `LabVPC` and enabled VPC Flow Logs.
-   [x] Configured Route Tables and Security Groups to allow legitimate HTTP/SSH traffic.
-   [x] Hardened the subnet using Network ACLs.
-   [x] Deployed AWS Network Firewall in `NetworkFirewallVPC`.
-   [x] Configured complex routing to force traffic through the firewall endpoint.
-   [x] Defined stateful firewall rules to allow/deny specific traffic.

### Visual Evidence

**Task 2.1: Lab VPC Overview**
![Lab VPC Map](Phase%202%20-/Screenshots/Task%202.1%20-%20Lab%20VPC%20overview%20.png)
*Initial state of the LabVPC resources.*

![Existing Resources Diagram](Phase%202%20-/Architecture%20Diagrams/task%202.1%20-%20existing%20resources%20diagram%20for%20completing%205%20activities%20of%20phase%202.png)
*Diagram of the pre-existing resources.*

**Task 2.2: VPC Flow Logs**
![VPC Flow Log](Phase%202%20-/Screenshots/Task%202.2%20-%20Created%20a%20VPC%20flow%20log.png)
*Created Flow Logs to monitor traffic.*

![Flow Log Diagram](Phase%202%20-/Architecture%20Diagrams/task%202.2%20-%20Created%20a%20VPC%20Flow%20Log.png)
*Architecture of the Flow Log setup.*

**Task 2.3: Traffic Analysis**
![CloudWatch Logs](Phase%202%20-/Screenshots/Task%202.3%20-%20(3)%20Reviewed%20VPC%20flow%20logs%20in%20CloudWatch%20for%20WebServer%20connection%20failure.png)
*Analyzed rejected traffic logs in CloudWatch.*

**Task 2.4: Routing & Security Groups**
![Route Table Config](Phase%202%20-/Screenshots/Task%202.4%20-%20(1)%20Configured%20route%20table%20settings.png)
*Updated route tables to allow internet access.*

![Security Group Config](Phase%202%20-/Screenshots/Task%202.4%20-%20(2)%20Configure%20security%20group%20settings.png)
*Configured Security Group to allow HTTP (80) and SSH (22).*

![Successful Connection](Phase%202%20-/Screenshots/Task%202.4%20-%20(3)%20the%20connection%20worked%20(Cloud%209).png)
*Verified connectivity via Cloud9.*

**Task 2.5: Network ACLs**
![NACL Config](Phase%202%20-/Screenshots/Task%202.5%20-%20Secured%20the%20WebServerSubnet%20with%20a%20network%20ACL.png)
*Implemented Network ACLs as an additional security layer.*

**Task 2.6 - 2.10: AWS Network Firewall**
![Network Firewall Creation](Phase%202%20-/Screenshots/Task%202.7%20-%20(1)%20Created%20the%20new%20Network%20Firewall.png)
*Deployed the AWS Network Firewall.*

![Firewall Architecture](Phase%202%20-/Architecture%20Diagrams/The%20architecture%20of%20Task%202.7,%202.8%20&%202.9.png)
*Architecture diagram for the Network Firewall implementation.*

![Rule Group Config](Phase%202%20-/Screenshots/Task%202.10%20-%20(1)%20Configured%20the%20stateful%20rule%20group%20with%20the%20name%20NetworkFirewallVPCRuleGroup.png)
*Defined stateful rules to drop port 8080 and pass ports 80, 22, 443.*

![Firewall Testing](Phase%202%20-/Screenshots/Task%202.10%20-%20(3)%20Testing%20the%20firewall%20rules.png)
*Verified that the firewall correctly blocks unauthorized traffic.*

### Results & Testing
-   **LabVPC:** Successfully secured the web server, allowing only legitimate traffic and logging all flows.
-   **NetworkFirewallVPC:** Implemented a robust inspection point. Confirmed that traffic to port 8080 was dropped by the firewall policy, while port 80 traffic was allowed.

### Cost Assessment
![Cost Estimate](Phase%202%20-/Screenshots/Phase%202%20-%20Cost%20Estimate%20(Monthly%20and%20Yearly).png)
*Estimated monthly cost for the Network Firewall implementation.*

### Missing Items
-   None.

</details>

---

<details>
<summary><h2>Phase 3 — Securing AWS resources by using AWS KMS (click to expand)</h2></summary>

### Summary of Goals
The objective was to implement encryption at rest using AWS Key Management Service (KMS). I created a Customer Managed Key (CMK), enabled key rotation, and used it to encrypt S3 data, EC2 EBS volumes, and Secrets Manager secrets. I also performed manual envelope encryption.

### Tasks Completed
-   [x] Created a KMS Customer Managed Key (`MyKMSKey`) with automatic rotation.
-   [x] Updated Key Policy to allow user Sofia access.
-   [x] Encrypted an S3 bucket with the KMS key and verified access restrictions.
-   [x] Launched an EC2 instance with an encrypted root volume.
-   [x] Performed envelope encryption using the AWS CLI and OpenSSL.
-   [x] Encrypted a secret in AWS Secrets Manager.

### Visual Evidence

**Task 3.1: Key Creation**
![KMS Key](Phase%203%20-/Screenshots/Task%203.1%20-%20(1)%20Created%20a%20customer%20managed%20key%20and%20configured%20key%20rotation.png)
*Created a customer managed key with rotation enabled.*

**Task 3.2: Key Policy**
![Key Policy](Phase%203%20-/Screenshots/Task%203.2%20-%20(1)%20Updated%20the%20AWS%20KMS%20key%20policy%20and%20analyzed%20an%20IAM%20policy.png)
*Updated the key policy to grant access to specific users.*

**Task 3.3: S3 Encryption**
![S3 Encryption](Phase%203%20-/Screenshots/Task%203.3%20-%20(1)%20Modified%20the%20encryption%20settings%20on%20the%20data-bucket%20S3%20bucket%20that%20was%20created%20in%20phase%201%20so%20that%20the%20bucket%20uses%20SSE-KMS%20encryption.png)
*Enabled SSE-KMS on the data bucket.*

**Task 3.4: EBS Encryption**
![EBS Encryption](Phase%203%20-/Screenshots/Task%203.4%20-%20(1)%20Used%20AWS%20KMS%20to%20encrypt%20the%20root%20volume%20of%20an%20EC2%20instance.png)
*Verified that the EC2 root volume is encrypted.*

**Task 3.5: Envelope Encryption**
![Encrypting File](Phase%203%20-/Screenshots/Task%203.5%20-%20(2)%20Used%20the%20data%20key%20to%20encrypt%20the%20file%20that%20I%20created.png)
*Manually encrypting a file using a data key generated from KMS.*

![Decrypting File](Phase%203%20-/Screenshots/Task%203.5%20-%20(2)%20Decrypting%20the%20file%20to%20prove%20that%20the%20data%20is%20retrievable.png)
*Successfully decrypting the file to verify data integrity.*

**Task 3.6: Secrets Manager**
![Secrets Manager](Phase%203%20-/Screenshots/Task%203.6%20-%20(1)%20Creatd%20a%20new%20secret%20of%20type%20(Other%20type)%20of%20secret.png)
*Stored a secure secret encrypted with the KMS key.*

### Queries & Scripts

**Loan Data Sample (`loan-data.csv`)**
```csv
date,description,amount,principal,interest
2023-01-14,payment,1000.00,845.52,154.48
2022-12-22,payment,1021.52,742.80,278.72
2022-11-15,payment,1000.00,855.27,144.73
```

### Results & Testing
-   **Access Control:** Confirmed that user Sofia (authorized in Key Policy) could access encrypted S3 objects, while Paulo (not authorized) could not, despite having S3 access permissions.
-   **Data Protection:** Verified that data at rest is encrypted across S3, EBS, and Secrets Manager.

### Missing Items
-   None.

</details>

---

<details>
<summary><h2>Phase 4 — Monitoring and logging (click to expand)</h2></summary>

### Summary of Goals
The final phase focused on observability and automated compliance. I set up CloudTrail to audit S3 API calls, configured CloudWatch Logs and Alarms to detect security incidents (like repeated failed SSH attempts), and used AWS Config to automatically remediate non-compliant resources.

### Tasks Completed
-   [x] Created a CloudTrail trail to log S3 data events.
-   [x] Queried CloudTrail logs using Athena to investigate file uploads.
-   [x] Installed CloudWatch Agent on EC2 to capture OS-level logs (`/var/log/secure`).
-   [x] Created a Metric Filter and CloudWatch Alarm for "Invalid User" SSH attempts.
-   [x] Configured AWS Config to detect S3 buckets without logging and automatically remediate them.

### Visual Evidence

**Task 4.1: CloudTrail & Athena**
![CloudTrail Setup](Phase%204%20-/Screenshots/Task%204.1%20-%20(1)%20Created%20a%20CloudTrail%20trail.png)
*Configured CloudTrail to track S3 data events.*

![Athena Query](Phase%204%20-/Screenshots/Task%204.1%20-%20(2)%20Created%20and%20run%20an%20Athena%20query%20to%20retrieve%20the%20CloudTrail%20event%20log%20data.png)
*Queried CloudTrail logs to find specific `PutObject` events.*

**Task 4.2: CloudWatch Logs**
![CloudWatch Agent](Phase%204%20-/Screenshots/Task%204.2%20-%20(2)%20Start%20ed%20the%20CloudWatch%20agent,%20and%20confirmed%20that%20it%20is%20running.png)
*Verified CloudWatch Agent is running on the instance.*

**Task 4.3: Alarms**
![CloudWatch Alarm](Phase%204%20-/Screenshots/Task%204.3%20-%20(1)%20Created%20a%20CloudWatch%20alarm%20from%20the%20metric%20filter.png)
*Created an alarm to trigger on invalid SSH attempts.*

![Alarm Triggered](Phase%204%20-/Screenshots/Task%204.3%20-%20(3)%20Confirmed%20that%20the%20Invalid%20users%20alarm%20has%20a%20state%20of%20In%20alarm.png)
*Alarm successfully transitioned to ALARM state after simulated attacks.*

**Task 4.4: AWS Config**
![AWS Config Dashboard](Phase%204%20-/Screenshots/Task%204.4%20-%20(2)%20AWS%20Config%20Dashboard.png)
*AWS Config dashboard showing resource compliance status.*

![Remediation](Phase%204%20-/Screenshots/Task%204.4%20-%20(5)%20Invoked%20the%20AWS%20Config%20remediation%20action%20so%20object%20logging%20is%20enabled%20on%20the%20compliance-bucket.png)
*Successfully invoked auto-remediation to enable logging on a non-compliant bucket.*

### Queries & Scripts

**Customer Data Sample (`customer-data.csv`)**
```csv
CustomerID,First Name,Last Name,Join Date,Street Address,City,State,Phone
1,Alejandro,Rosalez,12/12/2013,123 Main St.,Any Town,MD,301-555-0158
2,Jane,Doe,10/5/2014,456 State St.,Anywhere,WA,360-555-0163
3,John,Stiles,9/20/2016,1980 8th St.,Nowhere,NY,914-555-0122
4,Li,Juan,6/29/2011,1323 22nd Ave.,Anytown,NY,914-555-0149
```

### Results & Testing
-   **Incident Response:** Verified that repeated failed SSH logins triggered an email alert via SNS.
-   **Compliance:** Confirmed that AWS Config detected a non-compliant bucket and successfully applied the remediation action to enable logging.

### Missing Items
-   None.

</details>

---

## Evidence Integrity

All artifacts required for the project are present.
-   **Screenshots:** Complete coverage of all 4 phases.
-   **Diagrams:** Architectural diagrams for all major implementations are included.
-   **Data Files:** All CSV and JSON configuration files used in the lab are preserved.

---

## File Inventory

### Phase 1
-   `bucketpolicy.json` - S3 Bucket Policy for access control.
-   `customers.csv` - Sample customer data for testing.
-   `myfile.txt` - Simple text file for upload testing.
-   `Architecture Diagrams/phase1overview.png` - Phase 1 architecture.
-   `Screenshots/` - 11 evidence images.

### Phase 2
-   `Architecture Diagrams/` - 5 diagrams including Flow Logs and Network Firewall.
-   `Screenshots/` - 20 evidence images covering VPC, Routing, and Firewall tasks.

### Phase 3
-   `loan-data.csv` - Sample financial data for encryption testing.
-   `Architecture Diagrams/Phase 3 Completion Architecture.png` - Phase 3 architecture.
-   `Screenshots/` - 9 evidence images covering KMS and Encryption.

### Phase 4
-   `customer-data.csv` - Sample data for CloudTrail logging.
-   `Architecture Diagrams/` - 4 diagrams covering Monitoring and Config.
-   `Screenshots/` - 13 evidence images covering CloudWatch and AWS Config.

---

## Summary & Next Steps

This project successfully demonstrated the implementation of a defense-in-depth strategy on AWS. By layering security controls at the identity, network, and data levels, and wrapping it with comprehensive monitoring, I created a resilient infrastructure capable of protecting sensitive financial data.

**Key Takeaways:**
-   **Least Privilege:** IAM and Bucket Policies are critical for limiting blast radius.
-   **Visibility:** You cannot secure what you cannot see. VPC Flow Logs and CloudTrail are essential.
-   **Automation:** AWS Config and Auto-Remediation reduce operational overhead and human error.

**Future Improvements:**
-   **Infrastructure as Code (IaC):** Migrate the manual setup to Terraform or CloudFormation for reproducibility.
-   **Automated Testing:** Implement automated security checks in a CI/CD pipeline.
-   **SIEM Integration:** Forward logs to a centralized SIEM for advanced threat detection.

---

## Appendices

### Appendix A: Athena Queries
**Querying S3 Access Logs:**
```sql
SELECT requester, operation, key, httpstatus
FROM "default"."bucket_logs"
WHERE requester LIKE 'arn:aws:iam%';
```

**Querying CloudTrail Logs:**
```sql
SELECT eventtime, useridentity.principalid, requestparameters, eventname
FROM cloudtrail_logs
WHERE eventname in ('PutObject') AND requestparameters LIKE '%customer-data.csv%'
LIMIT 10;
```

### Appendix B: CLI Commands
**Netcat Port Scanning:**
```bash
nc -vz <IP_ADDRESS> 80
nc -vz <IP_ADDRESS> 22
```

**KMS Data Key Generation:**
```bash
aws kms generate-data-key --key-id alias/MyKMSKey --key-spec AES_256
```

**OpenSSL Encryption:**
```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in data_unencrypted.txt -out data_encrypted -pass file:data_key_plaintext_encrypted
```

### Appendix C: Final Deliverable Checklist
-   [x] README.md created
-   [x] All phases documented
-   [x] Visual evidence embedded
-   [x] Code snippets included
-   [x] File inventory complete
