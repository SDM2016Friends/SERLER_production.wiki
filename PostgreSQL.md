### Show constraints for Table
```
select conrelid::regclass AS table_from, conname, pg_get_constraintdef(c.oid)
from   pg_constraint c
where conrelid='papers'::regclass::oid;
```
### Disable/Enable constraints
```
alter table TableName nocheck CONSTRAINT ConstraintName
alter table TableName check CONSTRAINT ConstraintName
```