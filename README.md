# Azure MySQL Backup & Validation Pipeline

A robust, automated infrastructure pipeline for secure MySQL database backups, featuring multi-stage rotation, AES-256 encryption, and automated integrity validation.

## 🚀 Overview

This repository contains a production-ready Azure DevOps pipeline designed to automate the backup lifecycle of multiple MySQL databases. The solution ensures data safety through encryption and provides peace of mind with an automated "restore-test" validation step that verifies backup integrity before concluding the job.

## 🏗️ Architecture & Flow

The pipeline follows a tiered backup strategy:
1.  **Extract**: Perform a thread-safe `mysqldump`.
2.  **Compress & Encrypt**: Use `gzip` for compression and `openssl` (AES-256-CBC) for encryption.
3.  **Transport**: Securely upload to **Azure Blob Storage** using `AzCopy`.
4.  **Validate**: Download the backup, decrypt, and verify that all tables are present and data is readable.
5.  **Offsite Replication**: Replicate monthly backups to a secondary S3-compatible storage (Infomaniak Swiss Backup) for disaster recovery.

![alt text](azure-mysql-backup-pipeline.drawio.png)

## ✨ Key Features

-   **Automated Rotation**: Handles Daily, Weekly, Monthly, and Yearly backup cycles automatically.
-   **Security First**: All backups are encrypted at rest with AES-256 before leaving the source server.
-   **Automated Integrity Validation**:
    -   Verifies decryption and decompression.
    -   Performs schema-level validation by comparing the dump contents against the live database schema.
    -   Immediate failure alerts if validation fails.
-   **Multi-Cloud Ready**: Integrated with Azure Blob Storage and S3-compatible endpoints for geographic redundancy.
-   **Detailed Reporting**: Logs file sizes and execution duration for audit trails.

## 📂 Project Structure

```text
.
├── pipelines/
│   └── database-backup.yaml    # Main Azure DevOps Pipeline definition
└── README.md                   # Project documentation
```

## ⚙️ Configuration

The pipeline relies on an Azure DevOps Variable Group named `db-backup-secrets` containing:

| Variable | Description |
| :--- | :--- |
| `DB-HOST` | Database server hostname |
| `DB-USER` | MySQL user with dump privileges |
| `DB-PASSWORD` | MySQL password |
| `DB-NAME-PRIMARY` | Name of the primary database |
| `DB-NAME-SECONDARY` | Name of the secondary database |
| `AES-BACKUP-KEY` | Passphrase for OpenSSL encryption |
| `STORAGE-URL` | Azure Blob Storage endpoint |
| `STORAGE-SAS-TOKEN`| SAS Token for authentication |
| `SWISS-ACCESS-KEY` | S3 Access Key for secondary storage |
| `SWISS-SECRET-KEY` | S3 Secret Key for secondary storage |

## 🛠️ Tech Stack

-   **Cloud**: Azure DevOps, Azure Blob Storage
-   **Database**: MySQL
-   **Security**: OpenSSL (AES-256)
-   **Automation**: Bash/Shell Scripting, YAML
-   **Tools**: AzCopy, Rclone, mysqldump