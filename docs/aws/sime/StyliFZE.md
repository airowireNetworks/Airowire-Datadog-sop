<div style="display:flex; justify-content:space-between; align-items:center; width:100%; margin-bottom:25px;">
  <img src="/images/airowire-logo.png" width="220">
  <img src="/images/datadog.png" width="130">
</div>

 
# Datadog Database Monitoring – Implementation Guide

**Prepared For:** Landmark  
**Prepared By:** Airowire Networks Pvt. Ltd.  
**Document Type:** Technical Implementation Guide  
**Scope:** Google Cloud SQL – MySQL, Google Cloud SQL – PostgreSQL, and MongoDB Atlas  
**Status:** Implementation template – validate environment-specific values before production deployment.

---

## 1. Purpose

This document provides step-by-step instructions for onboarding Landmark's databases into Datadog Database Monitoring (DBM).

It covers:

- Database prerequisites and permissions.
- Network connectivity requirements.
- Datadog Agent installation and configuration.
- Required YAML configuration files.
- Database monitoring validation.
- Initial dashboards and monitors.
- Security and implementation handover.

The Datadog Agent connects to each database using a dedicated monitoring account and collects database performance telemetry.

## 2. Scope

| Database platform | Datadog integration | Default port |
|---|---|---:|
| Google Cloud SQL – MySQL | MySQL DBM Agent integration | 3306 |
| Google Cloud SQL – PostgreSQL | PostgreSQL DBM Agent integration | 5432 |
| MongoDB Atlas – Replica Set | MongoDB DBM Agent integration | 27017 (confirm actual node ports) |

**Note:** Google Cloud integration and MongoDB Atlas cloud integration are separate complementary integrations. They provide cloud-level metrics and metadata in addition to database-level DBM telemetry.

## 3. Architecture Overview

```text
Google Cloud SQL – MySQL
          |
          |
Google Cloud SQL – PostgreSQL
          |
          |       Approved Network Connectivity
          |                  |
          +------------------+
                             |
                             v
                      Datadog Agent
                             |
                             v
                    Landmark Datadog Org
                             |
                 +-----------+-----------+
                 |           |           |
                 v           v           v
              Database    Dashboards   Monitors
              Monitoring
                             |
                             v
                       Alerting
```

The Datadog Agent runs on an approved Linux VM, Docker host, or Kubernetes deployment that can reach the database endpoints.

The Agent does not need to be installed inside the managed database service.

## 4. Roles and Responsibilities

| Activity | Landmark | Airowire |
|---|---|---|
| Provide database endpoints and versions | Responsible | Support |
| Provide GCP project and Cloud SQL instance details | Responsible | Support |
| Provide MongoDB Atlas cluster details | Responsible | Support |
| Approve firewall rules and network access | Responsible | Provide required ports and Agent source details |
| Create dedicated database monitoring users | Responsible / Database Owner | Provide required SQL and permission instructions |
| Approve database parameter changes | Responsible | Provide technical guidance |
| Provide or approve Datadog Agent host/runtime | Responsible | Advise on deployment |
| Configure Datadog Agent and YAML files | Review / Approve | Responsible |
| Configure dashboards and monitors | Review | Responsible |
| Validate monitoring data | Participate | Responsible |
| Review implementation and handover | Responsible | Responsible |

## 5. Prerequisites and Information Required

Landmark should provide the following information before implementation.

| Required information | MySQL | PostgreSQL | MongoDB Atlas |
|---|:---:|:---:|:---:|
| Environment | Yes | Yes | Yes |
| Database endpoint | Yes | Yes | Yes |
| Database port | Yes | Yes | Yes |
| Database version | Yes | Yes | Yes |
| GCP project ID | Yes | Yes | N/A |
| Cloud SQL instance ID | Yes | Yes | N/A |
| Atlas project and cluster name | N/A | N/A | Yes |
| Monitoring username | Yes | Yes | Yes |
| Password secret reference | Yes | Yes | Yes |
| Agent host/runtime | Yes | Yes | Yes |
| Approved network access | Yes | Yes | Yes |

### 5.1 Datadog Agent Requirements

- Use a supported Datadog Agent version.
- Cloud SQL MySQL and PostgreSQL DBM require Agent 7.36.1 or later.
- MongoDB Atlas DBM requires Agent 7.58.0 or later.
- MongoDB query metrics have additional version requirements described in Section 8.
- Ensure the Agent can resolve and connect to each database endpoint.
- Allow outbound HTTPS connectivity over TCP 443 to the configured Datadog site.
- Allow database connectivity from the Agent to the required database ports.
- Configure credentials using an approved secret-management mechanism.
- Do not store production passwords in this document or source control.

### 5.2 Google Cloud SQL Requirements

**MySQL:**
- Minimum 16 GB RAM on the SQL instance for DBM.
- Configure the required Performance Schema database flags.
- Provide direct network connectivity from the Agent to the database host.

**PostgreSQL:**
- Configure `track_activity_query_size`.
- Enable `pg_stat_statements`.
- Create the required Datadog monitoring user, schema, and functions.

### 5.3 MongoDB Atlas Requirements

- MongoDB Atlas DBM requires M10 or higher.
- M0, M2, M5 shared clusters and Atlas Serverless are not supported for this DBM setup.
- Add the Datadog Agent's egress IP to Atlas Network Access.
- Obtain individual MongoDB node hostnames and ports.
- Configure all replica-set members, including the arbiter if present.
- For sharded clusters, configure the `mongos` routers and shard members separately.

## 6. Google Cloud SQL – MySQL Onboarding

### 6.1 Confirm Prerequisites

1. Confirm the MySQL version and Cloud SQL instance name.
2. Confirm the instance has at least 16 GB RAM.
3. Provide the database endpoint and port.
4. Provide the GCP project ID and Cloud SQL instance ID.
5. Approve network connectivity from the Datadog Agent host to TCP 3306.
6. Create a dedicated Datadog monitoring user.
7. Store the monitoring password securely.

### 6.2 Configure MySQL Database Flags

For MySQL 5.7 and later, configure the following Cloud SQL database flags:

| Database flag | Required value |
|---|---|
| `performance_schema` | `on` |
| `max_digest_length` | `4096` |
| `performance_schema_max_digest_length` | `4096` |
| `performance_schema_max_sql_text_length` | `4096` |

For MySQL 5.6, `performance_schema_max_sql_text_length` is not included in Datadog's documented flag list. Confirm the exact flags for the installed version.

Restart the Cloud SQL instance after applying the required flags.

**Important:** Perform database flag changes and restarts through Landmark's approved change-management process.

### 6.3 Create the MySQL Monitoring User

Connect to the Cloud SQL MySQL instance using an administrator account.

Run the following SQL commands:

```sql
CREATE USER datadog@'%' IDENTIFIED BY '<UNIQUE_PASSWORD>';

ALTER USER datadog@'%'
WITH MAX_USER_CONNECTIONS 5;

GRANT REPLICATION CLIENT ON *.* TO datadog@'%';

GRANT PROCESS ON *.* TO datadog@'%';

GRANT SELECT ON performance_schema.* TO datadog@'%';

CREATE SCHEMA IF NOT EXISTS datadog;

GRANT EXECUTE ON datadog.* TO datadog@'%';
```

Datadog recommends granting the `REFERENCES` privilege so the Agent can see table metadata without reading table contents.

```sql
GRANT REFERENCES ON *.* TO datadog@'%';
```

Restrict the account's allowed source host instead of `%` wherever the network design permits.

### 6.4 Create the Explain Plan Procedure

Create the following procedure in the `datadog` schema:

```sql
DELIMITER $$

CREATE PROCEDURE datadog.explain_statement(IN query TEXT)
    SQL SECURITY DEFINER
BEGIN
    SET @explain := CONCAT('EXPLAIN FORMAT=json ', query);
    PREPARE stmt FROM @explain;
    EXECUTE stmt;
    DEALLOCATE PREPARE stmt;
END $$

DELIMITER ;
```

For explain-plan collection, create the same procedure in every application schema that Landmark wants to monitor.

Replace `<YOUR_SCHEMA>` with the actual schema name.

```sql
DELIMITER $$

CREATE PROCEDURE <YOUR_SCHEMA>.explain_statement(IN query TEXT)
    SQL SECURITY DEFINER
BEGIN
    SET @explain := CONCAT('EXPLAIN FORMAT=json ', query);
    PREPARE stmt FROM @explain;
    EXECUTE stmt;
    DEALLOCATE PREPARE stmt;
END $$

DELIMITER ;

GRANT EXECUTE ON PROCEDURE
<YOUR_SCHEMA>.explain_statement TO datadog@'%';
```

### 6.5 Optional MySQL Index Metrics Permission

If Landmark wants to collect index metrics, grant:

```sql
GRANT SELECT ON mysql.innodb_index_stats
TO datadog@'%';
```

### 6.6 Optional Runtime Setup Procedure

Datadog recommends this procedure to allow the Agent to enable the relevant Performance Schema consumers at runtime.

Review and approve before applying:

```sql
DELIMITER $$

CREATE PROCEDURE datadog.enable_events_statements_consumers()
    SQL SECURITY DEFINER
BEGIN
    UPDATE performance_schema.setup_consumers
    SET enabled='YES'
    WHERE name LIKE 'events_statements_%';

    UPDATE performance_schema.setup_consumers
    SET enabled='YES'
    WHERE name = 'events_waits_current';
END $$

DELIMITER ;

GRANT EXECUTE ON PROCEDURE
datadog.enable_events_statements_consumers
TO datadog@'%';
```

### 6.7 Verify MySQL User Access

Run from the Datadog Agent host or an approved test host:

```bash
mysql -h '<MYSQL_HOST>' \
  -P 3306 \
  -u datadog \
  -p \
  -e "SHOW STATUS" | grep Uptime
```

The command should connect successfully and return the MySQL server uptime.

### 6.8 Create MySQL Datadog Agent YAML File

**File location:**

`/etc/datadog-agent/conf.d/mysql.d/conf.yaml`

Create the directory if it does not already exist.

**YAML configuration:**

```yaml
init_config:

instances:
  - dbm: true
    host: '<CLOUD_SQL_MYSQL_INSTANCE_ADDRESS>'
    port: 3306
    username: datadog
    password: 'ENC[landmark_mysql_dbm_password]'

    gcp:
      project_id: '<GCP_PROJECT_ID>'
      instance_id: '<CLOUD_SQL_MYSQL_INSTANCE_ID>'

    tags:
      - 'env:<ENVIRONMENT>'
      - 'service:landmark-mysql'
      - 'team:landmark'
```

Replace the placeholders with the actual Landmark values.

Configure the Agent secret named `landmark_mysql_dbm_password` before using this YAML file.

The `gcp` section provides Cloud SQL metadata for correlation with the separate Google Cloud integration. It does not replace the Google Cloud integration.

## 7. Google Cloud SQL – PostgreSQL Onboarding

### 7.1 Confirm Prerequisites

1. Confirm the PostgreSQL version and Cloud SQL instance name.
2. Provide the database endpoint and port.
3. Provide the GCP project ID and Cloud SQL instance ID.
4. Approve network connectivity from the Agent host to TCP 5432.
5. Create the dedicated Datadog monitoring user.
6. Store the password securely.

### 7.2 Configure PostgreSQL Database Flags

Configure the required parameter:

| Parameter | Value | Requirement |
|---|---|---|
| `track_activity_query_size` | `4096` | Required |
| `pg_stat_statements.track` | `all` | Optional |
| `pg_stat_statements.max` | `10000` | Optional |
| `pg_stat_statements.track_utility` | `off` | Optional |
| `track_io_timing` | `on` | Optional |

Restart the Cloud SQL instance if required for the database parameter changes.

### 7.3 Create the PostgreSQL Monitoring User

Connect to the primary/writer database using an administrator account.

Create the monitoring user:

```sql
CREATE USER datadog WITH PASSWORD '<UNIQUE_PASSWORD>';
```

Create the required schema, grant permissions, and enable the extension in every database that Landmark wants monitored:

```sql
CREATE SCHEMA datadog;

GRANT USAGE ON SCHEMA datadog TO datadog;

GRANT USAGE ON SCHEMA public TO datadog;

GRANT pg_monitor TO datadog;

CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

**Note:** The `pg_stat_statements` extension must be enabled in each applicable database. The required database flags must also be configured.

### 7.4 Create the Explain Plan Function

Create the following function in every database that Landmark wants monitored:

```sql
CREATE OR REPLACE FUNCTION datadog.explain_statement(
   l_query TEXT,
   OUT explain JSON
)
RETURNS SETOF JSON AS
$$
DECLARE
   curs REFCURSOR;
   plan JSON;

BEGIN
   SET TRANSACTION READ ONLY;
   OPEN curs FOR EXECUTE
      pg_catalog.concat('EXPLAIN (FORMAT JSON) ', l_query);
   FETCH curs INTO plan;
   CLOSE curs;
   RETURN QUERY SELECT plan;
END;
$$
LANGUAGE 'plpgsql'
RETURNS NULL ON NULL INPUT
SECURITY DEFINER;
```

### 7.5 Optional Column Statistics Function

If Landmark wants column-level table statistics, create the following function in each monitored database:

```sql
CREATE OR REPLACE FUNCTION datadog.column_statistics()
RETURNS TABLE (
    schemaname name,
    tablename name,
    attname name,
    n_distinct real,
    avg_width integer,
    null_frac real,
    inherited boolean,
    correlation real,
    most_common_freqs real[]
) AS
$$
SELECT
    schemaname,
    tablename,
    attname,
    n_distinct,
    avg_width,
    null_frac,
    inherited,
    correlation,
    most_common_freqs
FROM pg_catalog.pg_stats
WHERE schemaname NOT IN ('pg_catalog', 'information_schema');
$$
LANGUAGE sql
SECURITY DEFINER
SET search_path = pg_catalog, pg_temp;
```

Enable this feature in the Agent configuration only after creating the function:

```yaml
collect_column_statistics:
  enabled: true
```

This option is not enabled in the baseline PostgreSQL YAML below.

### 7.6 Verify PostgreSQL User Access

Run the following commands from the Agent host or an approved test host:

```bash
psql -h '<POSTGRES_HOST>' \
  -p 5432 \
  -U datadog \
  -d postgres \
  -c "SELECT * FROM pg_stat_database LIMIT 1;"

psql -h '<POSTGRES_HOST>' \
  -p 5432 \
  -U datadog \
  -d postgres \
  -c "SELECT * FROM pg_stat_activity LIMIT 1;"

psql -h '<POSTGRES_HOST>' \
  -p 5432 \
  -U datadog \
  -d postgres \
  -c "SELECT * FROM pg_stat_statements LIMIT 1;"
```

All three commands should execute successfully.

### 7.7 Create PostgreSQL Datadog Agent YAML File

**File location:**

`/etc/datadog-agent/conf.d/postgres.d/conf.yaml`

**YAML configuration:**

```yaml
init_config:

instances:
  - dbm: true
    host: '<CLOUD_SQL_POSTGRES_INSTANCE_ADDRESS>'
    port: 5432
    username: datadog
    password: 'ENC[landmark_postgres_dbm_password]'

    gcp:
      project_id: '<GCP_PROJECT_ID>'
      instance_id: '<CLOUD_SQL_POSTGRES_INSTANCE_ID>'

    tags:
      - 'env:<ENVIRONMENT>'
      - 'service:landmark-postgresql'
      - 'team:landmark'
```

Replace the placeholders with Landmark's actual values.

Configure the Agent secret named `landmark_postgres_dbm_password` before using the YAML file.

Use the default `postgres` database unless a different database is needed for custom queries.

## 8. MongoDB Atlas Onboarding

### 8.1 Confirm Prerequisites

1. Confirm the MongoDB Atlas project and cluster name.
2. Confirm the MongoDB version and cluster tier.
3. Verify that the cluster is M10 or higher.
4. Create a dedicated monitoring role.
5. Create a dedicated monitoring user.
6. Add the Datadog Agent's egress IP to Atlas Network Access.
7. Obtain individual node hostnames and ports.
8. Store the monitoring password securely.

### 8.2 Create the MongoDB Monitoring Role

In the MongoDB Atlas console:

1. Open **Security → Database Access**.
2. Open **Custom Roles**.
3. Select **Add New Custom Role**.
4. Create a role named `datadog`.
5. Add the following permissions:

| Database | Role / Permission |
|---|---|
| `admin` | `read` |
| `admin` | `clusterMonitor` |
| `local` | `read` |
| Application databases | `read` |
| `config` | `read` (sharded clusters only) |

Use `readAnyDatabase` instead of individual application database permissions only if Landmark approves monitoring all databases.

Save the custom role.

### 8.3 Create the MongoDB Monitoring User

1. Open **Security → Database Access**.
2. Select **Add New Database User**.
3. Select Password authentication.
4. Create a dedicated user named `datadog`.
5. Assign the custom monitoring role created above.
6. Save the user.
7. Store the password securely.

### 8.4 Configure MongoDB Atlas Network Access

1. Open **Security → Network Access**.
2. Select **Add IP Address**.
3. Add the Datadog Agent host's outbound public IP address.
4. Provide a description such as `Datadog Agent Monitoring`.
5. Save the entry.

Do not use `0.0.0.0/0` as a permanent production allowlist rule.

### 8.5 Obtain Individual MongoDB Node Hostnames

Applications usually connect using an Atlas SRV connection string.

For DBM, the Datadog Agent must connect to individual MongoDB members.

On Linux, run:

```bash
dig +short SRV _mongodb._tcp.<ATLAS_SRV_HOSTNAME>
```

On Windows, run:

```powershell
nslookup -type=SRV _mongodb._tcp.<ATLAS_SRV_HOSTNAME>
```

Example output:

```text
0 0 27017 cluster-00-00.example.mongodb.net.
0 0 27017 cluster-00-01.example.mongodb.net.
0 0 27017 cluster-00-02.example.mongodb.net.
```

Use the actual returned hostnames and ports in the Agent configuration.

### 8.6 Create MongoDB Atlas Datadog Agent YAML File

**File location:**

`/etc/datadog-agent/conf.d/mongo.d/conf.yaml`

The following example is for a three-member replica set.

Replace the sample hosts with all actual members, including the arbiter if present.

```yaml
init_config:

instances:
  - hosts:
      - '<ATLAS_NODE_1_HOST>:<ATLAS_NODE_1_PORT>'

    username: datadog
    password: 'ENC[landmark_mongodb_dbm_password]'

    options:
      authSource: admin

    tls: true
    dbm: true

    cluster_name: '<ATLAS_CLUSTER_NAME>'
    reported_database_hostname: '<ATLAS_NODE_1_HOST>'

    additional_metrics:
      - metrics.commands
      - tcmalloc
      - top
      - collection

    database_autodiscovery:
      enabled: true

    tags:
      - 'env:<ENVIRONMENT>'
      - 'service:landmark-mongodb'
      - 'team:landmark'

  - hosts:
      - '<ATLAS_NODE_2_HOST>:<ATLAS_NODE_2_PORT>'

    username: datadog
    password: 'ENC[landmark_mongodb_dbm_password]'

    options:
      authSource: admin

    tls: true
    dbm: true

    cluster_name: '<ATLAS_CLUSTER_NAME>'
    reported_database_hostname: '<ATLAS_NODE_2_HOST>'

    additional_metrics:
      - metrics.commands
      - tcmalloc
      - top
      - collection

    database_autodiscovery:
      enabled: true

    tags:
      - 'env:<ENVIRONMENT>'
      - 'service:landmark-mongodb'
      - 'team:landmark'

  - hosts:
      - '<ATLAS_NODE_3_HOST>:<ATLAS_NODE_3_PORT>'

    username: datadog
    password: 'ENC[landmark_mongodb_dbm_password]'

    options:
      authSource: admin

    tls: true
    dbm: true

    cluster_name: '<ATLAS_CLUSTER_NAME>'
    reported_database_hostname: '<ATLAS_NODE_3_HOST>'

    additional_metrics:
      - metrics.commands
      - tcmalloc
      - top
      - collection

    database_autodiscovery:
      enabled: true

    tags:
      - 'env:<ENVIRONMENT>'
      - 'service:landmark-mongodb'
      - 'team:landmark'
```

**Important:**

- Add one instance configuration for every actual replica-set member.
- Include the arbiter if the replica set has one.
- Use the actual node hostname and port.
- Do not configure only the application SRV connection string.
- The example intentionally does not enable `collections_indexes_stats`. Datadog requires a `collections` list when this option is enabled.

### 8.7 MongoDB Query Metrics – Optional

MongoDB query metrics have additional compatibility requirements:

| Requirement | Version |
|---|---|
| Minimum Agent version for query metrics | 7.78.0 |
| Minimum MongoDB version for query metrics | 7.0 |
| MongoDB 9.0 | Agent 7.85.0 or later |

If Landmark's versions are compatible and the feature is approved, add this under the relevant MongoDB instance:

```yaml
query_metrics:
  enabled: true
```

Do not enable this option until compatibility and required permissions have been confirmed.

## 9. Datadog Agent Deployment

### 9.1 Linux Agent Deployment

For a standard Linux installation, use the following configuration paths:

| Database | Configuration file |
|---|---|
| MySQL | `/etc/datadog-agent/conf.d/mysql.d/conf.yaml` |
| PostgreSQL | `/etc/datadog-agent/conf.d/postgres.d/conf.yaml` |
| MongoDB | `/etc/datadog-agent/conf.d/mongo.d/conf.yaml` |

Create the required directories if they do not exist.

Example:

```bash
sudo mkdir -p /etc/datadog-agent/conf.d/mysql.d
sudo mkdir -p /etc/datadog-agent/conf.d/postgres.d
sudo mkdir -p /etc/datadog-agent/conf.d/mongo.d
```

Create the relevant `conf.yaml` files and apply the appropriate permissions.

### 9.2 Kubernetes Deployment Using Datadog Helm

If the Datadog Agent runs in Kubernetes, configure the integrations as Cluster Checks.

The Cluster Agent manages the cluster-check configurations and dispatches them to Agents or Cluster Check Runners.

The following is an illustrative Helm values fragment for MySQL:

```yaml
datadog:
  clusterChecks:
    enabled: true

clusterAgent:
  enabled: true

  confd:
    mysql.yaml: |-
      cluster_check: true

      init_config:

      instances:
        - dbm: true
          host: '<CLOUD_SQL_MYSQL_INSTANCE_ADDRESS>'
          port: 3306
          username: datadog
          password: 'ENC[landmark_mysql_dbm_password]'

          gcp:
            project_id: '<GCP_PROJECT_ID>'
            instance_id: '<CLOUD_SQL_MYSQL_INSTANCE_ID>'

          tags:
            - 'env:<ENVIRONMENT>'
            - 'service:landmark-mysql'
            - 'team:landmark'

clusterChecksRunner:
  enabled: true
```

For PostgreSQL, use the `postgres.yaml` configuration key and PostgreSQL database settings.

For MongoDB, use the `mongo.yaml` configuration key and the MongoDB instance configuration from Section 8. Include `cluster_check: true` at the top of the configuration.

**Kubernetes deployment notes:**

- Merge these values into Landmark's existing Datadog Helm values file.
- Do not replace the existing production configuration.
- Confirm the Cluster Agent is enabled.
- Confirm `datadog.clusterChecks.enabled` is enabled.
- Confirm the Cluster Checks Runner deployment and scheduling are configured.
- Configure secret access for the Cluster Agent and the Agent components that execute the checks.
- Validate the chart version and secret mounting approach before applying the changes.

The Cluster Checks Runner is an optional dedicated execution deployment; if it is not used, the Cluster Agent can dispatch checks to node-based Agents.

## 10. Datadog Agent Secret Management

Do not store production passwords in plaintext inside YAML files.

Datadog supports secret references using:

```yaml
password: 'ENC[landmark_mysql_dbm_password]'
```

The Agent must have a supported secrets backend configured before it can resolve these references.

Supported options include:

- AWS Secrets Manager
- Azure Key Vault
- Google Cloud Secret Manager
- HashiCorp Vault
- Kubernetes Secrets
- File-based secret backends

The secret names used in this guide are examples. Landmark and Airowire must configure the actual backend and secret identifiers.

Official documentation:

https://docs.datadoghq.com/agent/configuration/secrets-management/

## 11. Restart and Validate the Datadog Agent

### 11.1 Linux Agent Validation

After creating the YAML files and configuring secrets, restart the Agent:

```bash
sudo systemctl restart datadog-agent
```

Check the Agent status:

```bash
sudo datadog-agent status
```

Run the relevant integration checks:

```bash
sudo datadog-agent check mysql
sudo datadog-agent check postgres
sudo datadog-agent check mongo
```

Run only the checks for integrations configured on that Agent.

### 11.2 Kubernetes Validation

For Kubernetes deployments:

1. Apply the reviewed Helm values through Landmark's approved deployment process.
2. Verify the Datadog Cluster Agent is running.
3. Verify the Cluster Checks Runner if deployed.
4. Verify that the cluster-check configuration is registered and dispatched.
5. Review Agent logs and Datadog status for integration errors.
6. Confirm the database telemetry is visible in Datadog.

Do not use host-level `systemctl` commands to restart a Kubernetes Agent deployment.

### 11.3 Validation Checklist

- [ ] Database endpoint is reachable.
- [ ] DNS resolution works from the Agent host.
- [ ] Database port connectivity is successful.
- [ ] Monitoring user authentication succeeds.
- [ ] Required database flags are configured.
- [ ] Required database extensions are enabled.
- [ ] Required monitoring permissions are granted.
- [ ] Agent secret references resolve successfully.
- [ ] Agent integration checks complete without errors.
- [ ] Database appears in Datadog Database Monitoring.
- [ ] Query metrics and database metrics are visible where supported.
- [ ] Environment, service, and team tags are present.
- [ ] Landmark reviews and confirms monitoring coverage.

## 12. Initial Dashboards and Monitors

After successful onboarding, Airowire can configure an initial dashboard and agreed alert monitors.

Suggested dashboard areas:

- Database connectivity and availability
- CPU and memory utilization
- Storage utilization
- Active database connections
- Connection utilization
- Query throughput
- Query latency
- Slow or high-cost queries
- Lock waits and deadlocks, where supported
- Replication health and lag, where supported
- Database errors and resource saturation

Suggested monitor candidates:

| Monitor | Purpose |
|---|---|
| Database connectivity | Detect database connection failures |
| High CPU utilization | Identify resource saturation |
| High memory utilization | Identify memory pressure |
| Storage capacity | Identify storage exhaustion risk |
| Connection utilization | Identify connection exhaustion risk |
| Query latency | Detect performance degradation |
| Replication lag | Detect replication delays where applicable |

Thresholds should be agreed with Landmark based on workload patterns and service expectations.

## 13. Troubleshooting

| Issue | Recommended checks |
|---|---|
| Connection timeout | Verify routing, firewall rules, DNS, source IP allowlists, and database ports. |
| Authentication failure | Verify monitoring username, password secret, and authentication database. |
| Permission denied | Compare database grants and roles against the official Datadog setup guide. |
| Integration configuration error | Check YAML indentation, file path, integration name, and Agent logs. |
| Database not visible in DBM | Verify `dbm: true`, supported versions, Agent status, and Datadog organization/site. |
| MySQL query data missing | Verify Performance Schema flags, permissions, and explain-plan procedures. |
| PostgreSQL query data missing | Verify `pg_stat_statements`, database flags, grants, and helper functions. |
| MongoDB data incomplete | Verify individual member configurations, topology, and Atlas Network Access. |
| Secret resolution failure | Verify the Agent secrets backend, secret name, permissions, and Agent logs. |
| Kubernetes cluster check not running | Verify Cluster Agent, cluster-check dispatching, configuration, and runner/Agent availability. |

Share sanitized Agent status output and error messages with Airowire.

Do not share database passwords, API keys, or connection strings containing credentials.

## 14. Security and Change Management

- Use dedicated monitoring users.
- Do not use application or administrator accounts for routine monitoring.
- Grant only the permissions required for approved monitoring features.
- Store credentials in an approved secrets-management system.
- Restrict access to Agent configuration files.
- Restrict database network access to approved Agent source addresses and ports.
- Review database flag changes and restarts through Landmark's change-management process.
- Review Helm changes before deployment.
- Do not commit passwords, API keys, or other secrets to Git repositories or MkDocs documentation.

## 15. Implementation Completion and Handover

The onboarding is considered complete when:

1. Landmark has provided database connection details and approved network access.
2. Dedicated monitoring users have been created.
3. Required permissions have been granted.
4. Required database flags and extensions have been configured.
5. Datadog Agent integration YAML files have been deployed.
6. Agent checks complete successfully.
7. Database Monitoring telemetry is visible in Datadog.
8. Initial dashboards and agreed monitors have been reviewed.
9. Airowire has shared validation evidence and implementation details with Landmark.

## 16. Official Datadog Documentation

### Google Cloud SQL – MySQL

https://docs.datadoghq.com/database_monitoring/setup_mysql/gcsql/

### Google Cloud SQL – PostgreSQL

https://docs.datadoghq.com/database_monitoring/setup_postgres/gcsql/

### MongoDB Atlas

https://docs.datadoghq.com/database_monitoring/setup_mongodb/mongodbatlas/

### Datadog Cluster Checks

https://docs.datadoghq.com/containers/cluster_agent/clusterchecks/

### Datadog Agent Secrets Management

https://docs.datadoghq.com/agent/configuration/secrets-management/

### Database Monitoring Overview

https://docs.datadoghq.com/database_monitoring/

---

**Document Owner:** Airowire Networks Pvt. Ltd.  
**Prepared For:** Landmark  
**Review and Approval:** Landmark Database / Infrastructure Team

**Implementation Note:** This document provides the standard onboarding procedure and configuration templates. Before production deployment, validate database versions, cluster topology, Agent deployment method, permissions, secret-management configuration, and network connectivity with Landmark's technical owners.

