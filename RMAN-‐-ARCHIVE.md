# OCI Database Backups to Object Storage

This guide configures Oracle Cloud Infrastructure (OCI) Object Storage as a target for Oracle Database backups, including wallet and log uploads.

> [!WARNING]
> Do not commit private keys, OCIDs, API-key fingerprints, wallet files, or pre-authenticated request URLs to a Git repository. The examples below use placeholders. Store real secrets in a vault or another approved secret-management system.

## Contents

1. [Create OCI identities and backup compartment](#1-create-oci-identities-and-backup-compartment)
2. [Add an API key](#2-add-an-api-key)
3. [Record API-key configuration](#3-record-api-key-configuration)
4. [Record compartment information](#4-record-compartment-information)
5. [Create buckets](#5-create-buckets)
6. [Create pre-authenticated requests](#6-create-pre-authenticated-requests)
7. [Install the OCI backup module](#7-install-the-oci-backup-module)
8. [Configure each database](#8-configure-each-database)
9. [Optional: add a retention rule](#9-optional-add-a-retention-rule)
10. [Download backup scripts](#10-download-backup-scripts)
11. [Schedule backups](#11-schedule-backups)
12. [Configure wallet and log uploads](#12-configure-wallet-and-log-uploads)
13. [Expected log contents](#13-expected-log-contents)

---

## 1. Create OCI identities and backup compartment

1. Create a group for backup administration, for example `dbbackups-grp`.
2. Create a dedicated backup compartment, for example `dbbackups`.
3. Create a policy, for example `dbbackups-policy`.
4. Create a user for backups, for example `dbbackups`, and add it to the group.

For a tenancy using the `Default` identity domain, grant the group the required permissions:

```text
Allow group 'Default'/'dbbackups-grp' to manage buckets in compartment dbbackups
Allow group 'Default'/'dbbackups-grp' to manage objects in compartment dbbackups
Allow group 'Default'/'dbbackups-grp' to inspect compartments in tenancy
Allow service objectstorage-<region> to manage object-family in compartment dbbackups
```

Replace `<region>` and `dbbackups` with the relevant OCI region and compartment name.

## 2. Add an API key

1. In OCI, open the backup user in its identity domain.
2. Under **Resources**, select **API Keys**.
3. Select **Add API Key**.
4. Either generate a key pair, upload an existing public key, or paste a public key.
5. Select **Add**.

If OCI generates the key pair, download and protect both key files. Keep the private key only on secured administration hosts.

## 3. Record API-key configuration

1. In **API Keys**, open the overflow menu next to the relevant key fingerprint.
2. Select **View Configuration File**.
3. Securely record the key fingerprint and the configuration-file values.

## 4. Record compartment information

1. Open **Identity & Security** > **Compartments**.
2. Locate the backup compartment.
3. Securely record its OCID alongside the API-key configuration.

## 5. Create buckets

Separate buckets are optional, but simplify administration. Typical examples are:

| Purpose | Example bucket |
| --- | --- |
| Central backup logs | `dbbackup_logs` |
| Wallet archives | `dbbackup_wallets` |
| RMAN backup pieces | A database-specific or shared backup bucket |

## 6. Create pre-authenticated requests

Create one object-write pre-authenticated request (PAR) for logs and one for wallet archives.

1. Open the target bucket.
2. Under **Resources**, select **Pre-Authenticated Requests**.
3. Select **Create Pre-Authenticated Request**.
4. Provide a clear name.
5. Set **Access Type** to **Permit Object Writes**.
6. Leave object listing disabled.
7. Set an appropriate expiration date according to your security policy.
8. Copy the generated URL to an approved secret store.

Use placeholders in scripts; never paste the real PAR URL into the Wiki:

```text
LOGS_PAR_URL=<secure-log-upload-url>
WALLETS_PAR_URL=<secure-wallet-upload-url>
```

## 7. Install the OCI backup module

Download the installer and its documentation:

- [Oracle Database Backup Cloud Module downloads](https://www.oracle.com/database/technologies/oracle-cloud-backup-downloads.html)
- [Oracle Database Backup Service documentation](https://www.oracle.com/technetwork/database/features/availability/twp-oracledatabasebackupservice-2183633.pdf)

Then:

1. Unzip the installer.
2. Change to `opc_installer/oci_installer`.
3. Ensure the API private key is available on the database client.
4. Run `oci_install.jar` with values appropriate to the tenancy, user, compartment, and backup bucket.

| Option | Example | Description |
| --- | --- | --- |
| `-host` | `https://objectstorage.<region>.oraclecloud.com` | OCI Object Storage endpoint |
| `-pvtKeyFile` | `/home/oracle/private_key.pem` | Private RSA key associated with the uploaded public key |
| `-pubFingerPrint` | `<api-key-fingerprint>` | Fingerprint from the OCI configuration file |
| `-tOCID` | `<tenancy-ocid>` | Tenancy OCID |
| `-uOCID` | `<user-ocid>` | Backup user OCID |
| `-cOCID` | `<compartment-ocid>` | Backup compartment OCID |
| `-libDir` | `/home/oracle/opc/lib` | Directory for the backup library |
| `-walletDir` | `/home/oracle/opc/wallet` | Directory for the Object Storage credential wallet |
| `-configFile` | `/home/oracle/opc/config/<db_name>.ora` | Backup-module configuration file |
| `-bucket` | `<backup-bucket>` | RMAN backup bucket |
| `-enableArchiving` | `true` | Enables archiving and preserves metadata from archival |
| `-archiveAfterBackup` | `"0 days"` | Time in Standard storage before Archive storage |

Example command shape:

```bash
java -jar oci_install.jar \
  -host "https://objectstorage.<region>.oraclecloud.com" \
  -pvtKeyFile /home/oracle/private_key.pem \
  -pubFingerPrint "<api-key-fingerprint>" \
  -tOCID "<tenancy-ocid>" \
  -uOCID "<user-ocid>" \
  -cOCID "<compartment-ocid>" \
  -libDir /home/oracle/opc/lib \
  -walletDir /home/oracle/opc/wallet \
  -configFile "/home/oracle/opc/config/<db_name>.ora" \
  -bucket "<backup-bucket>" \
  -enableArchiving true \
  -archiveAfterBackup "0 days"
```

## 8. Configure each database

The backup script expects the channel configuration file in the `config` directory, named `${ORACLE_UNQNAME}.ora`.

Example `${ORACLE_UNQNAME}.ora`:

```ini
OPC_HOST=https://objectstorage.<region>.oraclecloud.com/n/<namespace>
OPC_WALLET='LOCATION=file:/home/oracle/archive_backups/wallet CREDENTIAL_ALIAS=alias_oci'
OPC_CONTAINER=<backup-bucket>
OPC_TEMP_CONTAINER=<metadata-bucket>
OPC_COMPARTMENT_ID=<compartment-ocid>
OPC_AUTH_SCHEME=BMC
```

Use a separate `OPC_CONTAINER` per database if isolation is required.

## 9. Optional: add a retention rule

1. In the bucket, select **Retention Rules** under **Resources**.
2. Select **Create Rule**.
3. Name the rule and set its retention period to match the RMAN `KEEP` period.

> [!CAUTION]
> A retention rule can prevent object deletion until it expires. Confirm the required retention and compliance policy before enabling it.

## 10. Download backup scripts

Obtain the approved versions of `rman.sh` and `backup.rman` from your team’s controlled source repository or artifact store. Keep them executable only by the intended operating-system accounts and review them before use.

The scripts should:

1. Detect Base DB or ExaCS.
2. Configure access to the RMAN catalog on Recovery Service.
3. Set log and tag variables.
4. Apply the RMAN `KEEP` period.
5. Archive and upload the wallet.
6. Identify prior unique `KEEP` backups.
7. Remove expired `KEEP` backups where allowed.
8. Create a new archival backup in Object Storage.
9. Add backup-catalog commands to the log.
10. Upload the log to Object Storage.

## 11. Schedule backups

Add an entry to `/etc/crontab` for the `oracle` user. Example: run the archive backup for `bgrenndb` daily at 05:10.

```cron
10 5 * * * oracle /home/oracle/archive_backups/create_archive.sh bgrenndb
```

## 12. Configure wallet and log uploads

Update the upload URLs in `rman.sh` with the secret-store values for the corresponding PARs.

Wallet archive layout:

```text
<bucket>/<db-unique-name>/<YYYYMMDD>/<db-unique-name>_wallet.tar
```

Log archive layout:

```text
<bucket>/<db-unique-name>/<YYYYMMDD>/<db-unique-name>_archive_<start-date>_until_<end-date>.log
```

## 13. Expected log contents

The backup log should include:

- Backup commands executed.
- Restore-preview results used to validate backup pieces.
- A list of obsolete backups.
- Commands required to catalog the backup.

