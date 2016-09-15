### Show constraints for Table
```
select conrelid::regclass AS table_from, conname, pg_get_constraintdef(c.oid)
from   pg_constraint c
where conrelid='papers'::regclass::oid;
```



### Disable/Enable constraints
```
ALTER TABLE public.papers

ALTER TABLE mytable DISABLE TRIGGER ALL
ALTER TABLE mytable ENABLE TRIGGER ALL
```