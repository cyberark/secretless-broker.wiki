## TLS Support for Database Handlers

### General approach
+ Extract sslmode params from credentials into backend connection options
+ Dial backend to get net.Conn
+ Default to insecure connection, regardless of support
+ Ensure client TLS requirements match server requirements and support, FAIL if not.
  + Default to insecure connection, regardless of support
  + Use TLS if server demands it
+ Upgrade net.Conn to tls.Conn and use appropriate strategy for sslmode

### Test cases

Given db container services with TLS support and without:
+ each sslmode works or errors as intended
+ happy path to secretless via unix socket, and tcp

### TODO

+ update documentation for each db handler with descriptions of sslmode params in credentials

## MySQL
https://dev.mysql.com/doc/refman/8.0/en/using-encrypted-connections.html#using-encrypted-connections-client-side-configuration

### Handshake

https://dev.mysql.com/doc/internals/en/connection-phase.html

Note that throughout the handshake a sequenceID is maintained which is incremented at every step. This means a handshake with TLS-encryption will have a final sequenceID higher than a plain handshake.

1. Upon initial Dial the server responds to client with capabilities
2. Client creates HandshakeResponse with capabilities in common .e.g TLS
3. To initiate an TLS-encrypted connection the client sends an SSLRequest, a truncated version of HandshakeResponse. See https://dev.mysql.com/doc/internals/en/connection-phase-packets.html#packet-Protocol::SSLRequest
4. Finally, client sends HandshakeResponse which contains authentication information. See https://dev.mysql.com/doc/internals/en/connection-phase-packets.html#packet-Protocol::HandshakeResponse
5. Deal with Authentication Method Mismatch. See https://dev.mysql.com/doc/internals/en/authentication-method-mismatch.html

### Implementation

support for "ssl-mode" = (
  DISABLED
  PREFFERED
  REQUIRED
  VERIFY_CA
  VERIFY_IDENTITY
)

### OSS libraries

+ https://github.com/go-sql-driver/mysql/blob/master/packets.go#L322-L335

## Postgres:
https://www.postgresql.org/docs/9.1/libpq-ssl.html#LIBPQ-SSL-PROTECTION

### Handshake
https://www.postgresql.org/docs/9.3/protocol-flow.html

1. Upon initial Dial the server waits for the client to issue a StartupMessage; This message includes the names of the user and of the database the user wants to connect to; it also identifies the particular protocol version to be used.
2. To initiate an TLS-encrypted connection, the frontend initially sends an SSLRequest message rather than a StartupMessage
3. The client sends the StartupMessage
4. The server then sends an appropriate authentication request message, to which the client must reply with an appropriate authentication response message.

### Implementation

support for "sslmode" = (
  disable
  allow
  prefer
  require
  verify-ca
  verify-full
)

### OSS libraries

+ https://github.com/lib/pq/blob/master/ssl.go
+ https://github.com/CrunchyData/crunchy-proxy/tree/master/connect