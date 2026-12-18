# ca-trust-store-builder

Builds per-environment CA files for OpenResty (or any other gateway) to verify
third-party APIs against, from the CA certificates shipped with Amazon Linux 2
plus any certificates you manage yourself.

| Path | What it is |
| --- | --- |
| `ca-certificates/` | One PEM per CA, copied from the Amazon Linux 2 docker image. Generated - populated by the **Sync CA certificates** GitHub job, never edited by hand. `SOURCE` records the image digest and package version. |
| `additional/` | Extra certificates managed by hand (internal CAs etc.). |
| `environments/<env>/` | Symlinks to the certificates that environment trusts, from the two directories above. |
| `dist/<env>/ca-bundle.pem` | The built CA file. Not committed. |
| `bin/trust-store` | The tool. Bash; needs `openssl`, and `docker` for `sync` only. |

## Usage

```sh
# What roots does this API chain to?
bin/trust-store find-ca api.stripe.com api.github.com

# Trust them in an environment (patterns are globs on the certificate name)
bin/trust-store link production 'digicert-high-assurance-ev-root-ca*' 'usertrust-ecc*'
bin/trust-store link production internal-ca          # something from additional/
bin/trust-store link staging '*'                     # or simply everything

# Inspect and validate
bin/trust-store certs 'digicert*'     # what is available
bin/trust-store show production       # what an environment trusts
bin/trust-store check                 # broken links, bad or expiring certificates

# Build the CA file (optional - only when you want a bundle)
bin/trust-store build production                     # -> dist/production/ca-bundle.pem
bin/trust-store build -o /etc/openresty/ca.pem production
bin/trust-store build --all

# Prove the bundle is enough for the APIs the environment calls
bin/trust-store verify production api.stripe.com api.github.com
bin/trust-store verify production     # reads environments/production/endpoints
```

Expired certificates are left out of built files with a warning; a broken or
out-of-tree symlink fails `check` and `build`.

## Using the CA file in OpenResty

```nginx
http {
    # cosockets: lua-resty-http, ngx.socket.tcp():sslhandshake(), ...
    lua_ssl_trusted_certificate /etc/openresty/ca-bundle.pem;
    lua_ssl_verify_depth 3;

    server {
        location /upstream/ {
            proxy_pass https://api.example.com/;
            proxy_ssl_trusted_certificate /etc/openresty/ca-bundle.pem;
            proxy_ssl_verify on;
            proxy_ssl_verify_depth 3;
            proxy_ssl_server_name on;
        }
    }
}
```

With lua-resty-http remember `ssl_verify = true`. The file is a plain PEM
bundle, so it also works for Kong (`lua_ssl_trusted_certificate`), Envoy
(`trusted_ca`), HAProxy (`ca-file`), curl (`--cacert`) and so on.

## Keeping `ca-certificates/` up to date

`.github/workflows/sync-ca-certificates.yml` runs weekly (and on demand). It
runs `bin/trust-store sync --update`, which pulls
`public.ecr.aws/amazonlinux/amazonlinux:2`, updates the `ca-certificates`
package inside the container, and splits
`/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` into one file per CA. If
anything changed it opens a pull request listing the added and removed
certificates and whether any environment links a certificate that was removed.

Two repository settings matter:

- *Settings -> Actions -> General -> Allow GitHub Actions to create and
  approve pull requests* must be enabled.
- Pull requests opened with the default `GITHUB_TOKEN` do not trigger other
  workflows, so CI will not run on the sync PR by itself. The PR body carries
  the `check` result; close and reopen the PR (or switch the job to a PAT /
  GitHub App token) if you need CI as a required check.

File names are `<common-name>-<first 8 hex of SHA-256>.pem`, so a name always
refers to exactly one certificate: if a CA is removed or reissued, the
environment symlink breaks and `check` fails rather than trust silently
changing.

To run the sync locally: `bin/trust-store sync` (docker), or
`bin/trust-store sync --bundle /path/to/tls-ca-bundle.pem`.

## Things to know

- A narrow trust store breaks when a provider moves to a different root.
  Link every root `find-ca` reports for an endpoint (providers often
  cross-sign), keep an `endpoints` file per environment, and run `verify`
  on a schedule or before deploys.
- `link <env> '*'` is a snapshot: certificates added by a later sync are not
  linked automatically.
- `find-ca` and `verify` use the machine's `openssl`, not OpenResty's, and
  connect from wherever you run them.
