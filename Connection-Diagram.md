Approzium connection sequence
```
                                                                            +----------+
                                                                            | psycopg2 |
                                                                            +---+--^---+
                                                        +---------+             |  |
+-----+         +-----+         +-------------+         |Approzium|         +---v--+---+         +----------+
|Vault|         | STS |         |Authenticator|         |   SDK   |         |  libpq   |         |    DB    |
+-----+         +-----+         +-------------+         +----+----+         +----------+         +----------+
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
            IAM role+DBname+DBuser               GCI         |
   v------------------------------------+--------------------+
   |                                    |
   |                     Execute GCI    |
   |               v--------------------+
   |               |
   |               |      IAM role
   |               +--------------------+
   |                                    |
   |                                    |
   |                                    +
   |                              verify service
   |                                    +
   |                                    |
   |         Plaintext password         |
   +------------------------------------>
                                        |
                                        |
                                        +

```