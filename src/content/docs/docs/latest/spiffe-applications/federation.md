---
title: Authenticate across trust domains
description: Configure a service to verify a caller whose SVID was issued in another trust domain.
sidebar:
  label: Federation
  order: 40
---

A build job at `spiffe://build.example.org/publisher` uploads artifacts to
`spiffe://prod.example.org/registry`. The build and production teams each
operate their own issuing authority.

For mutual TLS, the registry needs the public trust bundle for
`build.example.org` to verify the publisher. The publisher needs the bundle
for `prod.example.org` to verify the registry. Configuring one direction
doesn't configure the other.

## Obtain the build team's bundle

Agree with the build team on the trust domain name, the URL of its bundle
endpoint and how to authenticate that endpoint. The endpoint can be hosted
under a different DNS name. A successful HTTPS connection to an arbitrary
URL tells you nothing about whose bundle it serves.

The [federation specification](/docs/latest/spiffe-specs/spiffe_federation/)
defines two endpoint profiles:

- With `https_web`, verify the endpoint's TLS certificate using Web PKI and
  the host in the configured URL.
- With `https_spiffe`, configure the endpoint's expected SPIFFE ID and
  obtain a trusted bundle for the endpoint's own trust domain. If the
  endpoint serves its own domain's bundle, you need an initial copy from a
  trusted source to make the first connection.

Associate the resulting bundle with `build.example.org`. Keep it separate
from the production bundle. If you simply add the build team's CA to a
common pool of trusted roots, you may inadvertently allow that CA to issue
certificates for production identities.

## Authorize the publisher

Make the build bundle available to the registry, for example through the
[Workload API](/docs/latest/spiffe-specs/spiffe_workload_api/). Configure
the reverse relationship for the publisher. Have each peer verify the
other's full SPIFFE ID.

Try an upload from a different workload in the build domain. The registry
should be able to validate its SVID and still deny the upload. If the
build team also federates with a contractor, that relationship alone gives
the registry no reason to accept the contractor's SVIDs.

## Exercise a key rotation

Publish the new verification key before issuing SVIDs that depend on it.
Check that the registry has received the updated bundle, then make a fresh
connection with a new SVID. An established TLS connection won't exercise
the new trust material.

For SPIRE, see the [federation example](/docs/latest/architecture/federation/readme/)
or the [Helm chart instructions](/docs/latest/spire-helm-charts-hardened-advanced/federation/).
