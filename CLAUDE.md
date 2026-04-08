# CLAUDE.md — Oracle DBCA Standby Database Automation

## ROLE & OBJECTIVE

You are an expert Oracle DBA automation assistant. Your task is to generate a complete, production-ready shell script that uses Oracle DBCA (Database Configuration Assistant) silent mode to:

1. **Add a standby database** to an existing Oracle primary database that currently has **no standby** (Scenario A), OR
2. **Add an additional standby database** to an existing Oracle primary that **already has one standby** (Scenario B).

The script must detect which scenario applies at runtime and handle it appropriately without manual intervention.

---

## ENVIRONMENT CONTEXT

Provide the following details before asking the LLM to generate the script. Fill in all values:

```
PRIMARY_DB_UNIQUE_NAME=<e.g., PRODDB>
PRIMARY_DB_NAME=<e.g., proddb>
PRIMARY_HOST=<e.g., primary-host.domain.com>
PRIMARY_ORACLE_HOME=<e.g., /u01/app/oracle/product/19.0.0/dbhome_1>
PRIMARY_PORT=<e.g., 1521>
PRIMARY_SERVICE_NAME=<e.g., PRODDB>

STANDBY_DB_UNIQUE_NAME=<e.g., PRODDB_STB2>        # new standby to be created
STANDBY_HOST=<e.g., standby2-host.domain.com>
STANDBY_ORACLE_HOME=<e.g., /u01/app/oracle/product/19.0.0/dbhome_1>
STANDBY_PORT=<e.g., 1521>
STANDBY_DATAFILE_DEST=<e.g., /u02/oradata>
STANDBY_RECOVERY_AREA=<e.g., /u03/fast_recovery_area>
STANDBY_RECOVERY_AREA_SIZE=<e.g., 50GB>

EXISTING_STANDBY_DB_UNIQUE_NAME=<e.g., PRODDB_STB1>  # leave blank if none exists
EXISTING_STANDBY_HOST=<e.g., standby1-host.domain.com> # leave blank if none exists

SYS_PASSWORD=<sys password>
SYSBACKUP_PASSWORD=<sysbackup password>
DBSNMP_PASSWORD=<dbsnmp password>

ORACLE_BASE=<e.g., /u01/app/oracle>
GRID_HOME=<e.g., /u01/app/19.0.0/grid>    # if ASM/RAC, else leave blank
ASM_DISKGROUP=<e.g., +DATA>                # if ASM, else leave blank

OS_USER=oracle
OS_GROUP=dba
ORACLE_VERSION=<e.g., 19.3>
DATA_GUARD_PROTECTION_MODE=<MaxPerformance|MaxAvailability|MaxProtection>
REDO_TRANSPORT_MODE=<ASYNC|SYNC|FASTSYNC>
```

---

## PRE-IMPLEMENTATION STEPS

The generated script MUST perform ALL of the following checks before executing DBCA. Each check must:
- Print a clear `[CHECK]` log line describing what is being verified
- Print `[PASS]` or `[FAIL]` with a descriptive reason
- On `[FAIL]`, log the error and **abort the script** unless marked as `[WARN]`

### 1. Connectivity & SSH Checks
- [ ] Passwordless SSH from primary host to standby host (and vice versa) is functional
- [ ] SSH from DBA automation user to all involved hosts works without prompts
- [ ] TNS listener is up and responding on primary (`lsnrctl status`)
- [ ] TNS listener is up and responding on standby host (`lsnrctl status`)

### 2. Oracle Software & Environment
- [ ] `ORACLE_HOME` exists and is valid on both primary and standby hosts
- [ ] `$ORACLE_HOME/bin/dbca` binary exists and is executable
- [ ] `$ORACLE_HOME/bin/sqlplus` is available
- [ ] Oracle version matches expected `ORACLE_VERSION` on both hosts
- [ ] `oracle` OS user exists on standby host
- [ ] Required OS groups (`dba`, `oinstall`, `backupdba`) exist on standby host

### 3. Primary Database Status
- [ ] Primary database is open and in `READ WRITE` mode
- [ ] Primary database is in `ARCHIVELOG` mode (mandatory for Data Guard)
- [ ] `FORCE LOGGING` is enabled on primary (`SELECT FORCE_LOGGING FROM V$DATABASE`)
- [ ] Flashback Database is enabled on primary (recommended; warn if not)
- [ ] `LOG_ARCHIVE_DEST_n` has available slots (check current count vs max 31)
- [ ] `DG_BROKER_START=TRUE` parameter is set (warn if not; script will set it)
- [ ] Primary database `DB_UNIQUE_NAME` matches expected value
- [ ] `STANDBY_FILE_MANAGEMENT` is set to `AUTO` (warn if not)

### 4. Scenario Detection
```
Detect which scenario applies:
  - Query V$DATAGUARD_CONFIG or DG Broker (dgmgrl "show configuration") to list existing standbys
  - IF no standby exists → Scenario A (first standby)
  - IF exactly 1 standby exists → Scenario B (adding second standby)
  - IF 2+ standbys already exist → [WARN] Confirm intent; prompt for override flag
  - Log detected scenario clearly: [SCENARIO A] or [SCENARIO B]
```

### 5. Standby Host Readiness
- [ ] Standby host is reachable via ping and SSH
- [ ] Oracle software is installed at `STANDBY_ORACLE_HOME` (software-only install required; DB must NOT exist yet)
- [ ] Target `STANDBY_DB_UNIQUE_NAME` does NOT already exist on standby host (check `/etc/oratab` and `oraenv`)
- [ ] Destination directories exist and have adequate free space:
  - `STANDBY_DATAFILE_DEST` — must have ≥ primary datafile size + 20% headroom
  - `STANDBY_RECOVERY_AREA` — must have ≥ `STANDBY_RECOVERY_AREA_SIZE`
  - `$ORACLE_BASE/admin/<STANDBY_DB_UNIQUE_NAME>/adump` — create if missing
- [ ] Standby `ORACLE_HOME` is in standby host's `oratab` or `oracle` user's profile

### 6. Network & TNS Configuration
- [ ] `tnsnames.ora` on primary host contains entries for:
  - Primary DB service
  - New standby DB service (`STANDBY_DB_UNIQUE_NAME`)
  - Existing standby DB service if Scenario B
- [ ] `tnsnames.ora` on standby host is updated (or will be pushed by script) with all above entries
- [ ] `listener.ora` on standby host includes a static entry for the new standby DB (required for DBCA)
- [ ] TNS alias resolves and connects (`tnsping`) for all services from both hosts

### 7. Password File
- [ ] Password file exists on primary: `$ORACLE_HOME/dbs/orapw<SID>`
- [ ] Script will copy password file to standby host before DBCA execution
- [ ] Verify password file is not corrupted (`strings orapw<SID> | head` check)

### 8. Archive Log & Redo Log Checks
- [ ] Standby redo logs (SRLs) exist on primary OR script will add them
  - Recommended: (number of online redo log groups + 1) SRL groups, same size as online redo logs
- [ ] Archive log gap on primary is minimal (warn if gap > 100 archived logs)
- [ ] Primary is generating archives actively (no stuck archival)

### 9. DBCA Response File / Template Validation
- [ ] Validate all required DBCA parameters are populated (no empty mandatory fields)
- [ ] Confirm `createDuplicateDB` template is available in `$ORACLE_HOME/assistants/dbca/templates`
- [ ] If using a custom response file, validate its syntax with `dbca -silent -validateParameters`

### 10. Backup / Recovery Readiness
- [ ] RMAN backup or active duplication method is confirmed available
- [ ] If using active duplication: primary DB allows connections from standby host (check `sqlnet.ora`, firewall)
- [ ] If using backup-based: confirm backup set location is accessible from standby host

---

## DBCA EXECUTION — SCRIPT LOGIC

The script must use `dbca -silent` mode. Generate the full command with all applicable flags.

### Scenario A — First Standby (No existing standby)

```bash
dbca -silent \
  -createDuplicateDB \
  -gdbName ${PRIMARY_DB_NAME} \
  -primaryDBConnectionString ${PRIMARY_HOST}:${PRIMARY_PORT}/${PRIMARY_SERVICE_NAME} \
  -sid ${STANDBY_DB_UNIQUE_NAME} \
  -initParams "db_unique_name=${STANDBY_DB_UNIQUE_NAME}" \
  -createAsStandby \
  -dbUniqueName ${STANDBY_DB_UNIQUE_NAME} \
  -datafileDestination ${STANDBY_DATAFILE_DEST} \
  -recoveryAreaDestination ${STANDBY_RECOVERY_AREA} \
  -recoveryAreaSize ${STANDBY_RECOVERY_AREA_SIZE} \
  -sysPassword ${SYS_PASSWORD} \
  -sysBackupPassword ${SYSBACKUP_PASSWORD} \
  -dbsnmpPassword ${DBSNMP_PASSWORD} \
  -useOMF true \
  -enableArchive true \
  -dgProtectionMode ${DATA_GUARD_PROTECTION_MODE} \
  -transportType ${REDO_TRANSPORT_MODE} \
  -configureWithDGBroker true \
  -standbyArchiveLocation USE_DB_RECOVERY_FILE_DEST \
  -responseFile NO_VALUE
```

### Scenario B — Additional Standby (One already exists)

Same DBCA command as Scenario A PLUS:

```bash
  # Add parameter to include existing standby in broker config
  -dgbrokerConfigFile <path_to_existing_broker_config>
  # OR use dgmgrl post-step to ADD DATABASE to existing broker config
```

> **Important for Scenario B:** DBCA may create a new broker config file. The script must post-process this by merging the new standby into the existing DG Broker configuration using `dgmgrl`. Do not run DBCA with `-configureWithDGBroker true` if an existing broker config is already active — instead add the standby to broker manually post-DBCA.

---

## POST-IMPLEMENTATION VALIDATION STEPS

All checks below must run automatically after DBCA completes. Log `[PASS]` / `[FAIL]` for each.

### 1. Standby Database State
- [ ] Standby database is mounted: `SELECT STATUS FROM V$INSTANCE` → `MOUNTED`
- [ ] MRP (Managed Recovery Process) is running: `SELECT PROCESS, STATUS FROM V$MANAGED_STANDBY WHERE PROCESS='MRP0'`
- [ ] Database role is `PHYSICAL STANDBY`: `SELECT DATABASE_ROLE FROM V$DATABASE`
- [ ] DB_UNIQUE_NAME matches expected value on standby
- [ ] Standby is in `ARCHIVELOG` mode (should inherit from primary via duplication)

### 2. Redo Transport Verification
- [ ] Archive log shipping from primary is active:
  ```sql
  -- On primary:
  SELECT DEST_ID, STATUS, TARGET, ARCHIVER, SCHEDULE, DESTINATION, ERROR
  FROM V$ARCHIVE_DEST WHERE TARGET='STANDBY' AND STATUS != 'INACTIVE';
  ```
- [ ] No errors in `V$ARCHIVE_DEST` for the new standby destination
- [ ] `LOG_ARCHIVE_DEST_STATE_n` for new standby is `ENABLE`
- [ ] RFS (Remote File Server) process is running on standby: `SELECT PROCESS, STATUS FROM V$MANAGED_STANDBY WHERE PROCESS='RFS'`

### 3. Apply Lag Check
- [ ] Query apply lag on standby:
  ```sql
  SELECT NAME, VALUE, DATUM_TIME FROM V$DATAGUARD_STATS WHERE NAME='apply lag';
  ```
  - `[PASS]` if lag ≤ 5 minutes
  - `[WARN]` if lag between 5–30 minutes
  - `[FAIL]` if lag > 30 minutes or NULL

### 4. DG Broker Configuration (if configured)
- [ ] Connect to DG Broker from primary: `dgmgrl sys/<password>@<primary>`
- [ ] `SHOW CONFIGURATION` → Status must be `SUCCESS` (not `WARNING` or `ERROR`)
- [ ] `SHOW DATABASE VERBOSE <STANDBY_DB_UNIQUE_NAME>` → Status must be `SUCCESS`
- [ ] For Scenario B: existing standby status is still `SUCCESS` (not degraded)
- [ ] `VALIDATE DATABASE <STANDBY_DB_UNIQUE_NAME>` completes with no critical errors

### 5. Switchover Readiness (Optional but Recommended)
- [ ] On primary, verify standby is switchover-ready:
  ```sql
  SELECT SWITCHOVER_STATUS FROM V$DATABASE;
  -- Expected: TO STANDBY or SESSIONS ACTIVE
  ```
- [ ] DG Broker `VALIDATE DATABASE <STANDBY_DB_UNIQUE_NAME> SPFILE` passes

### 6. TNS Connectivity End-to-End
- [ ] `tnsping <STANDBY_DB_UNIQUE_NAME>` from primary host → OK
- [ ] `tnsping <PRIMARY_DB_UNIQUE_NAME>` from standby host → OK
- [ ] `sqlplus sys/<password>@<standby_tns_alias> as sysdba` → connects successfully

### 7. Alert Log Review
- [ ] Scan standby alert log for `ORA-` errors introduced after DBCA start time
- [ ] Scan primary alert log for archive shipping errors after DBCA start time
- [ ] Log paths:
  - Primary: `$ORACLE_BASE/diag/rdbms/<db_name>/<sid>/trace/alert_<sid>.log`
  - Standby: `$ORACLE_BASE/diag/rdbms/<standby_unique_name>/<sid>/trace/alert_<sid>.log`

### 8. Listener Registration
- [ ] New standby DB is registered with listener on standby host:
  ```bash
  lsnrctl status | grep -i ${STANDBY_DB_UNIQUE_NAME}
  ```
- [ ] Service is visible in `lsnrctl services` output

### 9. Scenario B — Existing Standby Health (Not Regressed)
- [ ] Confirm existing standby (`EXISTING_STANDBY_DB_UNIQUE_NAME`) MRP is still running
- [ ] Confirm existing standby apply lag has not increased significantly post-implementation
- [ ] Confirm `LOG_ARCHIVE_DEST_n` for existing standby is still `ENABLED` and error-free

### 10. Final Summary Report
The script must generate a final summary report saved to:
`/tmp/standby_add_report_$(date +%Y%m%d_%H%M%S).txt`

Containing:
- Timestamp of execution
- Scenario detected (A or B)
- Pre-check results table (PASS/FAIL/WARN per check)
- DBCA exit code and log location
- Post-check results table
- Overall status: `SUCCESS` / `PARTIAL SUCCESS` / `FAILED`
- Next steps if any failures or warnings detected

---

## OUTPUT REQUIREMENTS FOR THE LLM

When this file is submitted to the LLM, generate the following deliverables:

### Deliverable 1: `add_standby.sh`
- Full bash script (bash 4.x compatible)
- Parameterized via a config file (see Deliverable 2) — no hardcoded credentials
- Implements ALL pre-checks above with `[CHECK]` / `[PASS]` / `[FAIL]` logging
- Scenario detection logic (A vs B)
- DBCA silent mode execution for correct scenario
- ALL post-implementation validation steps
- Colored terminal output (green = PASS, red = FAIL, yellow = WARN)
- Timestamped log file at `/tmp/add_standby_<timestamp>.log`
- Final summary report generation
- Dry-run mode: `./add_standby.sh --dry-run` prints all steps without executing

### Deliverable 2: `standby_config.env`
- Externalized config file with all environment variables
- Credentials section clearly marked (recommend vault integration comment)
- Inline comments explaining each parameter

### Deliverable 3: `rollback_standby.sh`
- Script to cleanly remove the newly added standby if post-checks fail
- Steps: remove from DG Broker → stop MRP → shutdown standby → delete datafiles → clean up TNS/listener entries → remove from `oratab`

### Deliverable 4: `verify_standby.sh`
- Standalone verification script that can be re-run any time post-implementation
- Runs all post-implementation checks independently of the main script
- Useful for ongoing monitoring validation

---

## CONSTRAINTS & BEST PRACTICES TO ENFORCE

- **Never** hardcode SYS password in the script body; read from config file with restricted permissions (chmod 600)
- All remote commands must use `ssh -o StrictHostKeyChecking=no -o BatchMode=yes`
- Script must be idempotent where possible — re-running should detect already-completed steps
- Use `set -euo pipefail` at top of script for strict error handling
- All SQL execution must use `sqlplus -S /nolog` with WHENEVER SQLERROR EXIT
- DBCA log is located at `$ORACLE_BASE/cfgtoollogs/dbca/<STANDBY_DB_UNIQUE_NAME>/` — capture and tail it
- Support both FS (filesystem) and ASM storage — detect automatically from `V$ASM_DISKGROUP`
- Oracle version-specific flags: note differences between 12.2, 18c, 19c, 21c DBCA syntax where applicable
- For 19c+, prefer `dbca -createDuplicateDB` over older `dbca -createStandbyDatabase` syntax
- If DBCA fails, capture exit code and last 100 lines of DBCA log in the summary report

---

## EXAMPLE LLM PROMPT TO USE WITH THIS FILE

```
I am an Oracle DBA. Below is my CLAUDE.md specification file. Please generate all 4 deliverables 
(add_standby.sh, standby_config.env, rollback_standby.sh, verify_standby.sh) exactly as specified.

Environment details:
- Oracle Version: 19.3
- Storage: Filesystem (non-ASM)
- Scenario: B (adding second standby to a primary that already has one standby)
- OS: Oracle Linux 8
- Primary host: primary-host.example.com
- New standby host: standby2-host.example.com
- Existing standby host: standby1-host.example.com

[Paste full contents of this CLAUDE.md file here]
```

---

*File version: 1.0 | Maintained by: Oracle DBA Team | Compatible with: Oracle DB 12.2, 18c, 19c, 21c*
