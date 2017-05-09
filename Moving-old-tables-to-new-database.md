# First step, create a backup file

From the Windows command line run this approximate code. You may need to change the path:

```bash
pg_dump --port=5432 --username=postgres columbiaBike > D:/junk/columbiaBikeOld.dump
```

# Second step, rename current database

In command line Windows:

```bash
psql
```

Then at new, psql command prompt:

```bash
ALTER DATABASE "columbiaBike" RENAME TO "columbiaBike_old"; 
```