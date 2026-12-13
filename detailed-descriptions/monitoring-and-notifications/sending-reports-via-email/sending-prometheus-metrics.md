---
description: Describes how to report the results of backups as Prometheus metrics
---

# Sending Prometheus metrics

From canary 2.4.1.104 (2026-12-05) and beta 2.4.2.0, Duplicati can report the result of each run as [Prometheus](https://prometheus.io/) metrics. The metrics can be written to a file for the textfile collector of the node exporter, or pushed to a Pushgateway. The module is always loaded, and does nothing until one of the two targets is set. The options can be set as advanced options on a backup, as global options on the "Settings" page, or on the command line.

## Writing a file for the node exporter

Set `--prometheus-textfile` to the file to write, in the folder that the [textfile collector](https://github.com/prometheus/node_exporter#textfile-collector) of the node exporter reads:

```
--prometheus-textfile=/var/lib/node_exporter/textfile_collector/duplicati-documents.prom
```

The collector only reads files whose name ends with `.prom`. The file is written to a temporary file first and then moved into place, so the collector never reads half of it. Each run replaces the file, so use a different file for each backup.

## Pushing to a Pushgateway

Set `--prometheus-pushgateway-url` to the address of the [Pushgateway](https://github.com/prometheus/pushgateway):

```
--prometheus-pushgateway-url=http://pushgateway:9091
```

The metrics are grouped by job, backup name and operation, and each run replaces the metrics of the earlier run of the same group. The job is `duplicati` unless set with `--prometheus-job`. A user and password in the URL, such as `http://user:pass@pushgateway:9091`, are sent as Basic authentication.

## What is reported

By default, only backups are reported. Use `--prometheus-operations` to report other operations too, as a comma-separated list such as `Backup,Restore`.

All metrics are gauges with the labels `backup` (the name of the backup, as set with `--backup-name`) and `operation`:

* For every run:
  * `duplicati_last_run_result`, with the label `result` set to `success`, `warning`, `error`, `fatal` or `unknown`
  * `duplicati_last_run_start_timestamp_seconds`, `duplicati_last_run_end_timestamp_seconds` and `duplicati_last_run_duration_seconds`
  * `duplicati_last_run_warnings`, `duplicati_last_run_errors` and `duplicati_last_run_interrupted`
* For a backup:
  * `duplicati_backup_examined_files` and `duplicati_backup_examined_bytes`
  * `duplicati_backup_added_files` and `duplicati_backup_added_bytes`
  * `duplicati_backup_modified_files` and `duplicati_backup_modified_bytes`
  * `duplicati_backup_deleted_files`, `duplicati_backup_files_with_error` and `duplicati_backup_partial`
* For the destination:
  * `duplicati_backend_uploaded_bytes`, `duplicati_backend_downloaded_bytes`, `duplicati_backend_uploaded_files`, `duplicati_backend_downloaded_files` and `duplicati_backend_deleted_files`
  * `duplicati_backend_retry_attempts`
  * `duplicati_backend_known_files`, `duplicati_backend_known_bytes` and `duplicati_backend_versions`
  * `duplicati_backend_quota_total_bytes` and `duplicati_backend_quota_free_bytes`, when the destination reports its quota

If the metrics cannot be written or pushed, a warning is logged, and the result of the run is not changed.
