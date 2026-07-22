# ctf-app

Kustomize manifests for `ctf-app`.

## Layout

- `base/`: environment-independent Kubernetes resources.
- `overlays/v1.0/`: public, buildable example overlay for version `v1.0`.

## Secret handling

Do not commit real secret files or environment-specific private values. Keep actual credentials, private registry addresses, fixed NodePort values, and internal paths in a private overlay, CI/CD variables, SealedSecret, or ExternalSecret.

The `v1.0` overlay intentionally uses `replace-me` values so the example remains safe to publish.
