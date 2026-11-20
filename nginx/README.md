# HTTPS proxy

Provide a trusted TLS certificate and private key before starting Compose. By
default, Compose reads `nginx/certs/fullchain.pem` and `nginx/certs/privkey.pem`.
Alternatively, set `TLS_CERT_FILE` and `TLS_KEY_FILE` to absolute paths on the
Docker host. The certificate must match the hostname (or IP address) used by
clients, and its issuing CA must be trusted by their browsers. Keep the private
key outside version control and restrict access to it.

Build the Girder 3.2.18 image from the checked-out source with
`docker compose build girder`. The Girder web client must be rebuilt whenever
`nginx/girder.cfg` changes.

Before switching an existing Girder 5 installation to Girder 3, back up its
database and assetstore. Database compatibility across this downgrade has not
been established; use a separate database until it has been verified.

Start the services with `docker compose up -d`. The frontend is available at
`https://<host>/` and Girder is available through Nginx at
`http://<host>:8080/`.
Restrict inbound port 8080 to approved client IPs with the AWS security group.
Girder traffic on port 8080 is plain HTTP, so credentials and session tokens are
not encrypted in transit; prefer an HTTPS load balancer if clients cross an
untrusted network. MongoDB remains bound to host loopback only, and the
frontend and backend also communicate over the private Compose network.
Configure the security group to allow HTTPS on port 443 and only the intended
source IPs on port 8080.

Girder and the frontend use separate browser sessions, so sign in separately to
each interface. If the browser previously accessed Girder directly on this
host, remove the old `girderToken` cookie with path `/`; it can otherwise be
sent to the frontend until it expires.

After replacing or renewing the certificate, recreate Nginx so file bind mounts
pick up the new files: `docker compose up -d --no-deps --force-recreate nginx`.