### Smart Model Router Helm Chart

Packages the existing Python/HTML router application with its Namespace,
settings/code ConfigMaps, Deployment, Service, and OpenShift Route.
The source files are embedded from `files/` at render time.

Values parameterize image, replicas, namespace, service/Route, MaaS URL
and TLS verification, model identifiers, classifier endpoint/model/timeouts,
probes, pod metadata, resources, and the external Secret reference.

#### 🔑 MaaS API Key Configuration

> [!IMPORTANT]
> **A valid MaaS API key is required to use the Smart Model Router.**
>
> Each user must generate and configure their own MaaS API key
> before using the application.
>
> **The API key is not included in the repository.**

**Required configuration:**

1. Generate a valid **MaaS API key**.
2. Store the credential securely in Vault using:
   - **Secret path:** `fake/smart-router-maas-credentials`
   - **Required field:** `MAAS_API_KEY`
3. Ensure the `vault-backend` ClusterSecretStore is configured and accessible.
4. Ensure the External Secrets Operator is available to synchronize the credential.

The Smart Model Router Helm chart includes an `ExternalSecret` resource
that references the configured Vault backend.

Once the required components are available, the External Secrets Operator
retrieves the credential and creates the Kubernetes Secret
`smart-router-maas-credentials` in the `smart-model-router` namespace.

> [!CAUTION]
> **Never commit MaaS API keys or populated secret files to Git.**

Replace the placeholder MaaS and classifier URLs and retain TLS
verification wherever possible.
