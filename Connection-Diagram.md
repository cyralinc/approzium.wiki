Approzium connection sequence
```
                                                                            +----------+
                                                                            | psycopg2 |
                                                                            +---+--^---+
                                                        +---------+             |  |
+-----+        +-------------+          +-----+         |Approzium|         +---v--+---+         +----------+
|Vault|        |Authenticator|          | STS |         |   SDK   |         |  libpq   |         |    DB    |
+-----+        +-------------+          +-----+         +----+----+         +----------+         +----------+
                                                             |
                                                             |
                                                    instance Metadata call
                                                        (get IAM ARN)
                                                             |
                                        AssumeRole(IAM ARN)  |
                                           +-----------------+-------------------+
                                           |                                     |
                                           |  get temp creds                     |
                                           v-----------------v                   |
                                                             |                   |
                                                             |                   |        DBUser
                                                             +                   +---------------------v
                                                           sign                                        |
                                                    GetCallerIdentity with temp creds   Challenge      |
                                                           (GCI)                 +---------------------+
                                                             +                   |
                                                             |      Challenge    |
                                                             +-------------------+
                                               Challenge     |
                                                DBHost       |
                                                DBUser       |
                                              signed GCI     |
                                           claimed IAM ARN   |
                      +--------------------------------------+
    claimed IAM ARN   |
         DBHost       |
         DBUser       |  Execute signed GCI
   +------------------+--------------------+
   |                                       |
   |                      actual IAM ARN   |
   |                  v--------------------+
   |                  |
   |                  |
   |                  +
   |            verify service 
   |     (claimed IAM == actual IAM)
   |                  +
   |                  |
   |    Plaintext     |
   |    password      |
   +------------------+
                      |
                      |
                      +
                  compute 
          challenge response (hash)
                      +
                      |
                      |                hash
                      +-------------------------------------v
                                                            |
                                                            |         hash
                                                            +------------------------------------------+
                                                                                                       |
                                                                                                       |✅
                                                                                  +--------------------+
                                                                                  |
                                                                            +-----v------+
                                                                            |  Psycopg2  |
                                                                            | connection |
                                                                            |   object   |
                                                                            +------------+
                                                                                  |
                                                            +---------------------+
                                                            |
                                                            v
```