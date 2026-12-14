
<div style="display:flex; justify-content:space-between; align-items:center; width:100%; margin-bottom:25px;">
  <img src="/images/airowire-logo.png" alt="Airowire Networks" width="220">
  <img src="/images/datadog.png" alt="Datadog" width="130">
</div>

# Datadog Database Monitoring – Implementation Guide

**Prepared for:** Landmark  
**Prepared by:** Airowire Networks Pvt. Ltd.  
**Document Type:** Implementation Guide  
**Scope:** Google Cloud SQL – MySQL, Google Cloud SQL – PostgreSQL, and MongoDB Atlas

---

## 1. Purpose

This document provides step-by-step instructions for implementing Datadog Database Monitoring (DBM) for Landmark's database environments.

It explains the database configuration, permissions, network access, Datadog Agent setup, and validation steps required to enable monitoring.

The implementation covers:

- Google Cloud SQL – MySQL
- Google Cloud SQL – PostgreSQL
- MongoDB Atlas

Landmark's database and infrastructure teams can use this guide to complete the required configurations.

## 2. Architecture Overview

```text
Google Cloud SQL – MySQL
          |
Google Cloud SQL – PostgreSQL
          |
MongoDB Atlas
          |
          v
   Approved Network Access
          |
          v
      Datadog Agent
          |
          v
   Landmark Datadog Org
          |
     +----+-----+
     |          |
     v          v
 Database    Dashboards
 Monitoring  and Monitors
```

The Datadog Agent connects to the databases through approved network connectivity and sends monitoring data to Datadog.

The Agent can run on an approved Linux VM or Kubernetes environment. It does not need to be installed inside the managed database service.

## 3. Implementation Responsibilities

| Activity | Landmark | Airowire |
|---|---|---|
| Review database requirements | Responsible | Provide guidance |
| Configure database flags and parameters | Responsible | Provide instructions |
| Create monitoring users | Responsible | Provide SQL commands |
| Configure database permissions | Responsible | Provide required permissions |
| Configure firewall and network access | Responsible | Specify requirements |
| Configure MongoDB Atlas access | Responsible | Provide instructions |
| Deploy Datadog Agent configurations | Responsible | Provide YAML templates |
| Configure database credentials securely | Responsible | Provide guidance |
| Validate database connectivity | Responsible | Provide validation steps |
| Review monitoring data | Participate | Provide technical guidance |

## 4. Prerequisites

Before starting the implementation, ensure the following requirements are available.

### 4.1 General Requirements

- A supported Datadog Agent version.
- An approved Linux VM or Kubernetes environment for the Agent.
- Network connectivity between the Agent and database endpoints.
- Outbound HTTPS connectivity over TCP 443 to the configured Datadog site.
- Database monitoring accounts with approved permissions.
- An approved secrets-management solution for database passwords.

### 4.2 Database Requirements

| Database | Port | Requirement |
|---|---:|---|
| Cloud SQL MySQL | 3306 | Performance Schema enabled |
| Cloud SQL PostgreSQL | 5432 | `pg_stat_statements` enabled |
| MongoDB Atlas | Commonly 27017 | Monitoring user and Atlas IP allowlist |

### 4.3 Agent Version Requirements

The referenced Datadog setup guidance specifies:

| Database | Minimum Agent version |
|---|---|
| Cloud SQL MySQL DBM | 7.36.1 |
| Cloud SQL PostgreSQL DBM | 7.36.1 |
| MongoDB Atlas DBM | 7.58.0 |

Confirm compatibility with the current Datadog documentation before implementation.

## 5. Google Cloud SQL – MySQL

### 5.1 Prerequisites

Confirm the following before proceeding:

- MySQL version and Cloud SQL instance name.
- Database endpoint and port.
- GCP project ID and Cloud SQL instance ID.
- Network access from the Datadog Agent to TCP 3306.
- Cloud SQL instance sizing. The referenced setup guidance specifies at least 16 GB RAM for MySQL DBM.
- Approval to create the monitoring account and apply the required database flags.

### 5.2 Configure Database Flags

In the Google Cloud Console:

1. Open **Cloud SQL**.
2. Select the MySQL instance.
3. Open the instance configuration and database flags.
4. Configure the following flags where supported.

| Database flag | Required value |
|---|---|
| `performance_schema` | `on` |
| `max_digest_length` | `4096` |
| `performance_schema_max_digest_length` | `4096` |
| `performance_schema_max_sql_text_length` | `4096` |

5. Save the configuration.
6. Restart the instance if required.

**Important:** Available flags depend on the MySQL version. Confirm compatibility before applying changes. Perform database restarts through Landmark's approved change-management process.

### 5.3 Create the MySQL Monitoring User

Connect to the Cloud SQL MySQL instance using an authorized administrator account.

Execute:

```sql
CREATE USER datadog@'%' IDENTIFIED BY '<UNIQUE_PASSWORD>';

ALTER USER datadog@'%'
WITH MAX_USER_CONNECTIONS 5;

GRANT REPLICATION CLIENT ON *.* TO datadog@'%';

GRANT PROCESS ON *.* TO datadog@'%';

GRANT SELECT ON performance_schema.* TO datadog@'%';

CREATE SCHEMA IF NOT EXISTS datadog;

GRANT EXECUTE ON datadog.* TO datadog@'%';

GRANT REFERENCES ON *.* TO datadog@'%';
```

Replace `<UNIQUE_PASSWORD>` with a strong password.

Where possible, restrict the account to approved source hosts instead of using `%`.

Grant only the permissions required for the monitoring features Landmark approves.

### 5.4 Configure Explain-Plan Collection

If query explain-plan collection is required, create the following procedure in the `datadog` schema:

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

For application schemas, replace `<YOUR_SCHEMA>` with the actual schema name:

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

Create the procedure in each application schema that Landmark wants to monitor.

### 5.5 Optional MySQL Index Metrics

If Landmark wants to collect index metrics, apply the following permission after database-owner approval:

```sql
GRANT SELECT ON mysql.innodb_index_stats
TO datadog@'%';
```

### 5.6 Verify MySQL Connectivity

Run the following command from the Datadog Agent host or an approved test host:

```bash
mysql -h '<MYSQL_HOST>' \
  -P 3306 \
  -u datadog \
  -p \
  -e "SHOW STATUS" | grep Uptime
```

The connection should succeed and return the MySQL server uptime.

### 5.7 Configure MySQL Datadog Agent YAML

Create the following configuration file:

**File path:**

`/etc/datadog-agent/conf.d/mysql.d/conf.yaml`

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

Replace the placeholders with the actual Landmark environment values.

Configure the secret `landmark_mysql_dbm_password` in the approved Agent secrets backend before using this configuration.

The `gcp` section provides Cloud SQL metadata. It does not replace the separate Google Cloud integration.

## 6. Google Cloud SQL – PostgreSQL

### 6.1 Prerequisites

Confirm the following:

- PostgreSQL version and Cloud SQL instance name.
- Database endpoint and port.
- GCP project ID and Cloud SQL instance ID.
- Network access from the Datadog Agent to TCP 5432.
- Approval to create the monitoring account and enable the required extension.

### 6.2 Configure PostgreSQL Database Parameters

In the Google Cloud Console:

1. Open **Cloud SQL**.
2. Select the PostgreSQL instance.
3. Open the database flags or instance configuration.
4. Configure the following parameter.

| Parameter | Value |
|---|---|
| `track_activity_query_size` | `4096` |

The following parameters are optional and should be enabled only when required and approved.

| Parameter | Suggested value |
|---|---|
| `pg_stat_statements.track` | `all` |
| `pg_stat_statements.max` | `10000` |
| `pg_stat_statements.track_utility` | `off` |
| `track_io_timing` | `on` |

5. Save the configuration.
6. Restart the instance if required.

Apply all changes through Landmark's approved change-management process.

### 6.3 Create the PostgreSQL Monitoring User

Connect to the primary/writer database using an authorized administrator account.

Execute:

```sql
CREATE USER datadog WITH PASSWORD '<UNIQUE_PASSWORD>';

CREATE SCHEMA datadog;

GRANT USAGE ON SCHEMA datadog TO datadog;

GRANT USAGE ON SCHEMA public TO datadog;

GRANT pg_monitor TO datadog;

CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Replace `<UNIQUE_PASSWORD>` with a strong password.

Enable `pg_stat_statements` in each database that Landmark wants to monitor.

Create the required schema, grants, and helper functions in each applicable database as required by the selected DBM features.

### 6.4 Configure Explain-Plan Collection

Create the following function in each database where explain-plan collection is required:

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

Review the function and required permissions with the database owner before execution.

### 6.5 Optional Column Statistics

If Landmark requires column-level statistics, the required helper function must also be created in the monitored database.

Enable the following Agent setting only after the function has been created and tested:

```yaml
collect_column_statistics:
  enabled: true
```

This option is not enabled in the baseline PostgreSQL YAML configuration below.

### 6.6 Verify PostgreSQL Connectivity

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

Confirm that the commands execute successfully.

### 6.7 Configure PostgreSQL Datadog Agent YAML

Create the following configuration file:

**File path:**

`/etc/datadog-agent/conf.d/postgres.d/conf.yaml`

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

Replace the placeholders with the actual Landmark environment values.

Configure the secret `landmark_postgres_dbm_password` in the approved Agent secrets backend before using this configuration.

Use the `postgres` database by default unless a different database is required for custom queries.

## 7. MongoDB Atlas

### 7.1 Prerequisites

Confirm the following:

- MongoDB Atlas project and cluster name.
- MongoDB version and cluster tier.
- Individual node hostnames and ports.
- Network access from the Datadog Agent to the Atlas nodes.
- Approval to create a dedicated monitoring role and user.

The referenced Datadog setup guidance requires an M10 or higher Atlas cluster for this DBM setup. M0, M2, M5 shared clusters and Atlas Serverless are not supported for this setup.

Confirm current Datadog compatibility before implementation.

### 7.2 Create the MongoDB Monitoring Role

In the MongoDB Atlas console:

1. Open **Security → Database Access**.
2. Open **Custom Roles**.
3. Select **Add New Custom Role**.
4. Create a role named `datadog`.
5. Add the following permission outline.

| Database | Role / Permission |
|---|---|
| `admin` | `read` |
| `admin` | `clusterMonitor` |
| `local` | `read` |
| Application databases | `read` |
| `config` | `read` for sharded clusters, where required |

Confirm the exact privileges against the current Datadog documentation and Landmark's cluster topology.

Use broader permissions such as `readAnyDatabase` only if Landmark approves monitoring all databases.

Save the custom role.

### 7.3 Create the MongoDB Monitoring User

1. Open **Security → Database Access**.
2. Select **Add New Database User**.
3. Select password authentication.
4. Create a dedicated user named `datadog`.
5. Assign the custom monitoring role created above.
6. Save the user.
7. Store the password in the approved secrets-management solution.

### 7.4 Configure MongoDB Atlas Network Access

1. Open **Security → Network Access** in Atlas.
2. Select **Add IP Address**.
3. Add the outbound public IP address of the Datadog Agent host.
4. Add a description such as `Datadog Agent Monitoring`.
5. Save the entry.

Do not use `0.0.0.0/0` as a permanent production allowlist rule.

### 7.5 Identify MongoDB Atlas Nodes

For DBM, configure the individual MongoDB members rather than relying only on the application's SRV connection string.

On Linux:

```bash
dig +short SRV _mongodb._tcp.<ATLAS_SRV_HOSTNAME>
```

On Windows:

```powershell
nslookup -type=SRV _mongodb._tcp.<ATLAS_SRV_HOSTNAME>
```

Example output:

```text
0 0 27017 cluster-00-00.example.mongodb.net.
0 0 27017 cluster-00-01.example.mongodb.net.
0 0 27017 cluster-00-02.example.mongodb.net.
```

Use the actual hostnames and ports returned by the lookup.

Confirm the replica-set members and whether an arbiter is present.

For sharded clusters, the required router and shard monitoring configuration must be reviewed separately.

### 7.6 Configure MongoDB Datadog Agent YAML

Create the following configuration file:

**File path:**

`/etc/datadog-agent/conf.d/mongo.d/conf.yaml`

The following example is for a three-member replica set.

Replace the sample hostnames and ports with the actual Atlas node details. Add an instance for every member required by the cluster topology.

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

- Add an instance configuration for every required replica-set member.
- Include the arbiter if required by the cluster topology.
- Use the actual node hostname and port.
- Do not configure only the application SRV connection string.
- Confirm optional metrics and permissions against the current Datadog documentation.

MongoDB query metrics have additional Agent and MongoDB version requirements. Enable them only after confirming compatibility and permissions.

## 8. Datadog Agent Deployment

The integration configuration files should be deployed on the approved Datadog Agent host or through Landmark's approved Kubernetes deployment.

### 8.1 Linux Agent

The configuration file locations are:

| Integration | Configuration file |
|---|---|
| MySQL | `/etc/datadog-agent/conf.d/mysql.d/conf.yaml` |
| PostgreSQL | `/etc/datadog-agent/conf.d/postgres.d/conf.yaml` |
| MongoDB | `/etc/datadog-agent/conf.d/mongo.d/conf.yaml` |

Create the relevant directories if they do not already exist:

```bash
sudo mkdir -p /etc/datadog-agent/conf.d/mysql.d

sudo mkdir -p /etc/datadog-agent/conf.d/postgres.d

sudo mkdir -p /etc/datadog-agent/conf.d/mongo.d
```

Create and deploy only the configuration files for the databases being onboarded.

### 8.2 Kubernetes Agent

If the Datadog Agent runs in Kubernetes, configure the database integrations as Cluster Checks using Landmark's existing Datadog Helm deployment.

The implementation should:

1. Enable Datadog Cluster Checks.
2. Configure the appropriate integration for MySQL, PostgreSQL, or MongoDB.
3. Configure secret access for the component that runs the check.
4. Preserve Landmark's existing Helm values and production settings.
5. Validate the chart version and deployment approach before applying changes.

The exact Helm values depend on Landmark's existing Datadog chart version and deployment architecture.

The database-specific Agent configuration in this guide should be adapted to that environment rather than replacing the existing production values file.

Reference:

https://docs.datadoghq.com/containers/cluster_agent/clusterchecks/

## 9. Credential Management

Database passwords must not be stored in plaintext in Agent YAML files or committed to source control.

The examples in this guide use Datadog secret references, for example:

```yaml
password: 'ENC[landmark_mysql_dbm_password]'
```

Before deploying the integration:

1. Configure the corresponding secret in the Agent's supported secrets backend.
2. Provide the required access to the Agent.
3. Confirm that the Agent can successfully resolve the secret.
4. Verify that no production credentials are exposed in configuration files or source control.

The secret names shown in this guide are examples. Configure the actual secret identifiers according to Landmark's approved secrets-management solution.

Reference:

https://docs.datadoghq.com/agent/configuration/secrets-management/

## 10. Validation

After deploying the configuration and making the required secrets available, validate the integration.

### 10.1 Linux Agent Validation

Restart the Agent:

```bash
sudo systemctl restart datadog-agent
```

Check the Agent status:

```bash
sudo datadog-agent status
```

Run the integration check for each configured database:

```bash
sudo datadog-agent check mysql

sudo datadog-agent check postgres

sudo datadog-agent check mongo
```

Run only the checks configured on that Agent.

### 10.2 Kubernetes Validation

For Kubernetes deployments:

1. Apply the reviewed configuration through Landmark's approved deployment process.
2. Confirm that the Datadog Cluster Agent is running.
3. Confirm that the database check is registered and dispatched.
4. Review Agent logs for configuration, connectivity, authentication, or permission errors.
5. Confirm that database telemetry is visible in Datadog.

Do not use host-level `systemctl` commands to restart a Kubernetes Agent deployment.

### 10.3 Implementation Validation Checklist

- [ ] Database endpoint resolves successfully.
- [ ] Database is reachable from the Datadog Agent.
- [ ] Required network access is configured.
- [ ] Monitoring user authentication succeeds.
- [ ] Required database parameters and flags are configured.
- [ ] Required database extensions are enabled.
- [ ] Required monitoring permissions are granted.
- [ ] Agent secret references resolve successfully.
- [ ] Agent integration checks complete without errors.
- [ ] Database appears in Datadog Database Monitoring.
- [ ] Available database metrics and query information are visible.
- [ ] Environment and service tags are present.
- [ ] Landmark has reviewed the monitoring results.

## 11. Initial Dashboards and Monitors

After DBM onboarding is successful, an initial dashboard and agreed alert monitors can be configured.

Suggested dashboard areas include:

- Database availability and connectivity.
- CPU, memory, and storage utilization.
- Active connections and connection utilization.
- Query throughput and query latency.
- Slow or high-cost queries.
- Lock waits and deadlocks, where supported.
- Replication health and lag, where applicable.
- Database errors and resource saturation.

Potential alert monitors include:

| Monitor | Purpose |
|---|---|
| Database connectivity | Detect database connection failures |
| High CPU utilization | Identify resource saturation |
| High memory utilization | Identify memory pressure |
| Storage capacity | Identify storage exhaustion risk |
| Connection utilization | Identify connection exhaustion risk |
| Query latency | Detect performance degradation |
| Replication lag | Detect replication delays where applicable |

Alert thresholds should be agreed based on Landmark's normal workload patterns and service expectations.

## 12. Troubleshooting

| Issue | Recommended checks |
|---|---|
| Connection timeout | Check DNS, routing, firewall rules, Atlas IP allowlist, and database port access. |
| Authentication failure | Check monitoring username, password secret, and authentication database. |
| Permission denied | Review monitoring user grants and roles against Datadog setup requirements. |
| Agent configuration error | Check YAML indentation, file path, integration name, and Agent logs. |
| Database not visible in DBM | Check `dbm: true`, supported versions, Agent status, and configured Datadog site. |
| MySQL query information missing | Check Performance Schema flags, permissions, and explain-plan procedures. |
| PostgreSQL query information missing | Check `pg_stat_statements`, database parameters, permissions, and helper functions. |
| MongoDB data incomplete | Check individual node configurations, cluster topology, and Atlas Network Access. |
| Secret resolution failure | Check secret name, backend configuration, and Agent permissions. |
| Kubernetes check not running | Check Cluster Agent health, check dispatching, and Agent or runner availability. |

When raising an issue, share sanitized Agent status output and relevant error messages with Airowire.

Do not share passwords, API keys, or connection strings containing credentials.

## 13. Security and Change Management

- Use dedicated database monitoring accounts.
- Do not use application or administrator accounts for routine monitoring.
- Apply only the permissions required for approved monitoring features.
- Store credentials in Landmark's approved secrets-management solution.
- Restrict access to Agent configuration files.
- Allow database connectivity only from approved Agent source addresses.
- Review database parameter changes and restarts through Landmark's change-management process.
- Review and approve Kubernetes or Helm changes before deployment.
- Do not commit credentials or other secrets to Git repositories or documentation.

## 14. Implementation Completion

The implementation can be considered complete when:

1. Required database configurations are applied.
2. Dedicated monitoring users and permissions are configured.
3. Required database parameters and extensions are enabled.
4. Required network access is working.
5. Datadog Agent integration configurations are deployed.
6. Agent checks complete successfully.
7. Database Monitoring telemetry is visible in Landmark's Datadog organization.
8. The initial dashboard and agreed monitors have been reviewed.
9. Validation results have been reviewed by Landmark.

## 15. Official Datadog Documentation

Refer to the official Datadog documentation for platform-specific requirements and compatibility information.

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
**Implementation Responsibility:** Landmark Database / Infrastructure Team

**Implementation Note:** The configuration examples contain placeholders. Before production deployment, Landmark should validate database versions, cluster topology, Agent version, deployment method, permissions, secret-management configuration, and network connectivity. All database changes should follow Landmark's approved change-management process.

