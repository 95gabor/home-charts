# music-assistant

![Version: 1.0.1](https://img.shields.io/badge/Version-1.0.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.11.3](https://img.shields.io/badge/AppVersion-2.11.3-informational?style=flat-square)

A Helm chart for the Music Assistant server on Kubernetes

## Chart Repo

Add the following repo to use the chart:

```bash
helm repo add home-charts https://95gabor.github.io/home-charts
helm repo update
```

### Installation

- Install/upgrade in a namespace (using local chart directory):

```bash
helm upgrade --install music-assistant . \
  -n music-assistant --create-namespace \
  -f values.yaml
```

- Or install from a chart repository:

```bash
helm upgrade --install music-assistant home-charts/music-assistant \
  -n music-assistant --create-namespace \
  -f values.yaml
```

- Uninstall:

```bash
helm uninstall music-assistant -n music-assistant
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` | Affinity rules for pod scheduling |
| certificate | object | See `values.yaml` | TLS certificate configuration via cert-manager |
| certificate.additionalHosts | list | `[]` | Additional hostnames to include in the certificate (SAN entries) |
| certificate.annotations | object | `{}` | Annotations to add to the Certificate resource |
| certificate.domain | string | `"music.example.com"` | Primary domain name for the TLS certificate |
| certificate.duration | string | empty | Certificate validity duration (e.g., "2160h" for 90 days) |
| certificate.enabled | bool | `false` | Enable automatic TLS certificate management using cert-manager |
| certificate.issuer | object | See `values.yaml` | Certificate issuer configuration |
| certificate.issuer.group | string | empty | API group of the issuer resource |
| certificate.issuer.kind | string | empty | Kind of the issuer resource (Issuer or ClusterIssuer) |
| certificate.issuer.name | string | empty | Name of the issuer resource |
| certificate.privateKey | object | `{}` | Private key configuration |
| certificate.renewBefore | string | empty | Time before certificate expiry to start renewal (e.g., "720h" for 30 days) |
| certificate.secretName | string | `"music-assistant-tls"` | Kubernetes secret name where the TLS certificate will be stored |
| certificate.usages | list | `[]` | Certificate key usages |
| dnsPolicy | string | `ClusterFirstWithHostNet` with `hostNetwork`, otherwise `ClusterFirst` | DNS policy for the pod |
| env | list | `[]` | Additional environment variables |
| extraVolumeMounts | list | `[]` | Extra volume mounts for the container (music folders go under `/media`) |
| extraVolumes | list | `[]` | Extra volumes for the pod, for example a music library |
| fullnameOverride | string | empty | Override the full name of the chart |
| hostNetwork | bool | `true` | Use the network of the node. Music Assistant needs it to discover players (mDNS, uPnP) and to stream to most of them; the namespace then has to allow privileged pods. Without it only players that are reached over a single connection work (Sendspin with a manual IP address, for example) |
| image | object | See `values.yaml` | Image configuration for the Music Assistant server |
| image.digest | string | `"sha256:76c2bbd2aad8557a600a68861ab917f5cbe181daf041500a77a3e6481628744c"` | Multi-arch digest for 2.11.3 (takes precedence over tag/appVersion; clear it when setting `image.tag`) |
| image.pullPolicy | string | `"IfNotPresent"` | Image pull policy (IfNotPresent, Always, Never) |
| image.repository | string | `"ghcr.io/music-assistant/server"` | Container image repository |
| image.tag | string | empty | Container image tag (overrides chart appVersion if set) |
| imagePullSecrets | list | `[]` | Image pull secrets for private registries |
| ingress | object | See `values.yaml` | Ingress configuration. A new server lets the first visitor create the admin account: finish the setup before exposing it |
| ingress.annotations | object | `{}` | Ingress annotations |
| ingress.className | string | empty | Ingress class name |
| ingress.enabled | bool | `false` | Enable ingress resource creation |
| ingress.hosts | list | `[]` | Ingress hosts |
| ingress.tls | list | `[]` | TLS configuration for ingress |
| logLevel | string | `"info"` | Log level (critical, error, warning, info, debug) |
| nameOverride | string | empty | Override the name of the chart |
| nodeSelector | object | `{}` | Node selector for pod placement |
| persistence | object | See `values.yaml` | Persistence configuration for `/data` (library, accounts, provider logins, cache) |
| persistence.accessMode | string | `"ReadWriteOnce"` | Access mode for the persistent volume |
| persistence.existingClaim | string | empty | Use an existing claim instead of creating one |
| persistence.size | string | `"5Gi"` | Size of the persistent volume claim |
| persistence.storageClass | string | empty | Storage class for the PVC (empty = default storage class). Prefer block storage, the data is SQLite |
| podAnnotations | object | `{}` | Pod annotations |
| podLabels | object | `{}` | Pod labels |
| podSecurityContext | object | See `values.yaml` | Pod security context |
| priorityClassName | string | empty | Priority class of the pod |
| resources | object | See `values.yaml` | Resource limits and requests. Upstream asks for at least 2 GB of memory |
| resources.limits.memory | string | `"2Gi"` | Memory limit for the container |
| resources.requests.cpu | string | `"200m"` | CPU request for the container |
| resources.requests.memory | string | `"768Mi"` | Memory request for the container |
| securityContext | object | See `values.yaml` | Security context for the container. The image runs as root, but needs no capabilities |
| service | object | See `values.yaml` | Service configuration (web interface and API) |
| service.annotations | object | `{}` | Service annotations |
| service.externalTrafficPolicy | string | empty | External traffic policy (Cluster or Local), only for NodePort and LoadBalancer |
| service.loadBalancerIP | string | empty | Address to request from the load balancer |
| service.port | int | `8095` | Service port number |
| service.type | string | `"ClusterIP"` | Kubernetes service type (ClusterIP, NodePort, LoadBalancer) |
| timezone | string | `"Europe/Budapest"` | Timezone (IANA timezone database name) |
| tolerations | list | `[]` | Tolerations for pod scheduling |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.16.1](https://github.com/norwoodj/helm-docs/releases/v1.16.1)
