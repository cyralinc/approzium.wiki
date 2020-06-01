```

Approzium connection sequence
```
                                                            +----------+
                                                            | psycopg2 |
                                                            +---+--^---+
                                        +---------+             |  |
+-----+         +-------------+         |Approzium|         +---v--+---+         +----------+
| STS |         |Authenticator|         |   SDK   |         |  libpq   |         |    DB    |
+-----+         +-------------+         +----+----+         +----------+         +----------+
                                             |
                   AssumeRole request        |
   v-----------------------------------------+-------------------+
   |                                                             |
   |           IAM role temp credentials                         |
   +-----------------------------------------v                   |
                                             |                   |
                                             |                   |        user
                                             +                   +---------------------v
                                          compute                |                     |
                                    GetCallerIdentity                   MD5 salt       |
                                           (GCI)                 +---------------------+
                                             |                   |
                                             |       MD5 salt    |
                                             +--------------------
                               MD5 salt      |
         Execute GCI             GCI         |
   v-----------------------------------------+
   |
   |      IAM role
   +--------------------+
                        |
                        +
                  verify service
                        +
                        |
                        |
                        +

```