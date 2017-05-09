# First step, create a backup file

From the Windows command line run this approximate code. You may need to change the path:

```bash
pg_dump --port=5432 --username=postgres columbiaBike > D:/junk/columbiaBikeOld.dump
```