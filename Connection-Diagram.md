Approzium connection sequence
```
                                                                              +----------+
                                                                              | psycopg2 |
                                                                              +---+--^---+
                                                          +---------+             |  |
┌───────┐        ┌─────────────┐          +-----+         |Approzium|         +---v--+---+         +----------+
│ Vault │        │Authenticator│          | STS |         |   SDK   |         |  libpq   |         |    DB    |
└───────┘        └─────────────┘          +-----+         +----+----+         +----------+         +----------+
                                                               |
                                                  AssumeRole   |
                                             +-----------------+-------------------+
                                             |     IAM role                        |
                                             |    temp creds                       |
                                             v-----------------v                   |
                                                               |                   |
                                                               |                   |        DBUser
                                                               +                   +---------------------v
                                                            compute                                      |
                                                      GetCallerIdentity                    MD5 salt      |
                                                             (GCI)                 +---------------------+
                                                               +                   |
                                                               |       MD5 salt    |
                                                               +-------------------+
                                                 MD5 salt      |
                                                   GCI         |
           IAM role     +--------------------------------------+
            DBName      |
            DBUser      |     Execute GCI
     +------------------+--------------------+
     |                                       |
     |                         IAM role      |
     |                  v--------------------+
     |                  |
     |                  |
     |                  +
     |            verify service
     |                  +
     |                  |
     |    Plaintext     |
     |    password      |
     +------------------+
                        |
                        |
                        +
                  compute hash
                        +
                        |
                        |                hash
                        +------------------------------------v
                                                             |
                                                             |         hash
                                                             +-------------------------------------------+
                                                                                                         |
                                                                                                         |✅
                                                                                    +--------------------+
                                                                                    |
                                                                              +-----v-----+
                                                                              |  Psycopg2 |
                                                                              | connection|
                                                                              |   object  |
                                                                              +-----------+

```