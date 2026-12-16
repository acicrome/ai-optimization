Smart Model Router Helm Chart
Packages the existing Python/HTML router application with its Namespace, settings/code ConfigMaps, Deployment, Service, and OpenShift Route. The source files are embedded from files/ at render time.

Values parameterize image, replicas, namespace, service/Route, MaaS URL and TLS verification, model identifiers, classifier endpoint/model/timeouts, probes, pod metadata, resources, and the external Secret reference.

MaaS API Key Configuration

The Smart Model Router requires a valid MaaS API key. Users must generate their own API key and provide it during the Validated Pattern setup.

The repository includes a values-secret.yaml.template file defining the required MAAS_API_KEY field. The credential must be securely loaded into Vault before the Smart Model Router can access MaaS.

The External Secrets Operator retrieves the credential from Vault and creates the smart-router-maas-credentials Kubernetes Secret in the smart-model-router namespace.

Actual API keys must never be committed to Git.

Replace the placeholder MaaS and classifier URLs and retain TLS verification wherever possible.
