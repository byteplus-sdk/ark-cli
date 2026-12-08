# Environment and route diagnosis

Use this read-only command to inspect the effective deployment environment,
Region, representative OpenTOP and runtime routes, and development headers:

```bash
arkcli --env <prod|stg> doctor env --format json
```

`doctor env` does not refresh credentials, access business networks, write files,
or start subprocesses. It is not Client Preview and does not register
`--dry-run`.

## Region and runtime rules

- Profiles support `ap-southeast-1` and `eu-west-1`; there is no root-level
  `--region` override.
- OpenTOP service and signing Region follow the selected profile and env.
- EU does not imply an `ark.eu-west.*` runtime host. MA/public runtime keeps the
  configured AP Southeast endpoint and must not be rewritten from Region.
- Existing lane / PPE inputs remain the only development-routing inputs. Do not
  invent another environment variable or automatically add a `ppe_` prefix.

A route with `supported=false` is not configured for the current scope. Do not
retry with another Region, product, or PROD endpoint. Local DNS, TLS, proxy, or
HTTP observations alone do not establish target-environment reachability or the
actual downstream instance.
