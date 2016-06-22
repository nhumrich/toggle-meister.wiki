Writing your own slave service to front the meister? Here are some queries to get you started. We use postgres
 if that matters at all.
Everything not currently listed/shown is very basic crud.

# Environments
## Table
```python
Table('environments', metadata,
  Column('name', type_=String(40)),
)
```


# Features
##Table
```python
Table('features', metadata,
  Column('name', type_=String(50), unique=True),
  Column('prefix', type_=String(10)),
)
```


# Toggles
## Table

```python
Table('toggles', metadata,
 Column('feature', String(50)),
 Column('env', String(40)),
 Column('state', String(5))
)
```
## Get all toggles for user
```python
query = db.toggles.select()\
        .where(db.toggles.c.env == env)\
        .where(db.toggles.c.feature.in_(list_of_features))
```

## Get ALL toggles with state
```sql
 SELECT
  environments.name as env,
  features.name as feature,
  CASE WHEN toggles.state IS NULL THEN 'OFF'
    ELSE toggles.state
    END as state
FROM environments
CROSS JOIN features
LEFT OUTER JOIN toggles ON feature = features.name AND env = environments.name;
```