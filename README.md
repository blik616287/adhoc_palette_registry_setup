# palette_registries

Reconciles the set of pack/helm/OCI registries available inside a Palette
tenant. Registries are tenant-scoped, so this must be run once per tenant
that needs them.

## Usage

```bash
export PALETTE_TENANT_NAME=isc
export PALETTE_TENANT_ADMIN=marty@insightsoftmax.com
export PALETTE_TENANT_PASSWORD='...'
export PALETTE_ECR_ACCESS_KEY=AKIA...
export PALETTE_ECR_SECRET_KEY=...
ansible-playbook playbook.yml
```

Set `PALETTE_BASE_URL` if your Palette install isn't at
`https://palette.isc-spectro-dev.click`. The tenant URL is derived by
prefixing `<tenant>.` to it.

### Custom catalogue

The default catalogue in `inventory/group_vars/all.yml` provisions the
Palette Registry (ECR, `production`), Palette Community Registry (ECR,
`community`), and Bitnami Helm. To use a different set, pass your own:

```yaml
# registries.custom.yml
palette_registries:
  - name: "Our Harbor"
    kind: oci
    sub_kind: basic
    endpoint: "https://harbor.example.com"
    base_content_path: "palette-packs"
    is_private: true
    provider_type: "pack"
    credentials:
      type: basic
      username: robot$palette
      password: "{{ lookup('env', 'HARBOR_PASSWORD') }}"
```

```bash
ansible-playbook playbook.yml -e @registries.custom.yml
```

## Idempotency

The playbook lists existing registries first and skips any entry whose
`(kind, name)` already matches. Re-running is safe.

## Supported registry kinds

| kind  | sub_kind | credentials.type             |
|-------|----------|------------------------------|
| oci   | ecr      | `secret`, `sts`, `pod-identity` |
| oci   | basic    | `basic`, `noAuth`            |
| helm  | (n/a)    | `basic`, `noAuth`            |
| pack  | (n/a)    | `basic`                      |

## What this does NOT do

- Update / re-configure existing registries (delete + re-run if you need to)
- Create system-level registries (requires `/system` console privileges)
- Provision registry credentials in a secret manager
- Push packs — just registers the registry so Palette can discover them

## License

[MIT](LICENSE) © 2026 Martin Forde <mforde84@gmail.com>, [Blik Labs](https://bliklabs.com).
