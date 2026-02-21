# Security Fixes

Identified and fixed insecure temporary directory creation in `_memmapping_reducer.py`. Temp directories used for sharing numpy arrays between parallel worker processes were created with default permissions (typically 0o755), exposing data on multi-user systems. On `/dev/shm` (shared memory), no restrictive permissions were set at all. A separate TOCTOU race between `makedirs()` and `chmod()` also left a window where directories were world-accessible.

| File Path | Vulnerability Type | CWE | Severity | What Was Changed |
|---|---|---|---|---|
| `joblib/_memmapping_reducer.py` (line 222) | Incorrect Permission Assignment for Critical Resource | CWE-732 | High | Added `mode=FOLDER_PERMISSIONS` (0o700) to `os.makedirs()` when creating temp directories in `/dev/shm`, preventing world-readable access on shared memory filesystem |
| `joblib/_memmapping_reducer.py` (line 442) | TOCTOU Race Condition in Temporary Directory Creation | CWE-367 | High | Replaced separate `os.makedirs()` + `os.chmod()` with atomic `os.makedirs(mode=FOLDER_PERMISSIONS)`, eliminating race window where directory is accessible with default permissions |

---

*Additional lower-severity findings were identified during this review and can be provided in follow-up PRs if desired.*
