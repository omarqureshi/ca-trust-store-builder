# environments/

One directory per environment. Each contains relative symlinks to the
certificates that environment trusts, pointing into `../../ca-certificates/`
or `../../additional/`:

    environments/
      production/
        amazon-root-ca-1-8ecde688.pem -> ../../ca-certificates/amazon-root-ca-1-8ecde688.pem
        internal-ca.pem               -> ../../additional/internal-ca.pem
        endpoints                     (optional)

Manage the links with `bin/trust-store link|unlink <env> <pattern>...` (or
plain `ln -s`), then `bin/trust-store build <env>` to produce the CA file.

`endpoints` is an optional list of `host[:port]` lines (`#` comments allowed)
that `bin/trust-store verify <env>` connects to, to prove the environment's
trust store is sufficient for the third-party APIs it calls.
