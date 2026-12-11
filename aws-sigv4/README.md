# Build a request-signing adapter for AWS

This example shows a different author-controlled authentication policy: the proxy **signs** requests, rather than inserting a pre-existing bearer header. The complete Envoy configuration is visible in `adapter.yaml`.

The initial target is the regional AWS STS endpoint in `us-east-1`. It is a fixed-service HTTP adapter, not a generic AWS login mechanism and not a proxy for every AWS protocol.

## Read the filter chain

1. Header mutation removes caller-supplied AWS authentication/signature headers.
2. The buffer filter supplies a complete body for signing; this example has a **16 MiB body limit**.
3. `aws_request_signing` uses the configured service, region, rewritten host and credentials from the adapter's environment.
4. The following check refuses forwarding when no Authorization signature was produced.
5. The fixed upstream cluster verifies HTTPS using the expected server name and trusted CA roots.

To adapt it to another service, change its signing service name, region and upstream consistently, including route Host, TLS SNI/SAN, cluster destination and egress rule. Do not replace this with a caller-provided host or let tool arguments select credentials. Some services/streaming protocols require different signing behavior; the STS configuration does not promise universal compatibility.

## Configure credentials and deploy

Copy `adapter.yaml` to `adapter.local.yaml` and choose your namespace/names. Prepare the Secret shape shown in `secret.example.yaml` through a trusted operator process. For temporary credentials all three AWS fields are required; for credentials without a session token omit that field rather than keeping its placeholder. A compatible CloudAuth producer can manage the same environment layout.

The program does not perform an interactive cloud login or refresh credentials itself. Environment-input changes roll the managed Pod, so new credentials are applied. Do not give these values to the consuming agent.

```sh
kubectl apply -f adapter.local.yaml
kubectl -n integrations get protocoladapter example-aws-sts -o yaml
```

Give the consumer native `get` and `use` on this ProtocolAdapter. From its authorized Sandbox, a read-only first operation is:

```sh
AWS_HOST=$(kubectl -n integrations get protocoladapter example-aws-sts \
  -o jsonpath='{.status.service.dns_name}')
curl --fail --show-error \
  "http://$AWS_HOST/?Action=GetCallerIdentity&Version=2011-06-15"
```

The client passes no AWS credentials or signature. AWS account permissions are still enforced upstream. Do not turn this example into a host/cluster-administration connection or weaken TLS to make a test pass.

Delete your configured adapter and unshared example credentials/grants when finished, using the normal native resource lifecycle.

This explicit manifest was rendered from the existing `envoy-aws-sigv4` consumer and signing library in `zefir01/egregon-bootstrap-templates@9f896c3071b56ac4ef207660d6fcb3aa1bb1f996`. That repository remains the owner of ready consumer schemas; this directory is an editable teaching example.
