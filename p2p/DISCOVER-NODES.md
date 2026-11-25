# Node discovery and peer communication

This document follows the implementation in this repository. Discovery finds
candidate node identities and endpoints; it does **not** establish a blockchain
peer connection. Discovery traffic uses UDP, while normal peer communication
uses RLPx over TCP.

Paths below are relative to this directory unless they start with `../`.

## 1. Identity and startup

Each server has a long-lived secp256k1 key (`Config.PrivateKey`). Its public key
identifies the node; the `enode.ID` is the Keccak-256 hash of the 64-byte
uncompressed public key without its format byte.

Node addresses appear in two common forms:

- `enode://...`: public key and endpoint information, without an ENR signature.
- `enr:...`: an Ethereum Node Record containing a sequence number, public key,
  IP addresses, TCP/UDP ports, and optional protocol attributes. The normal `v4`
  ENR identity scheme signs the record with the node key. This identity-scheme
  name is distinct from the discovery protocol version: discv5 also uses these
  records.

In [`server.go`](server.go), `Server.Start`:

1. Calls `setupLocalNode` to open the node database, construct `enode.LocalNode`,
   and prepare the devp2p Hello handshake and advertised protocol capabilities.
2. Sets up NAT mapping and, when configured, the TCP listener.
3. Calls `setupDiscovery` to start the enabled UDP discovery protocols.
4. Calls `setupDialScheduler` to consume candidates and maintain outbound peers.

`setupUDPListening` normally uses `ListenAddr`; `DiscAddr` can select a separate
UDP address. TCP and UDP ports are separate even when their numeric values match.
The local record is updated with listening ports. Discovery endpoint statements
and NAT handling help advertise an externally reachable address.

See [`enode/idscheme.go`](enode/idscheme.go) for identity and ENR signatures,
[`enode/localnode.go`](enode/localnode.go) for the local record, and
[`server_nat.go`](server_nat.go) for NAT handling.

## 2. Where candidate nodes come from

| Source | Role |
| --- | --- |
| `BootstrapNodes` / `BootstrapNodesV5` | Initial contacts for the corresponding discovery DHT. Bootnodes introduce other nodes; they are not automatically permanent TCP peers. |
| `NodeDatabase` | Previously seen nodes and liveness information, reused as discovery seeds. |
| Discovery v4/v5 | Iterative network searches that produce node iterators through `RandomNodes`. |
| DNS discovery | Signed ENR trees fetched through DNS TXT queries by `dnsdisc.Client`. |
| `Protocol.DialCandidates` | Protocol-supplied candidate iterator, which may combine and filter discovery sources. |
| `StaticNodes` / `Server.AddPeer` | Explicit outbound targets maintained by the dial scheduler, with reconnection attempts. |

`TrustedNodes` is an admission policy, not a discovery feed or an instruction to
dial: trusted identities can connect above the ordinary peer limits.

`Server.setupDiscovery` combines protocol-specific candidate iterators using
`enode.FairMix`. Only when none is supplied does it add the default discv4/discv5
`RandomNodes` feeds itself. If both discovery versions run, they share the UDP
socket: v4 forwards unhandled packets to v5.

For the blockchain service, [`../eth/backend.go`](../eth/backend.go),
`Ethereum.setupDiscovery`, builds another mixer from configured
`EthDiscoveryURLs`, `SnapDiscoveryURLs`, and `BscDiscoveryURLs`, plus enabled DHT
sources. The v4 stream requests ENRs before applying `eth.NewNodeFilter`; the v5
stream already supplies records. Both DHT streams are filtered and buffered.
[`../eth/protocols/eth/handler.go`](../eth/protocols/eth/handler.go),
`MakeProtocols`, exposes this mixer as `DialCandidates`.

DNS discovery is different from resolving a hostname in a static `enode://`
target. [`dnsdisc/client.go`](dnsdisc/client.go) walks an `enrtree://` TXT tree,
verifies the root against the public key in the URL, checks entry hashes, and
validates ENRs. Static-target hostname resolution in [`dial.go`](dial.go) simply
finds the target's IP address.

Configuration details matter:

- `NoDiscovery` makes `Server.setupDiscovery` return before starting UDP
  discovery **or attaching candidate sources** to the server mixer. Static
  outbound targets and inbound TCP connections remain separate mechanisms.
- `DiscoveryV4` and `DiscoveryV5` select which UDP protocols run when discovery
  is enabled.
- `NoDial` disables dynamic outbound dialing; this implementation still reserves
  outbound slots for configured static nodes (`Server.MaxDialedConns`).

## 3. Discovery tables and lookups

Both versions use the Kademlia-style table in
[`discover/table.go`](discover/table.go) and the iterative lookup machinery in
[`discover/lookup.go`](discover/lookup.go).

- Nodes are grouped by logarithmic XOR distance between node IDs, not physical
  distance or network latency. Buckets hold up to 16 entries.
- `loadSeedNodes` combines database seeds with configured bootnodes.
- `doRefresh` loads seeds, looks up the local identity, and performs random
  lookups to discover more of the network.
- A lookup starts with the closest known entries, queries up to three nodes
  concurrently (`alpha`), incorporates returned candidates, and continues
  querying previously unasked close nodes until no queries remain.
- Revalidation and request-result tracking maintain liveness, update records,
  and remove failing nodes. Address checks and table IP-diversity limits constrain
  which advertised nodes are accepted.
- `RandomNodes` exposes repeated random-target lookups as an `enode.Iterator`.

A routing-table entry is only a discovery contact. It need not become a TCP
peer, and a node can participate in discovery without a usable TCP endpoint.

### Discovery v4

Main implementation: [`discover/v4_udp.go`](discover/v4_udp.go).
Packet encoding: [`discover/v4wire/v4wire.go`](discover/v4wire/v4wire.go).

Typical exchange:

```text
local                     discovery contact
  -- PING -------------------->
  <---------------------- PONG
  <---------------------- PING   if it needs endpoint proof
  -- PONG -------------------->
  -- FINDNODE(target key) ----->
  <----------------- NEIGHBORS   one or more packets
  -- ENRREQUEST -------------->
  <--------------- ENRRESPONSE   when a signed record is needed
```

`PONG.ReplyTok` contains the corresponding PING packet hash. Reply matchers check
expected replies; timestamps reject expired packets. A recent received PONG
provides endpoint proof. `verifyFindnode` and `verifyENRRequest` require this proof
before answering, limiting UDP reflection/amplification. `ensureBond` helps
establish proof at the remote end before sending these requests.

`FINDNODE` carries a target public key whose hash selects the search location.
`NEIGHBORS` supplies public keys, IP addresses, and UDP/TCP ports of nearby nodes.
Returned endpoints are validated before use. `ENRREQUEST`/`ENRRESPONSE` retrieve
the signed record, with a request-hash reply token.

V4 packets are **not encrypted**. Their layout is:

```text
Keccak256(signature || type || RLP payload)
    || recoverable secp256k1 signature
    || type
    || RLP payload
```

The signature covers `Keccak256(type || RLP payload)` and allows recovery of the
sender's public key. The leading hash is unkeyed; despite names such as
`macSize` or `mac`, it is **not HMAC** and does not authenticate the sender by
itself. Authentication comes from the signature; endpoint reachability requires
the separate PING/PONG proof.

### Discovery v5

Main implementation: [`discover/v5_udp.go`](discover/v5_udp.go).
Wire/session code: [`discover/v5wire/encoding.go`](discover/v5wire/encoding.go)
and [`discover/v5wire/crypto.go`](discover/v5wire/crypto.go).

V5 establishes an authenticated, encrypted UDP session:

1. Without a cached session, the initiator sends a random packet to provoke a
   challenge.
2. The receiver sends `WHOAREYOU`, tied to the triggering packet nonce.
3. The initiator resends its pending request in a handshake packet with an
   ephemeral public key, an identity-proof signature, and an ENR when needed.
4. The receiver verifies the proof and record. Both sides derive directional
   session keys through ECDH and HKDF-SHA256.
5. Subsequent requests and responses use AES-128-GCM encryption/authentication
   with packet headers included as authenticated data. A missing or unusable
   session can trigger another challenge.

V5 uses `PING`/`PONG` for liveness and record sequence information.
`FINDNODE` requests logarithmic distances; `NODES` returns signed ENRs, possibly
split across packets. Distance zero requests the responding node's own record
(`RequestENR`). Responses are matched to calls and records/endpoints are checked.
`TALKREQ`/`TALKRESP` additionally support registered application handlers over
discovery UDP; they are not the normal blockchain peer transport.

## 4. From candidate to connected peer

[`dial.go`](dial.go) consumes the mixed candidate iterator. The scheduler:

- Applies outbound and pending-dial limits.
- Skips the local identity, already connected/dialing identities, identities
  with a pending inbound handshake, recently dialed targets, restricted IPs, and
  known IP endpoints without a TCP port.
- Prioritizes available static targets and retries them with dial-history and
  resolution backoff. Static targets can use hostname resolution or the v4
  resolver supplied by `Server.setupDialScheduler`.
- Opens TCP through `NodeDialer`, then calls `Server.SetupConn`.

Inbound TCP connections enter through `Server.listenLoop` and reach the same
setup path after inbound admission checks. Discovery is not required for a
remote node that already knows the listening address.

`Server.setupConn` then performs two handshakes:

1. **RLPx encryption handshake:** `rlpxTransport.doEncHandshake` calls
   `rlpx.Conn.Handshake`. The initiator knows the target public key. ECIES-protected
   `auth`/`authResp` messages exchange nonces and ephemeral-key information;
   ephemeral ECDH and Keccak-based derivation establish transport secrets.
2. **devp2p Hello:** `doProtoHandshake` exchanges client name, protocol version,
   node public key, and capabilities over RLPx. The Hello identity must match
   the connection's expected node ID. Matching subprotocols are selected;
   Snappy is enabled when supported by the remote version.

The server rejects self-connections, duplicate peers, excess ordinary peers,
and peers without matching configured protocols. This repository also checks
previous explicit disconnects and configured peer-name filters.

## 5. Communication after connection

[`peer.go`](peer.go), `Peer.run`, starts the read loop, keepalive loop, and
negotiated `Protocol.Run` handlers. Base devp2p messages handle PING/PONG and
disconnects. Subprotocols receive separate message-code ranges on the **same**
TCP connection through `protoRW`.

[`message.go`](message.go) provides `Msg`, `Send`, and RLP payload handling.
[`transport.go`](transport.go) serializes writes and applies read/write
deadlines. [`rlpx/rlpx.go`](rlpx/rlpx.go) compresses when enabled, frames messages,
encrypts them with AES-CTR, and verifies frame integrity before exposing payloads.

Blockchain messages, status handshakes, transaction/block propagation, and
synchronization rules belong to the negotiated protocol handlers (for example,
[`../eth/protocols/eth`](../eth/protocols/eth)), not to discovery. A successful
discovery exchange or devp2p Hello does not by itself establish chain compatibility.

## 6. HMAC: exactly where it is used

HMAC is a keyed hash construction for authentication or key derivation. It does
not encrypt data. Not every field named “MAC” in this code is an HMAC.

| Context | HMAC usage |
| --- | --- |
| Discovery v4 packets | No packet HMAC: recoverable signatures plus an unkeyed Keccak-256 packet hash. |
| Discovery v5 session establishment | HKDF-SHA256 internally uses HMAC-SHA256 to extract/expand ECDH material into session keys. |
| Discovery v5 ordinary packets | AES-GCM supplies authentication tags, not HMAC. |
| RLPx `auth` and `authResp` | ECIES uses HMAC-SHA256 to authenticate each encrypted handshake message. |
| RLPx Hello and subsequent frames | Stateful AES/Keccak MAC construction, not HMAC; `hmac.Equal` only performs constant-time tag comparison. |
| ENR and DNS-tree authentication | Public-key signatures and content hashes, not shared-secret HMAC tags. |

### RLPx handshake: actual message HMAC

`handshakeState.sealEIP8` and `readMsg` in [`rlpx/rlpx.go`](rlpx/rlpx.go) call
[`../crypto/ecies/ecies.go`](../crypto/ecies/ecies.go). For secp256k1, the
parameters in [`../crypto/ecies/params.go`](../crypto/ecies/params.go) select
AES-128-CTR and SHA-256.

ECIES derives separate encryption and MAC keys from its ECDH secret using
`concatKDF`/`deriveKeys`; `messageTag` calls `hmac.New`:

```text
tag = HMAC-SHA256(Km, IV || ciphertext || shared_information)
```

For these EIP-8 handshake packets, `shared_information` is the two-byte packet
length prefix. The receiver verifies the 32-byte tag in constant time before
decrypting. This happens in both directions during each normal RLPx connection
handshake, not for each later blockchain message. ECIES integrity is one part
of the handshake; node identity authentication also depends on the surrounding
RLPx exchange, not on an HMAC tag alone.

### V5: HMAC inside key derivation, not on each packet

`v5wire.deriveKeys` calls `hkdf.New(sha256.New, ...)`, using the ECDH result,
challenge data as salt, and `"discovery v5 key agreement"` plus the two node IDs
as context. HKDF's internal HMAC operations produce two 16-byte directional
AES keys when a session is established or re-established. Ordinary messages
then use GCM tags with those keys, without a separate HMAC field.

### RLPx frames: `hmac.Equal` is not HMAC computation

`sessionState.readFrame` calls `hmac.Equal` to compare the received 16-byte header
and frame MACs with expected values. `hashMAC.computeHeader`, `computeFrame`,
and `compute` generate those tags using AES and a rolling legacy Keccak-256
state initialized from handshake secrets and transcript data. The comparison
helper's package name does not change the MAC algorithm.

There is also an implementation-level HMAC use inside deterministic ECDSA nonce
generation: the bundled
[`../crypto/secp256k1/libsecp256k1/src/secp256k1.c`](../crypto/secp256k1/libsecp256k1/src/secp256k1.c)
uses RFC 6979 HMAC-SHA256 when signing. This is internal to signature generation,
not an additional discovery or RLPx wire tag.
