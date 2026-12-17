---
title: Control access to encrypted data
description: Use an authenticated workload identity when deciding whether to release a decryption key.
sidebar:
  label: Encrypted data
  order: 70
---

Suppose a broker delivers reports to several subscribers. You want the
broker to queue and retry deliveries without being able to read the reports.
Mutual TLS between the publisher and the broker would expose each report to
the broker as soon as it arrived.

Encrypt the report before publishing it. Give subscribers a separate way to
obtain the decryption key. The broker can now deliver the same ciphertext
to two subscribers even if only one of them is entitled to read it.

## Authenticate the subscriber

Consider a report marked `project=survey`. The key service accepts an
X.509-SVID from `spiffe://example.org/analysis/reader`. How does it know
whether that workload belongs to the survey project?

One option is to look up the authenticated SPIFFE ID in a directory
maintained by the project owner. The service can then apply a rule such as
“allow decryption if the report's project appears in the reader's project
memberships.” Accepting a `project` field supplied by the reader itself
would let any authenticated reader choose its own memberships.

The publisher also needs authority to label a report. If anyone can publish
under any project, an otherwise correct policy may still release a key to
the wrong audience.

## Example using CABE

[CABE](https://cabespec.org/) defines an encrypted object format called an
Envelope and a protocol for obtaining keys. Its reference key server,
[khaled](https://khaled.cabespec.org/), can authenticate clients with
X.509-SVIDs.

1. The publisher requests key material for the report's attributes, encrypts
   the report and sends the Envelope to the broker.
2. A subscriber receives the Envelope and authenticates to the key service.
   The server maps the authenticated identity to claims and evaluates the
   request against the attributes bound to the Envelope.
3. If the request succeeds, the subscriber uses the returned key material
   to decrypt the report locally.

The broker has no reason to request a key. Give it a separate identity and
test that a decryption request under that identity fails.

## Check what happens after access is withdrawn

Remove the reader from the project and try to read the same report again.
First use a fresh client. Then repeat with a client that previously read the
report. If the second client can still read it, check whether it reused a
cached key or a copy of the plaintext. Rotating its SVID won't erase either.
