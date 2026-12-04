# vprofile-helm

## Kubernetes Secret

Before syncing the application, ensure a Kubernetes Secret named
`vprofile-secrets` exists in the same namespace as the workloads (`vprofile`
in the default Argo CD configuration). The Secret must contain these keys:

- `DB_USERNAME`
- `DB_PASSWORD`
- `RABBITMQ_USERNAME`
- `RABBITMQ_PASSWORD`

Set `existingSecret` in the Helm values if you use a different Secret name.
Keep credential values out of Git and Helm values.

If you enable `dockerregistry.enabled`, create a separate
`kubernetes.io/dockerconfigjson` Secret named `docker-registry` in the same
namespace for image pulls.
