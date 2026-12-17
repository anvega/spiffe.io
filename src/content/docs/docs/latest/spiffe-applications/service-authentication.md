---
title: Authenticate between services
description: Use X.509-SVIDs to authenticate a TLS connection or a JWT-SVID to authenticate a request.
sidebar:
  label: Service authentication
  order: 10
---

A registry accepts uploads from `spiffe://example.org/build/publisher`.
It also serves downloads to a number of other workloads. A rule allowing any
client with a certificate from `example.org` to upload would give all of those
workloads permission to publish a release.

Where you check the caller's identity depends on where you terminate TLS.

## When the application terminates TLS

With mutual TLS, the client and server each present an
[X.509-SVID](/docs/latest/spiffe-specs/x509-svid/) and prove possession of
the associated private key. Each peer validates the other's SVID against the
bundle for its trust domain.

The client should check that it reached the registry, say
`spiffe://example.org/registry`. The registry can admit several clients at the
TLS layer and check for the publisher's ID in the upload handler. Use the
identity from the authenticated connection for that check.

Use a client library that subscribes to updates from the
[Workload API](/docs/latest/spiffe-specs/spiffe_workload_api/). If you load a
certificate only at startup, the service may work perfectly until the first new
connection after the certificate expires.

### Try it with two processes

The [go-spiffe example](https://github.com/spiffe/go-spiffe/tree/main/examples/spiffe-tls)
uses a simpler policy. It allows just one client, `spiffe://example.org/client`,
to connect to `spiffe://example.org/server`.

1. Arrange for each process to receive only its own identity. The example
   uses two Unix users and a SPIRE registration entry for each. Substitute
   your agent's SPIFFE ID for the example's parent ID.
2. In the example's client and server source files, set `socketPath` to your
   local Workload API address. Both programs set this explicitly.
3. From the root of a [go-spiffe checkout](https://github.com/spiffe/go-spiffe),
   build the programs:

   ```sh
   go build -o ./bin/server ./examples/spiffe-tls/server
   go build -o ./bin/client ./examples/spiffe-tls/client
   ```

4. Run `./bin/server` as the server user. In another terminal, run
   `./bin/client` as the client user. The client should receive `Hello client`.
5. Run the client again, this time as the server user. It still has a valid
   SVID. The server should reject the connection because the SPIFFE ID is wrong.

## When a proxy terminates TLS

If a proxy opens a new TLS connection to the registry, the registry authenticates
the proxy on that connection. A client-supplied header naming the publisher
would be easy to forge.

One option is to authenticate the upload at the registry using a
[JWT-SVID](/docs/latest/spiffe-specs/jwt-svid/):

1. The publisher calls `FetchJWTSVID` with a single audience agreed on with
   the registry, for example `urn:example:registry`.
2. It sends the JWT-SVID over TLS as `Authorization: Bearer <token>`. With
   gRPC, use the `authorization` metadata key. Configure the proxy to pass the
   credential through and protect the connection to the registry.
3. The registry calls `ValidateJWTSVID` on its own Workload API with the token
   and the audience it expects. On success it checks the returned SPIFFE ID
   against the policy for uploads.

A proxy that sees the token can replay it at the registry until it expires.
Keep bearer tokens out of access logs. A useful test here is to ask for a
token intended for a different service and check that the registry rejects it.

If the proxy itself will enforce the policy, see the Envoy examples for
[X.509-SVIDs](/docs/latest/microservices/envoy-x509/readme/) and
[JWT-SVIDs](/docs/latest/microservices/envoy-jwt/readme/).
