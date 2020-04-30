Inevitably I'll run into issues with trying to support sqlite's lack of alter column support, and I'll probably forget what I did last time. This migration script is a great example: https://github.com/natlas/natlas/blob/master/natlas-server/migrations/versions/09ac195ca9c7_better_agent_config_control.py

It also shows how to backfill default column data into records of a table by doing `op.execute` for each new column.

## Oops you deleted tags and scope but left the relationships behind
```
flask shell
meta = db.metadata
for table in meta.sorted_tables:
    if str(table) == 'scopetags':
        db.session.execute(table.delete())
db.session.commit()
```