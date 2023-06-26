This is a proposal on how KUKSA.val applications/libraries in the long run shall handle TLS. The background is that names as of today are a bit inconsistent

## Server/Databroker

* Default config (default config file and/or default arguments as stored in GitHub) shall NOT be usable.
* To use an insecure connection an argument `--insecure` or similar must be added
* To use a secure connection Server key/pem must be given.
* Mutual authentication not supported


Argument | Comment | Server | Server Default | Client | Client Default | Repository Example File
---------|---------|--------|----------------|--------|----------------|-------
`no-tls` | If set an insecure connection shall be used | Yes | False | No | N/A | -
`tls-cert` | Path to server certificate/chain | Yes | None | No | N/A | Server.pem 
`tls-private-key` | Path to server private key | Yes | None | No | N/A | Server.key 
`tls-ca-cert` | Path to root CA certificate | No | N/A | Yes | None | CA.pem 
`tls-server-name` | Name of server to be used by client in server host name validation | No | N/A | Yes | None | - 

## Proposed Changes

* Align naming ( do not care about background compatibility on master)
* Remove all support of client certs in code - we anyway will not support it in the next years
* Change default of --insecure in Databroker
