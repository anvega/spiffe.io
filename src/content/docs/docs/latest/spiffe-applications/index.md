---
title: Using SPIFFE in applications
description: Choose how a workload will authenticate to the system it calls.
sidebar:
  label: Applications
---

Suppose a build job publishes a new release. Your registry may accept a client
certificate. The object store behind it may require requests signed with cloud
credentials. You can give the job one SPIFFE ID and use a different authentication
mechanism at each hop.

Start with the system that will receive the request.

| Task | Guide |
| --- | --- |
| Restrict which clients can call a service I run | [Service authentication](/docs/latest/spiffe-applications/service-authentication/) |
| Give a workload access to a cloud account or a secrets manager | [Platform authentication](/docs/latest/spiffe-applications/platform-authentication/) |
| Call a model API without distributing API keys | [AI API authentication](/docs/latest/spiffe-applications/ai-api-authentication/) |
| Accept a caller from another trust domain | [Federation](/docs/latest/spiffe-applications/federation/) |

For some applications you also need to establish how a caller acquired its
identity, or what you can verify after the connection has closed.

- [Review the evidence behind a workload identity](/docs/latest/spiffe-applications/high-assurance/).
- [Verify a signed model release or a record of an API call](/docs/latest/spiffe-applications/models-and-signed-records/).
- [Decide which workloads may decrypt an object](/docs/latest/spiffe-applications/encrypted-data/).
