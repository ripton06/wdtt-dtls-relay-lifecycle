# Suggested issue title

DTLS relay workers need connection generation and worker identity

# Issue body

## Summary

WDTT identifies a client installation with `device_id`, but the relay protocol does not identify a specific VPN process launch or an individual worker within that launch.

Only one worker sends `GETCONF`; the remaining workers send WireGuard packets directly. As a result, the server cannot reliably associate every DTLS relay with:

- a device;
- the current VPN launch;
- a unique worker.

After an abrupt network interruption, old DTLS relays may remain alive while a new worker set is created. The server can temporarily count both generations and release the old relays only after an idle timeout.

Source inspection and reproduction were performed against commit:

```text
1ff024899a577cb5db4691e526614619bf5a06a3
```

## Observed behavior

The issue was reproduced with multiple clients using the WDTT protocol:

1. Each client was configured for no more than 27 workers.
2. Two connected clients should therefore produce 54 active relays.
3. After one client reconnected following a network interruption, 68 server-side relays were observed.
4. The client had not created the additional 14 workers.
5. The 14 stale relays disappeared only after the server idle timeout, returning the count to 54.

This indicates that relay sessions from the old and new launches were registered simultaneously.

## Relevant current behavior

Client:

```text
app/src/main/assets/android-client/worker_group.go
app/src/main/assets/android-client/session.go
app/src/main/assets/android-client/protocol.go
```

- `configSent` allows only one worker to call `RequestConfig`.
- Other workers do not send `device_id` before sending WireGuard traffic.
- `GETCONF` currently contains only `localPort`, `deviceID`, and `password`.

Server:

```text
app/src/main/assets/linux-server/net.go
```

- `handleConn` can identify the device only when the first packet is `GETCONF`.
- There is no launch-generation identity shared by all workers.
- There is no `(device, generation, worker)` deduplication boundary.

## Expected behavior

- A new authenticated VPN launch should atomically replace relays from the previous launch of the same device.
- Reconnecting device A must not interrupt device B.
- Retrying one worker must replace only the duplicate worker, not the complete current generation.
- Server active relay count must not exceed the number of active client workers because stale and current generations overlap.

## Proposed protocol extension

Preserve the first three legacy fields and append generation and worker identity:

```text
GETCONF:<localPort>|<deviceID>|<password>|<generationID>|<workerID>
```

Where:

- `generationID` is a cryptographically random 128-bit value generated once per VPN process launch;
- all worker retries within that launch reuse the same generation;
- `workerID` uniquely identifies a worker within the generation;
- every worker sends the extended authenticated request before WireGuard data;
- only the designated configuration worker publishes the returned configuration to the application.

The server should maintain the current generation per authenticated `device_id` and a registry keyed by:

```text
(device_id, generation_id, worker_id)
```

Registering a new generation should cancel older generations of the same device. Re-registering the same worker key should replace only that worker.

Appending fields keeps a new client compatible with an old server because the existing parser uses the first three fields. A new server can continue accepting the legacy three-field request.

## Related initial-payload problem

The server performs a single initial read before forwarding `firstPacket` to WireGuard. A one-byte DTLS keepalive `0xFF` received as the first post-authentication payload can therefore be treated as WireGuard data.

The initial-data reader should:

- skip `0xFF` instead of forwarding it to WireGuard;
- extend the first-data deadline only for an authenticated relay;
- retain an absolute timeout for unauthenticated connections.

## Acceptance criteria

- 27 configured workers stabilize at 27 active relays after reconnect.
- Two 27-worker clients stabilize at 54, without an old+new generation overlap.
- Reconnecting one device does not close another device's relays.
- Failed authentication cannot replace the current generation.
- Duplicate `(device, generation, worker)` registration is idempotently replaced.
- Early authenticated `0xFF` keepalives do not enter the WireGuard socket or cause a reconnect loop.
- Legacy three-field `GETCONF` remains accepted.

Detailed implementation checklist and test matrix:

<https://github.com/ripton06/wdtt-dtls-relay-lifecycle>
