# Build an HTTP adapter with Envoy

**Learning goal:** turn an API that requires a secret header into an Egregon-managed connection. The caller chooses a path and request body, but cannot choose the upstream or supply the adapter's credential.

`adapter.yaml` contains the entire program configuration in `spec.args`: the Envoy cluster, TLS verification, listener, credential-injection filter, route and health listener. No external Jsonnet library is needed. The image is stock Envoy pinned by digest.

## Read and modify the implementation

Find these fields in `adapter.yaml`:

- `clusters[].load_assignment`: the actual destination and port.
- `transport_socket`: the server name, trusted CA and SAN check. Keep all of them aligned with your destination.
- `credential_injector`: the header is `X-API-Key`, sourced from `CLOUD_AUTHORIZATION`. `overwrite: true` prevents a client-supplied value from replacing this identity. A missing credential is not anonymous access.
- `route_config`: the fixed cluster and rewritten HTTP Host. The wildcard here matches requests **to this frontend**; it does not let clients select arbitrary upstream servers.
- `spec.env`: the native Secret and exact key to deliver to Envoy.
- `network_policy.external`: the same upstream host and port, not unrestricted Internet egress.

To adapt it to an Authorization header, change `header` to `Authorization` and store the complete value, such as `Bearer …`, in the selected Secret key. The adapter does not prepend `Bearer`. For different request processing, modify the Envoy filter/route configuration here; you do not need to change Egregon.

## Configure and start

1. Copy `adapter.yaml` to `adapter.local.yaml`. Replace **every** `inventory.example.org` with the hostname of an HTTPS API you control. Adjust the namespace and resource names consistently. The local Service uses HTTP; only the upstream leg is HTTPS.
2. Create the `inventory-api-key` Secret in that namespace using your credential-management process. `secret.example.yaml` documents its shape: key `api_key` contains the exact header value, without a trailing newline. Do not apply the placeholder as a real credential.
3. Apply the configured resource to your native Workspace:

   ```sh
   kubectl apply -f adapter.local.yaml
   kubectl -n integrations get protocoladapter inventory-http -o yaml
   ```

Wait for the current generation's inputs, network and execution conditions. These conditions do not establish that the remote API accepts your credential.

## Give a consumer access

The consumer needs this native Role rule, bound to its actual identity or group:

```yaml
apiGroups: [egregon.ai]
resources: [protocoladapters]
resourceNames: [inventory-http]
verbs: [get, use]
```

This is not a grant to read the Secret. Use your installation's ordinary Role/RoleBinding procedure; do not substitute a broad network exception.

From the authorized consumer's Sandbox:

```sh
API_HOST=$(kubectl -n integrations get protocoladapter inventory-http \
  -o jsonpath='{.status.service.dns_name}')
curl --fail --show-error "http://$API_HOST/YOUR_READ_ONLY_PATH"
```

Choose a real read-only path supported by your API. Do not pass Authorization or read the credential in the consumer. Resolve the address again after adapter recreation; it belongs to that resource lifetime.

## Updates and cleanup

Changing the environment Secret causes managed Pod replacement. In-flight connections have their protocol's own lifetime; credential rotation is not a promise of immediate cancellation of every request.

When finished, delete the resource you created, and remove your example-specific grant and Secret only if they are unshared:

```sh
kubectl delete -f adapter.local.yaml
```

Do not force-remove finalizers or delete the namespace to clean up a single shared example.
