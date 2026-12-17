---
title: Review the evidence behind a workload identity
description: Trace an authorization decision back to the checks that allow a process to obtain an SVID.
sidebar:
  label: High-assurance deployments
  order: 50
---

A signing service accepts requests from
`spiffe://example.org/build/publisher`. Who can publish a release?

The signing service's access policy tells you which SPIFFE ID it accepts.
You also need to know who can get an SVID for that ID.

## Start with the registration rule

Suppose you use SPIRE and the workload registration entry matches these
Kubernetes selectors:

```text
k8s:ns:build
k8s:sa:publisher
```

On a node covered by the entry, the rule identifies workloads by namespace
and service account. If a developer can start an arbitrary pod under that
service account, their code may qualify for the same identity as the
publisher. Check what the cluster's admission policy permits. Include anyone
who can modify the publisher's pod template or replace its image.

Read the [Kubernetes workload attestor documentation](https://github.com/spiffe/spire/blob/main/doc/plugin_agent_workloadattestor_k8s.md)
for the evidence behind each selector. Check the other registration entries
that can issue the same ID. Tightening one of two routes to an identity
leaves the other route available.

## Determine what the node proved

SPIRE can use the [TPM DevID node attestor](https://github.com/spiffe/spire/blob/main/doc/plugin_agent_nodeattestor_tpm_devid.md)
to verify that a node possesses a provisioned device key and that the key
resides in a TPM. That answers a question about the device key.

If policy requires the host to have booted an approved software image,
identify the component that checks boot measurements and the reference values
it uses. A device can retain its key through a change of operating system.
Likewise, a key inside a TPM on the node tells you little about where a
workload's TLS private key is stored.

## Test what happens when the evidence changes

In a test deployment, start a second pod under an unrelated service account
and confirm that it can't obtain the publisher's ID. Then change the
registration rule so the original workload no longer qualifies. Observe
when it stops receiving fresh SVIDs.

Try a signing request on an existing connection. Repeat on a fresh connection
using a still-valid credential. Removing a registration entry can stop
renewal while the signing service continues to honor an earlier authentication.
If you need to stop signing immediately, exercise the control at the signing
service that enforces that decision.

Repeat the test with the issuer unreachable. Record how long the publisher
can operate and whether it can start from scratch during the outage. A
restart may discard the only usable credentials it had.

The [SPIRE concepts guide](/docs/latest/spire-about/spire-concepts/)
describes how node attestation and workload attestation interact. For the
checks a consumer makes on a published artifact, see
[model releases and signed records](/docs/latest/spiffe-applications/models-and-signed-records/).
