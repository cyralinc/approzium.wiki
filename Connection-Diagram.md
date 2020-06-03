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
                                                    GetCallerIdentity with temp creds    MD5 salt      |
                                                           (GCI)                 +---------------------+
                                                             +                   |
                                                             |       MD5 salt    |
                                                             +-------------------+
                                               MD5 salt      |
                                              Repo Host      |
                                              signed GCI     |
                                                DBUser       |
                                           claimed IAM ARN   |
                      +--------------------------------------+
         RepoHost     |
    claimed IAM ARN   |
          DBUser      |  Execute signed GCI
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
        hash(hash(user, salt), password)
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