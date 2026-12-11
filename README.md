# Egregon ProtocolAdapter examples

Learn to build your own managed network connection, not just install somebody else's integration.

A `ProtocolAdapter` runs an ordinary server or proxy image. **Your implementation owns the protocol, upstream authentication and permitted upstream operations.** Egregon owns the workload, published Service, configuration inputs and the network admission associated with the native `use` permission. A consumer uses its normal HTTP or SSH client; it does not receive the upstream credential.

| Example | Start here | What you can change |
| --- | --- | --- |
| [HTTP header injection](http-header/) | `http-header/adapter.yaml` | The Envoy listener, fixed HTTPS upstream, credential header and routing. |
| [SSH fixed upstream](ssh-fixed-upstream/) | The Lua handler at the top of `ssh-fixed-upstream/adapter.yaml` | How a connection chooses its trusted destination, account and credential. |
| [AWS SigV4](aws-sigv4/) | `aws-sigv4/adapter.yaml` | How a fixed-service adapter removes caller signatures and signs requests with its own selected credentials. |

These examples reuse stock Envoy and SSHpiper. Creating an adapter does not require writing a TLS or SSH implementation. The complete configuration and custom handler are visible in the example directory; there is no shared installer or hidden template import. A different protocol can use your own image with the same Egregon resource contract.

## Before running an example

You need an Egregon Workspace, a native kubeconfig for it, permission to create the shown resources and use their inputs, and an upstream service you control. `integrations` is an example namespace: create it or replace it consistently. A physical Kubernetes kubeconfig is not the native Workspace kubeconfig.

Read the example's README and edit a local copy before applying anything. `*.local.yaml` is ignored. Secret examples contain placeholders, not usable credentials. Prepare credentials through your trusted operator process; never commit them or send them to an agent in chat.

Configuration and authorization are different:

1. The author chooses the upstream and the credential the adapter may use.
2. `network_policy.external` permits the adapter's required destinations.
3. The consumer receives `get` and `use` on that particular ProtocolAdapter.
4. The upstream account determines which operations ultimately succeed.

`use` grants access from a consumer's Sandbox. Participants sharing a Sandbox share that network boundary. Do not publish these credential-bearing frontends outside Egregon's protected boundary.

## Adding an example

Add a descriptive directory and a row to the table above. Keep the runnable resource declarations, program/configuration, and instructions together. Explain the exact points an author should edit, the credentials contract, how to try it and how to remove only the example's resources. Use placeholders for installation-specific values and preserve upstream certificate/host-key verification. If a custom image is needed, include its source and build instructions.

This repository is a learning collection, not the authoritative catalogue of installed adapters. Its starting HTTP/SSH configurations were adapted from the platform guide at `zefir01/ai-platform@140dc52569a2efa32374283c96556a7989476589`. Ready consumer templates remain owned by [egregon-bootstrap-templates](https://github.com/zefir01/egregon-bootstrap-templates).

For agents, teams and workflows, see [template-examples](https://github.com/egregon-platform/template-examples). To expose functions rather than a raw protocol connection, see [mcp-examples](https://github.com/egregon-platform/mcp-examples).
