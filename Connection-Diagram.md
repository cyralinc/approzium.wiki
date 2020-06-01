Vanilla Psycopg2 connection sequence
```
+----------+
| psycopg2 |
+---+--^---+
    |  |
+---v--+---+         +----------+
|  libpq   |         |    DB    |
+----+-----+         +----------+
     |
     |        user
     +---------------------v
                           |
            MD5 salt       |
     v---------------------+
     |
     |        hash
     +--------------------->✅️
```

Approzium connection sequence