# additional/

Certificates that are not in the Amazon Linux 2 bundle and are managed by
hand: private/internal CAs, a partner's CA, a root that AL2 has not picked up
yet.

- One certificate per file, PEM encoded, named `<something-descriptive>.pem`.
- Regular files only (no symlinks).
- Nothing here is trusted until an environment links it:
  `bin/trust-store link <env> <name>`.

`bin/trust-store check` validates every file in this directory.
