### Smart Model Router Helm Chart

Packages the existing Python/HTML router application with its Namespace,
settings/code ConfigMaps, Deployment, Service, and OpenShift Route.
The source files are embedded from `files/` at render time.

The Helm chart allows users to customize deployment settings, MaaS connectivity,
model selection, classifier configuration, and Kubernetes resources.

#### ⚙️ Configuration Parameters

Before deploying the Smart Model Router, review and update the following
parameters in `charts/all/smart-model-router/values.yaml` according to your environment.

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| `maas.url` | `https://maas.example.com` | **Required:** Replace with your MaaS API endpoint. |
| `maas.tlsVerify` | `true` | Enable TLS certificate verification. Keep enabled whenever possible. |
| `models.simple` | `publishers/agent/models/gpt-oss-20b` | MaaS model identifier used for simple requests. |
| `models.complex` | `publishers/agent/models/qwen3-32b` | MaaS model identifier used for complex requests. |
| `classifier.url` | `http://llama-predictor.example.svc.cluster.local` | **Required:** Replace with the classifier service endpoint. |
| `classifier.model` | `llama` | Model used for request classification. |
| `classifier.timeoutSeconds` | `8` | Classifier request timeout in seconds. |
| `requestTimeoutSeconds` | `300` | Overall request timeout in seconds. |
| `route.host` | `""` | Optional custom hostname for the OpenShift Route. |
| `image.repository` | OpenShift internal registry | Container image repository. Update if using a different image. |

> [!NOTE]
> The default MaaS and classifier URLs are placeholders and must be replaced.
> Model identifiers must match the models available in your MaaS environment.

#### 🔑 MaaS API Key Configuration

> [!IMPORTANT]
> **A valid MaaS API key is required to use the Smart Model Router.**
>
> Each user must generate and configure their own MaaS API key.
> The credential is **not included in the repository**.

**Required steps:**

1. Generate a valid **MaaS API key**.
2. Store the credential securely in Vault using the following configuration:

   | Parameter | Value |
   |-----------|-------|
   | Secret path | `fake/smart-router-maas-credentials` |
   | Secret field | `MAAS_API_KEY` |
   | ClusterSecretStore | `vault-backend` |
   | Kubernetes Secret | `smart-router-maas-credentials` |
   | Namespace | `smart-model-router` |

3. Ensure that Vault, External Secrets Operator, and the
   `vault-backend` ClusterSecretStore are properly configured.

The Helm chart includes an `ExternalSecret` resource that retrieves
the MaaS API key from Vault and creates the required Kubernetes Secret
in the `smart-model-router` namespace.

> [!CAUTION]
> **Never commit MaaS API keys or populated secret files to Git.**

#### Additional Configuration

Other parameters, including replicas, resource limits, probes,
pod metadata, and service settings, can be customized as needed.

Retain TLS verification wherever possible.
