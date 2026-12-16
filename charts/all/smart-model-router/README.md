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
> Each user must generate their own MaaS API key and provide it
> during the Validated Pattern setup.
>
> **The API key is not included in the repository.**

**Required steps:**

1. Generate a valid **MaaS API key**.
2. Review the `values-secret.yaml.template` file.
3. Provide the API key through the configured secret-loading process.
4. Ensure the credential is available in Vault.

The External Secrets Operator retrieves the credential from Vault
and creates the `smart-router-maas-credentials` Kubernetes Secret
in the `smart-model-router` namespace.

> [!CAUTION]
> **Never commit actual API keys or populated secret files to Git.**

Replace the placeholder MaaS and classifier URLs and retain TLS
verification wherever possible.

