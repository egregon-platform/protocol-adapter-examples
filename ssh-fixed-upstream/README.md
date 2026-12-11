# Build an SSH adapter with SSHpiper

**Learning goal:** implement a trusted SSH connection policy without distributing an upstream private key to each agent.

`adapter.yaml` contains a ConfigMap with the **complete Lua handler**, followed by the ProtocolAdapter that runs stock SSHpiper. Start reading at `sshpiper_on_noauth`: this is the author-controlled part of the connection.

## What the handler does

For every new connection it reads `known_hosts` and `private_key` from the upstream Secret's mounted directory. Missing or empty inputs refuse the connection. It returns a fixed destination, the upstream user `diagnostics`, the verified host keys and the upstream credential. It never returns a key to the client. The frontend username does not select another upstream account.

To make your own adapter, change the destination/user in this handler and the matching egress rule. To use a different credential mechanism, change both the Secret contract and the handler's return value; merely renaming a Secret is not enough. Keep destination and account selection under trusted configuration, not arbitrary client input.

## Two different keys, two checks

- **Frontend host key:** identifies this adapter to its clients. The operator creates it and publishes only its public half/fingerprint to consumers.
- **Upstream login key and known_hosts:** authenticate the adapter to the remote server and verify that server's identity.

`secrets.example.yaml` documents both Secret shapes, with placeholders only. Real private keys must stay in the operator's secure storage and the selected Secrets. Do not commit them, put them in command arguments, or ask an agent to paste them into a conversation.

## Configure and start

1. Copy `adapter.yaml` to `adapter.local.yaml`. Replace `prod.example.org`, `diagnostics`, the namespace and names as appropriate. The destination must match both the Lua script and `network_policy.external`.
2. Prepare `example-ssh-frontend` with `host_key` and `host_key.pub`, and `example-ssh-upstream` with `private_key` and a **verified** `known_hosts` entry. The remote account/key must already be authorized by the upstream administrator.
3. Apply the example to your native Egregon Workspace:

   ```sh
   kubectl apply -f adapter.local.yaml
   kubectl -n integrations get protocoladapter example-ssh -o yaml
   ```

The script is projected as a file. It is also an environment input so that editing the script rolls the process. The public frontend key is an environment input for the same reason: a frontend-key change requires replacement. The upstream key and known_hosts are read afresh for each connection.

## Use it from a consumer Sandbox

Bind a native Role granting `get` and `use` on ProtocolAdapter `example-ssh` to the intended consumer. These rights do not grant reading its Secrets. Obtain the frontend public key/fingerprint from the trusted operator publication for the **current** adapter lifetime.

```sh
SSH_HOST=$(kubectl -n integrations get protocoladapter example-ssh \
  -o jsonpath='{.status.service.dns_name}')
ssh-keygen -lf example-ssh.pub
# Compare the fingerprint with the trusted publication before continuing.
printf '%s %s\n' "$SSH_HOST" "$(cat example-ssh.pub)" > example-ssh.known_hosts
ssh -o StrictHostKeyChecking=yes \
  -o UserKnownHostsFile=example-ssh.known_hosts \
  "diagnostics@$SSH_HOST" 'uptime'
```

Use a command allowed on your chosen upstream. Never replace verification with `StrictHostKeyChecking=no` or trust an unchecked `ssh-keyscan` response. The frontend intentionally accepts clients admitted by the ProtocolAdapter network boundary: do not expose it as a public unauthenticated SSH gateway.

`use` is not command-level authorization. The upstream account's privileges determine which commands work. Use a suitably restricted account. Rotating credentials or changing network admission does not promise to terminate all already established sessions instantly.

## Cleanup

```sh
kubectl delete -f adapter.local.yaml
```

This removes the example's ConfigMap and ProtocolAdapter through their normal lifecycle. Delete only your unshared example grants and Secrets separately. Do not delete other users' keys, remove finalizers, or delete a shared namespace.
