## running SMTP as root
We need to run SMTP as root because its importing certs from Caddy, which also runs as root.