---
title: Verify a model release or a signed record
description: Bind a release to a publisher and distinguish the workload that signed a record from the workload it describes.
sidebar:
  label: Models and signed records
  order: 60
---

A serving process fetches a model from a registry. Mutual TLS tells the
process which registry answered. If the registry serves yesterday's model
under today's tag, the TLS handshake will still succeed.

## Sign the release

Give the publishing job a SPIFFE ID, for example
`spiffe://example.org/build/publisher`. Have the signing service authenticate
the job and check that it can publish the particular model and release
channel. A job that publishes experimental builds may have no business
signing production releases.

For a model distributed across several files, sign a manifest. Include the
release identifier and the digest of each file the loader will use. Include
the tokenizer and configuration if they travel separately from the weights.
Otherwise, someone who can write to the registry could change how the model
behaves without changing a single byte of the weights.

Use a signing key appropriate for the artifact format. If the signing service
uses its own key, its signature identifies that service. To let a verifier
check the publishing workload as well, have the service include the
authenticated SPIFFE ID in the signed statement. Derive it from the verified
credential rather than copying an ID supplied in the request body.

Another approach is to issue a short-lived code signing certificate to the
publisher. [Fulcio's design](https://github.com/sigstore/architecture-docs/blob/main/fulcio-spec.md)
describes how a configured issuer can bind a SPIFFE ID to a signing key.

## Check the release before loading it

1. Verify the signed statement with a key or trust root configured independently
   of the registry. Check which publisher the signer vouches for.
2. Compare the model name and release identifier with the deployment request.
   A valid signature on an old release will otherwise pass the same checks.
3. Compute the digests over the files the loader will actually open. Reject
   missing files and refuse to load unlisted components. Keep the files
   immutable between verification and use.

Try replacing just the tokenizer with one from another valid release. The
loader should reject the combination. The [SLSA verification guidance](https://slsa.dev/spec/v1.2/verifying-artifacts)
describes the corresponding checks for build provenance.

## Record an inference request

If a proxy records an API call, it can sign a receipt identifying the
workload it observed and the fields it captured. A verifier needs to know
which proxy made that observation. The workload named in the receipt may
never have held the signing key.

For example, [QHx Notary](https://messier42.com/engineering/evidence/) can
sign a record of a chat completion and link it to a signed workload
statement. To establish which exact model served the request, you'd also
need evidence from the serving system tying that invocation to the verified
release digest. A model name in the request is just the caller's choice.
