Suggested sizing:

     VM RAM    shared_buffers    effective_cache_size    work_mem
    ━━━━━━━━  ━━━━━━━━━━━━━━━━  ━━━━━━━━━━━━━━━━━━━━━━  ━━━━━━━━━━
      16 GB              4 GB                   10 GB       16 MB
    ────────  ────────────────  ──────────────────────  ──────────
      32 GB              8 GB                   24 GB    16–32 MB
    ────────  ────────────────  ──────────────────────  ──────────
      64 GB             16 GB                   48 GB       32 MB

```
  shm_size: 6g   # 10g is also safe, but probably unnecessary

  command:
    - "postgres"
    - "-c"
    - "shared_buffers=4GB"
    - "-c"
    - "effective_cache_size=8GB"
    - "-c"
    - "work_mem=16MB"
    - "-c"
    - "maintenance_work_mem=1GB"
    - "-c"
    - "autovacuum_work_mem=256MB"
    - "-c"
    - "huge_pages=try"
```