# Implementation prompt: fix WDTT DTLS relay lifecycle

Use the following text as a standalone prompt for a coding agent.

---

You are modifying the upstream WDTT repository:

```text
https://github.com/amurcanov/proxy-turn-vk-android
```

The repository was inspected at commit:

```text
1ff024899a577cb5db4691e526614619bf5a06a3
```

If HEAD has moved, first locate the named files and symbols below. Do not blindly apply line numbers to changed code. Keep the patch minimal and do not refactor unrelated Android UI, TURN allocation, WireGuard routing, database format, or subscription-link parsing.

## Objective

Fix the WDTT protocol so that the server can distinguish relay workers from different VPN process launches and immediately retire workers from the previous launch.

The defect has been reproduced with multiple WDTT-derived clients:

- a client was configured for 27 workers;
- after a network interruption/reconnect, the server temporarily counted workers from both the old and new launches;
- two 27-worker clients should produce 54 active relays, but 68 were observed;
- 14 stale relays disappeared only after the server idle timeout;
- client-side worker count did not increase;
- after generation replacement was introduced, the count did not exceed `27 + 27` and remained stable.

The current protocol identifies an installation with `device_id`, but does not identify a VPN process launch or a worker within that launch. Only one worker sends `GETCONF`; the other workers send WireGuard packets directly. Consequently, the server cannot assign most DTLS connections to a device or distinguish old and new worker sets.

The fix must introduce:

```text
device_id       stable installation identifier
generation_id   random identifier generated once per VPN process launch
worker_id       stable worker identifier within that launch
```

## Required compatibility

Extend the existing pipe-delimited `GETCONF` request instead of replacing its first three fields:

```text
GETCONF:<localPort>|<deviceID>|<password>|<generationID>|<workerID>
```

An old server will ignore fields after `<password>`, so the new client remains wire-compatible with an old server. A new server must continue accepting the legacy three-field request.

Every new client worker must send the extended `GETCONF`, read the response, and only then send WireGuard data. Only the designated configuration worker should publish the returned configuration to `configCh`; all other workers must validate and discard the same successful configuration response.

Do not use a best-effort `DISCONNECT` message as the primary cleanup mechanism. It cannot be delivered after abrupt network loss.

## Client changes

### 1. Generate one `generation_id` per VPN launch

File:

```text
app/src/main/assets/android-client/protocol.go
```

Add a helper that returns a cryptographically random 128-bit identifier encoded as 32 lowercase hexadecimal characters. Use `crypto/rand`; do not use `math/rand`, timestamps, `device_id`, or a persistent value.

Required behavior:

```go
func NewGenerationID() (string, error)
```

Implementation requirements:

```go
var raw [16]byte
_, err := rand.Read(raw[:])
return hex.EncodeToString(raw[:]), err
```

Generate it once in the function that starts all `WorkerGroup` instances in:

```text
app/src/main/assets/android-client/main.go
```

Search for the `WorkerGroup(...)` call near the group-start loop. Create the generation before starting any group, fail the VPN launch if secure generation fails, and pass the same value to every group.

Do not generate a new value on an individual worker retry. Retries belonging to the same running VPN process must keep the same generation.

### 2. Pass generation and worker identity through the client call chain

Files and symbols:

```text
app/src/main/assets/android-client/main.go
app/src/main/assets/android-client/worker_group.go: WorkerGroup
app/src/main/assets/android-client/session.go: RunSession
app/src/main/assets/android-client/protocol.go: RequestConfig
```

Add `generationID string` to `WorkerGroup` and `RunSession`. `RunSession` already receives `sessionID`; use it as `worker_id` unless inspection proves that it is reused by two simultaneously active workers. If it can collide, create a unique stable worker ID before the retry loop and reuse it for retries.

Change `RequestConfig` from:

```go
func RequestConfig(conn net.Conn, localPort, deviceID, password string) (string, error)
```

to:

```go
func RequestConfig(
    conn net.Conn,
    localPort, deviceID, password, generationID string,
    workerID int,
) (string, error)
```

Replace:

```go
payload := fmt.Sprintf("GETCONF:%s|%s|%s", localPort, deviceID, password)
```

with:

```go
payload := fmt.Sprintf(
    "GETCONF:%s|%s|%s|%s|%d",
    localPort,
    deviceID,
    password,
    generationID,
    workerID,
)
```

### 3. Authenticate every worker

File:

```text
app/src/main/assets/android-client/session.go
```

In `RunSession`, find the conditional block:

```go
if getConfig && configCh != nil {
    conf, confErr := RequestConfig(...)
    ...
}
```

Replace the outer conditional with an unconditional `RequestConfig(...)` call for every worker.

Required control flow:

1. Every worker sends extended `GETCONF`.
2. Every worker reads and validates `NOCONF`, `DENIED:*`, or the configuration response.
3. Authentication failure terminates that worker exactly as it does now.
4. Only when `getConfig && configCh != nil` may the worker publish `conf` and set `configDelivered`.
5. A non-configuration worker must discard a valid non-empty configuration after authentication.
6. The existing `configSent` and `configRequestInFlight` logic in `worker_group.go` must still ensure that only one worker is responsible for delivering configuration to the application.

Do not set `configDelivered = true` for non-configuration workers. That boolean controls the existing group-level configuration state.

## Server changes

### 4. Parse the extended request without breaking legacy requests

File and symbol:

```text
app/src/main/assets/linux-server/net.go: handleConn
```

The current parser reads:

```go
parts := strings.Split(strings.TrimSpace(strings.TrimPrefix(firstStr, "GETCONF:")), "|")
```

Keep the first three fields unchanged. Add:

```go
generationID := ""
workerID := -1
```

Read `parts[3]` and `parts[4]` only when present. Parse `workerID` with `strconv.Atoi`.

Validate new fields before registering a relay:

- `generation_id` must be exactly 32 lowercase hexadecimal characters;
- `worker_id` must be non-negative and within a documented reasonable bound, for example `0..4095`;
- either both new fields are valid or both are treated as absent;
- malformed v2 fields must return a dedicated denial such as `DENIED:bad_relay_identity` and immediately return;
- legacy requests with only three fields must retain existing behavior.

Never evict an existing generation before password validation, device binding validation, expiration validation, and deactivation validation have succeeded.

Every denial branch in the `GETCONF` handler must return after writing the response. Do not leave an unauthenticated connection waiting on the five-minute post-configuration read.

Store the validated `deviceID`, `generationID`, and `workerID` in connection-local variables for later relay registration.

### 5. Add a concurrency-safe relay generation registry

Add:

```text
app/src/main/assets/linux-server/relay_registry.go
app/src/main/assets/linux-server/relay_registry_test.go
```

The registry must track:

```go
type relayKey struct {
    deviceID     string
    generationID string
    workerID     int
}
```

Required semantics:

```text
Register(device, generation, worker, cancel)
```

must:

1. Accept only an already authenticated relay identity.
2. If `generation` differs from the current generation for `device`, atomically make it current and remove all registered sessions from older generations of that device.
3. Leave sessions of every other device untouched.
4. If the exact `(device, generation, worker)` key already exists, replace and cancel the previous session for that key.
5. Return an unregister token or closure that removes the entry only if it still refers to the same registered session. An old deferred cleanup must not delete a newer replacement.
6. Collect cancellation callbacks while holding the mutex, but invoke them after unlocking to avoid lock inversion and blocking under the registry mutex.
7. Be safe under concurrent registration of all workers from a new generation.

Do not enforce a global hard-coded maximum of 27. Worker counts are a client setting and may differ. Identity and generation replacement solve the leak without rejecting valid configurations.

### 6. Register each authenticated connection and make cancellation unblock I/O

File:

```text
app/src/main/assets/linux-server/net.go
```

After successful authentication of an extended `GETCONF`, create a connection cancellation callback that immediately unblocks both current and future reads, for example by setting the connection deadline to `time.Now()` and closing the connection.

Register the connection in the relay registry before waiting for its first WireGuard payload. Defer token-aware unregister.

When the first worker of a new generation registers, old-generation DTLS connections for the same device must close immediately. Their normal deferred accounting must decrement `activeConns`.

Legacy three-field sessions may remain on the timeout-based compatibility path because they do not provide enough identity to safely deduplicate all workers.

### 7. Do not forward early keepalive bytes into WireGuard

File:

```text
app/src/main/assets/linux-server/net.go
```

The current code performs a single initial read:

```go
clientConn.SetReadDeadline(time.Now().Add(30 * time.Second))
n, err := clientConn.Read(buf)
...
firstPacket := buf[:n]
```

and later performs another single read after `GETCONF`. If the first post-authentication payload is `0xFF`, it can become `firstPacket` and be written to the WireGuard UDP socket.

Extract a helper such as:

```go
func readFirstDataPacket(
    conn net.Conn,
    buf []byte,
    timeout time.Duration,
    authenticated bool,
) (int, error)
```

Required behavior:

- skip one-byte payloads equal to `0xFF`;
- never return `0xFF` as WireGuard data;
- for an authenticated relay, reset the deadline to `now + timeout` after each valid keepalive;
- for an unauthenticated relay, keep an absolute deadline so repeated keepalives cannot hold server resources indefinitely;
- clear the deadline before returning successfully;
- return normal timeout/cancellation errors unchanged.

Use the helper for both the first protocol read and the first post-`GETCONF` WireGuard-data read. The post-`GETCONF` call is authenticated.

## Tests that must be written before or with the fix

### Client protocol tests

Add tests under:

```text
app/src/main/assets/android-client
```

Verify:

1. `NewGenerationID` returns 32 lowercase hexadecimal characters.
2. One generated value is reused by all worker groups and retries in a single launch.
3. `RequestConfig` emits exactly five ordered fields.
4. A non-configuration worker authenticates but does not publish to `configCh` and does not set `configDelivered`.
5. `DENIED:*` still produces the existing fatal authentication behavior.

### Server parser and registry tests

Add tests under:

```text
app/src/main/assets/linux-server
```

Verify:

1. Legacy three-field `GETCONF` remains accepted.
2. Valid extended `GETCONF` parses all five fields.
3. Malformed generation or worker fields are rejected without registry mutation.
4. Registering generation B for device A cancels every generation-A session.
5. Re-registering the same worker key cancels only its previous session.
6. Replacing device A does not cancel device B.
7. Concurrent registration of 27 workers produces exactly 27 current entries.
8. Registering a new 27-worker generation leaves exactly 27 entries, never 54.
9. A failed authentication cannot replace a generation.
10. Deferred unregister from an old session cannot remove its replacement.

### Initial payload tests

Use `net.Pipe` or a small fake `net.Conn` to verify:

1. authenticated `0xFF`, `0xFF`, WG packet returns the WG packet;
2. keepalive-only unauthenticated connection times out;
3. authenticated keepalive extends the first-data wait;
4. no `0xFF` reaches the WireGuard write path.

## Acceptance criteria

Run all existing tests plus the new tests. At minimum:

```text
go test ./...
go test -race ./...
go vet ./...
```

Also perform an integration test with observable server-side active relay count:

1. Start a client with 27 workers and record 27 active relays.
2. Interrupt its network without graceful shutdown.
3. Reconnect the same installation with a new `generation_id`.
4. Confirm the server never retains both complete generations.
5. Confirm the stable count is 27 for one client and 54 for two 27-worker clients.
6. Confirm reconnecting device A does not interrupt device B.
7. Confirm early keepalives do not create a reconnect loop.

Report separately:

- current active relays;
- online/recently-active devices;
- cumulative connection attempts.

Do not treat a cumulative connection counter as the number of active workers.

## Scope guard

Do not add unrelated UI changes, subscriptions, proxy features, AmneziaWG changes, deployment automation, or hard-coded worker limits. Do not publish credentials, connection URLs, device identifiers, TURN credentials, or server addresses in tests or issue output.

At the end, provide:

1. exact files changed;
2. protocol compatibility notes;
3. tests added and commands executed;
4. before/after active-relay measurements;
5. any remaining behavior for legacy three-field clients.

---
