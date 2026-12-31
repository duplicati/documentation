# Table of contents

* [Duplicati Documentation](README.md)

## Getting Started

* [Installation](getting-started/installation.md)
* [Set up a backup in the UI](getting-started/set-up-a-backup-in-the-ui.md)
* [Running a backup](getting-started/running-a-backup.md)
* [Restoring files](getting-started/restoring-files.md)

## Platform-specific guides

* [Choosing Duplicati Type](detailed-descriptions/platform-specific-guides/choosing-duplicati-type.md)
* [Using Duplicati with Linux](detailed-descriptions/platform-specific-guides/using-duplicati-with-linux.md)
* [Using Duplicati with MacOS](detailed-descriptions/platform-specific-guides/using-duplicati-with-macos.md)
* [Using Duplicati with Windows](platform-specific-guides/using-duplicati-with-windows/README.md)
  * [Run Duplicati as a Windows Service](platform-specific-guides/using-duplicati-with-windows/run-duplicati-as-a-windows-service.md)
  * [Migrating between user and Windows Service](platform-specific-guides/using-duplicati-with-windows/migrating-between-user-and-windows-service.md)
  * [Hyper-V backup](platform-specific-guides/using-duplicati-with-windows/hyper-v-backup.md)
  * [MSSQL backup](platform-specific-guides/using-duplicati-with-windows/mssql-backup.md)
* [Using Duplicati from Docker](detailed-descriptions/platform-specific-guides/using-duplicati-from-docker.md)

## Configuration & Management

* [Configuring HTTPS](detailed-descriptions/configuration-and-management/configuring-https.md)
* [Import and export backup configurations](detailed-descriptions/configuration-and-management/import-and-export-backup-configurations.md)
* [Migrating Duplicati to a new machine](detailed-descriptions/configuration-and-management/migrating-duplicati-to-a-new-machine.md)
* [Preload settings](detailed-descriptions/configuration-and-management/preload-settings.md)
* [Retention settings](detailed-descriptions/configuration-and-management/retention-settings.md)
* [Multiple backup destinations](detailed-descriptions/configuration-and-management/multiple-backup-destinations.md)
* [Spreading a backup over several destinations](detailed-descriptions/configuration-and-management/spreading-a-backup-over-several-destinations.md)
* [Remote sources](detailed-descriptions/configuration-and-management/remote-sources.md)
* [Sync jobs](detailed-descriptions/configuration-and-management/sync-jobs.md)
* [Scheduling and running backups in order](detailed-descriptions/configuration-and-management/scheduling-and-running-backups-in-order.md)
* [File system watcher](detailed-descriptions/configuration-and-management/file-system-watcher.md)
* [Duplicati Access Password](detailed-descriptions/configuration-and-management/duplicati-access-password.md)
* [User interface settings](detailed-descriptions/configuration-and-management/user-interface-settings.md)
* [Running a self-hosted OAuth Server](detailed-descriptions/configuration-and-management/running-a-self-hosted-oauth-server.md)

## Security & Secrets

* [Using the secret provider](detailed-descriptions/security-and-secrets/using-the-secret-provider/README.md)
  * [Local providers](detailed-descriptions/security-and-secrets/using-the-secret-provider/local-providers.md)
  * [Cloud providers](detailed-descriptions/security-and-secrets/using-the-secret-provider/cloud-providers.md)
  * [Advanced configurations](detailed-descriptions/security-and-secrets/using-the-secret-provider/advanced-configurations.md)
* [Filters in Duplicati](detailed-descriptions/security-and-secrets/filters-in-duplicati.md)
* [Using remote file locking](detailed-descriptions/security-and-secrets/using-remote-file-locking.md)
* [Restoring from a point in time](detailed-descriptions/security-and-secrets/restoring-from-a-point-in-time.md)
* [Telemetry collection](detailed-descriptions/security-and-secrets/telemetry-collection.md)

## Monitoring & Notifications

* [Sending reports](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/README.md)
  * [Monitoring with Duplicati Console](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/monitoring-with-duplicati-console.md)
  * [Sending reports with email](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/sending-reports-with-email.md)
  * [Sending Jabber/XMPP notifications](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/sending-jabber-xmpp-notifications.md)
  * [Sending HTTP notifications](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/sending-http-notifications.md)
  * [Sending Telegram notifications](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/sending-telegram-notifications.md)
  * [Sending live status reports](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/sending-live-status-reports.md)
  * [Sending Prometheus metrics](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/sending-prometheus-metrics.md)
  * [Custom message content](detailed-descriptions/monitoring-and-notifications/sending-reports-via-email/custom-message-content.md)

## Database & Storage

* [The local database](detailed-descriptions/database-and-storage/the-local-database.md)
* [SQLite settings of the local database](detailed-descriptions/database-and-storage/sqlite-settings-of-the-local-database.md)
* [Disk space for the database and temporary files](detailed-descriptions/database-and-storage/disk-space-for-the-database-and-temporary-files.md)
* [The server database](detailed-descriptions/database-and-storage/the-server-database.md)
* [Parity error correction](detailed-descriptions/database-and-storage/parity-error-correction.md)

## Automation & Integration

* [Scripts](detailed-descriptions/automation-and-integration/scripts.md)
* [Microsoft 365 backup and restore](detailed-descriptions/automation-and-integration/office-365-backup-and-restore.md)
* [Microsoft 365 credentials setup](detailed-descriptions/automation-and-integration/microsoft-365-credentials-setup.md)
* [Google Workspace backup and restore](detailed-descriptions/automation-and-integration/google-workspace-backup-and-restore.md)
* [Google Workspace credentials setup](detailed-descriptions/automation-and-integration/google-workspace-credentials-setup.md)
* [PostgreSQL backup and restore](detailed-descriptions/automation-and-integration/postgresql-backup-and-restore.md)
* [Full-disk backup and restore](detailed-descriptions/automation-and-integration/full-disk-backup-and-restore.md)
* [Using Duplicati to backup OpenClaw](detailed-descriptions/automation-and-integration/using-duplicati-to-backup-openclaw.md)
* [Using Duplicati with AI agents (MCP)](detailed-descriptions/automation-and-integration/using-duplicati-with-ai-agents-mcp.md)

## Using tools

* [Encrypting and decrypting files](using-tools/encrypting-and-decrypting-files.md)
* [Using Duplicati from the Command Line](using-tools/using-duplicati-from-the-command-line.md)
* [Recovering from failure](using-tools/recovering-from-failure.md)
* [Disaster recovery](using-tools/disaster-recovery.md)

## Duplicati Console

* [Using the Duplicati Console](duplicati-console/using-the-duplicati-console.md)
* [Connecting to the Duplicati console](duplicati-console/connecting-to-the-duplicati-console.md)
* [The machine list](duplicati-console/the-machine-list.md)
* [Backup configurations](duplicati-console/backup-configurations.md)
  * [Machine variables](duplicati-console/machine-variables.md)
* [Organization management](duplicati-console/organizations-and-sub-organizations.md)
* [Confidential processing](duplicati-console/confidential-processing.md)
* [Single Sign-On (SSO)](duplicati-console/single-sign-on-sso.md)
* [User management in the Duplicati Console](duplicati-console/user-management-in-the-duplicati-console.md)
  * [Inviting users to an organization](duplicati-console/inviting-users-to-an-organization.md)
* [Duplicati Storage](duplicati-console/duplicati-storage.md)
  * [Duplicati Storage configuration](duplicati-console/duplicati-storage-configuration.md)
* [Managed backups](duplicati-console/managed-backups.md)
* [Managed Microsoft 365 backup](duplicati-console/managed-microsoft-365-backup.md)
* [Managed Google Workspace backup](duplicati-console/managed-google-workspace-backup.md)
* [Managed PostgreSQL backup](duplicati-console/managed-postgresql-backup.md)
* [eDiscovery](duplicati-console/ediscovery.md)
* [Backup monitoring](duplicati-console/backup-monitoring.md)
* [Alert cases](duplicati-console/alert-cases.md)
* [Integrations](duplicati-console/integrations.md)
  * [Integration API](duplicati-console/integration-api.md)
  * [PSA ticketing](duplicati-console/psa-ticketing.md)
  * [Webhook payload](duplicati-console/webhook-payload.md)
* [Restore test policies](duplicati-console/restore-test-policies.md)

## Backup destinations

* [Destination overview](backup-destinations/destination-overview.md)
* [Standard based destinations](backup-destinations/standard-based-destinations/README.md)
  * [File Destination](backup-destinations/standard-based-destinations/file-destination.md)
  * [S3-compatible Destination](backup-destinations/standard-based-destinations/s3-compatible-destination.md)
  * [FTP Destination](backup-destinations/standard-based-destinations/ftp-destination.md)
  * [SFTP (SSH) Destination](backup-destinations/standard-based-destinations/sftp-ssh-destination.md)
  * [WebDAV Destination](backup-destinations/standard-based-destinations/webdav-destination.md)
  * [OpenStack Destination](backup-destinations/standard-based-destinations/openstack-destination.md)
  * [Rclone Destination](backup-destinations/standard-based-destinations/rclone-destination.md)
  * [Command Line Tool Destination](backup-destinations/standard-based-destinations/command-line-tool-destination.md)
  * [SMB (aka CIFS) Destination](backup-destinations/standard-based-destinations/cifs-aka-smb-destination.md)
* [Provider specific destinations](backup-destinations/provider-specific-destinations/README.md)
  * [Amazon S3 destination](backup-destinations/provider-specific-destinations/amazon-s3-destination.md)
  * [Backblaze B2 Destination](backup-destinations/provider-specific-destinations/backblaze-b2-destination.md)
  * [Box.com Destination](backup-destinations/provider-specific-destinations/box.com-destination.md)
  * [Rackspace CloudFiles Destination](backup-destinations/provider-specific-destinations/rackspace-cloudfiles-destination.md)
  * [IDrive e2 Destination](backup-destinations/provider-specific-destinations/idrive-e2-destination.md)
  * [Mega.nz Destination](backup-destinations/provider-specific-destinations/mega.nz-destination.md)
  * [Aliyun OSS Destination](backup-destinations/provider-specific-destinations/aliyun-oss-destination.md)
  * [Tencent COS Destination](backup-destinations/provider-specific-destinations/tencent-cos-destination.md)
  * [Jottacloud Destination](backup-destinations/provider-specific-destinations/jottacloud-destination.md)
  * [pCloud Destination](backup-destinations/provider-specific-destinations/pcloud-destination.md)
  * [Azure Blob Storage Destination](backup-destinations/provider-specific-destinations/azure-blob-storage-destination.md)
  * [Google Cloud Storage Destination](backup-destinations/provider-specific-destinations/google-cloud-storage-destination.md)
  * [Microsoft Group Destination](backup-destinations/provider-specific-destinations/microsoft-group-destination.md)
  * [SharePoint Destination](backup-destinations/provider-specific-destinations/sharepoint-v2-graph-api.md)
  * [SharePoint (legacy API)](backup-destinations/provider-specific-destinations/sharepoint-destination.md)
  * [Filen.io](backup-destinations/provider-specific-destinations/filen.io.md)
  * [FileJump](backup-destinations/provider-specific-destinations/filejump.md)
  * [Drime Cloud](backup-destinations/provider-specific-destinations/drime-cloud.md)
  * [Neon Object Storage Destination](backup-destinations/provider-specific-destinations/neon-object-storage-destination.md)
  * [Internxt Drive Destination](backup-destinations/provider-specific-destinations/internxt-drive-destination.md)
  * [Movistar Cloud](backup-destinations/provider-specific-destinations/movistar-cloud-destination.md)
* [File synchronization providers](backup-destinations/file-synchronization-providers/README.md)
  * [Dropbox Destination](backup-destinations/file-synchronization-providers/dropbox-destination.md)
  * [Google Drive Destination](backup-destinations/file-synchronization-providers/googledrive-destination.md)
  * [OneDrive Destination](backup-destinations/file-synchronization-providers/onedrive-destination.md)
  * [OneDrive For Business Destination](backup-destinations/file-synchronization-providers/onedrive-for-business-destination.md)
* [Decentralized providers](backup-destinations/decentralized-providers/README.md)
  * [Sia Destination](backup-destinations/decentralized-providers/sia-destination.md)
  * [Storj Destination](backup-destinations/decentralized-providers/storj-destination.md)
  * [TahoeLAFS destination](backup-destinations/decentralized-providers/tahoelafs-destination.md)

## Duplicati Programs

* [TrayIcon](duplicati-programs/trayicon.md)
* [Server](duplicati-programs/server.md)
* [Agent](duplicati-programs/agent.md)
* [Command Line Interface CLI](duplicati-programs/command-line-interface-cli.md)
* [Service and WindowsService](duplicati-programs/service.md)
* [Command Line Tools](duplicati-programs/command-line-interface-cli-1/README.md)
  * [AutoUpdater](duplicati-programs/command-line-interface-cli-1/autoupdater.md)
  * [BackendTester](duplicati-programs/command-line-interface-cli-1/backendtester.md)
  * [BackendTool](duplicati-programs/command-line-interface-cli-1/backendtool.md)
  * [ConfigureTool](duplicati-programs/command-line-interface-cli-1/configuretool.md)
  * [RecoveryTool](duplicati-programs/command-line-interface-cli-1/recoverytool.md)
  * [SecretTool](duplicati-programs/command-line-interface-cli-1/secrettool.md)
  * [ServerUtil](duplicati-programs/command-line-interface-cli-1/serverutil.md)
  * [SharpAESCrypt](duplicati-programs/command-line-interface-cli-1/sharpaescrypt.md)
  * [Snapshots](duplicati-programs/command-line-interface-cli-1/snapshots.md)
  * [SyncTool](duplicati-programs/command-line-interface-cli-1/synctool.md)
  * [DatabaseTool](duplicati-programs/command-line-interface-cli-1/databasetool.md)
  * [AutoTuneTool](duplicati-programs/command-line-interface-cli-1/autotunetool.md)
  * [SourceTool](duplicati-programs/command-line-interface-cli-1/sourcetool.md)
* [LICENSE](duplicati-programs/license/README.md)
  * [Duplicati Inc & Open Source](duplicati-programs/license/duplicati-inc-and-open-source.md)
  * [License Agreement](duplicati-programs/license/license-agreement.md)
* [OAuth Server](duplicati-programs/oauth-server.md)

***

* [SUPPORT](support.md)

## Installation details

* [Release channels and versions](installation-details/release-channels-and-versions/README.md)
  * [Upgrading and downgrading](installation-details/release-channels-and-versions/upgrading-and-downgrading.md)
  * [Downgrade from 2.1.0.5 to 2.0.8.1](installation-details/release-channels-and-versions/downgrade-from-2.1.0.2-to-2.0.8.1.md)
  * [Downgrade from 2.2 to 2.1.05](installation-details/release-channels-and-versions/downgrade-from-2.2-to-2.1.05.md)
  * [Downgrade from 2.3 to 2.2](installation-details/release-channels-and-versions/downgrade-from-2.3-to-2.2.md)
  * [Downgrade from 2.4 to 2.3](installation-details/release-channels-and-versions/downgrade-from-2.4-to-2.3.md)
* [Package options](installation-details/package-options.md)
* [Developer](installation-details/developer.md)

## Technical Details

* [Architecture Premises](technical-details/architecture-premises.md)
* [Understanding Backup](technical-details/understanding-backup/README.md)
  * [How Backup Works](technical-details/understanding-backup/how-backup-works.md)
  * [Encryption Algorithms](technical-details/understanding-backup/encryption-algorithms.md)
  * [Backup size parameters](technical-details/understanding-backup/backup-size-parameters.md)
* [Understanding Restore](technical-details/understanding-restore/README.md)
  * [How Restore Works](technical-details/understanding-restore/how-restore-works.md)
  * [Disaster Recovery](technical-details/understanding-restore/disaster-recovery.md)
* [Database versions](technical-details/database-versions.md)
* [Server authentication model](technical-details/server-authentication-model.md)
* [Option formats](technical-details/option-formats.md)
