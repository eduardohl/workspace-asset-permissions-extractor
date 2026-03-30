# Workspace Asset Permissions Extractor

A Databricks notebook that produces a **single consolidated table** of every permission grant across a workspace — Unity Catalog, workspace ACLs, and entitlements — in one **Run All**.

## What it scans

| Layer | Objects |
|---|---|
| **Unity Catalog** | Metastore, catalogs, schemas, tables, views, volumes, functions, models, external locations, storage credentials, connections, shares, recipients |
| **Workspace ACLs** | Clusters, cluster policies, instance pools, jobs, SQL warehouses, DLT pipelines, experiments, registered models, serving endpoints, repos, Lakeview dashboards, Genie spaces, Apps, SQL queries/dashboards/alerts, notebooks, directories, secret scopes, tokens, passwords |
| **Entitlements** | Users, groups, service principals (plus group memberships) |

## Output schema

| Column | Description |
|---|---|
| `object_type` | Category of the securable (e.g. `TABLE`, `CLUSTERS`, `ENTITLEMENT`) |
| `object_name` | Fully-qualified name or path of the object |
| `principal` | User, group, or service principal holding the permission |
| `permission` | Grant or permission level (e.g. `SELECT`, `CAN_MANAGE`, `workspace-access`) |
| `source` | `DIRECT` or `INHERITED` |

Results are registered as a Spark temp view (`workspace_permissions`) and optionally persisted as a Delta table.

## Quick start

1. Import `workspace_permissions_extractor.ipynb` into your Databricks workspace.
2. Attach to any cluster (DBR 13.3+ recommended).
3. Adjust the **Configuration** cell if needed (filter catalogs, toggle scan sections, set persistence table).
4. **Run All**.

No extra libraries required — uses the pre-installed `databricks-sdk` and PySpark.

## Configuration

```python
CATALOGS_TO_SCAN    = []       # empty = all catalogs; e.g. ["main", "dev"]
SKIP_SYSTEM_CATALOGS = True    # skip system, samples, __databricks_internal
SCAN_UC             = True     # Unity Catalog grants
SCAN_WORKSPACE_ACLS = True     # workspace-level object ACLs
SCAN_WORKSPACE_FS   = True     # notebook / directory ACLs
WORKSPACE_FS_DEPTH  = 1        # recursion depth (0 = root only)
SCAN_ENTITLEMENTS   = True     # user / group / SP entitlements
MAX_WORKERS         = 8        # parallel threads for REST API calls
SAVE_AS_TABLE       = ""       # e.g. "main.audit.workspace_permissions"
```

## Permissions required

The notebook uses `SHOW GRANTS` (UC) and the workspace Permissions API (ACLs). The running user will only see grants they have access to — **workspace admin** gives full coverage.

## Example queries

After running the notebook, the `workspace_permissions` temp view is available for ad-hoc analysis:

```sql
-- Everything granted to the "users" group
SELECT * FROM workspace_permissions
WHERE LOWER(principal) IN ('users', 'all workspace users')
  AND object_type != 'GROUP_MEMBERSHIP'
ORDER BY object_type, object_name;

-- Summary by object type
SELECT object_type,
       COUNT(DISTINCT object_name) AS objects,
       COUNT(DISTINCT principal)   AS principals,
       COUNT(*)                    AS entries
FROM workspace_permissions
GROUP BY object_type
ORDER BY object_type;

-- Who has the most permissions?
SELECT principal,
       COUNT(DISTINCT object_type) AS object_types,
       COUNT(*)                    AS entries
FROM workspace_permissions
WHERE object_type != 'GROUP_MEMBERSHIP'
GROUP BY principal
ORDER BY entries DESC;
```

## License

MIT
