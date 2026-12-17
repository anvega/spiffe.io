---
title: Authenticate to a platform
description: Map an SVID to a cloud role or a Vault policy and check which permissions the workload receives.
sidebar:
  label: Platform authentication
  order: 20
---

Suppose a build job needs to write to an S3 bucket. S3 expects a signed AWS
request. The job can use its SVID to obtain temporary AWS credentials, then
let the AWS SDK sign requests in the usual way. The code that uploads the
object needn't know anything about SPIFFE.

## Give a build job an AWS role

For a workload with an X.509-SVID, use [IAM Roles Anywhere](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/getting-started.html).

1. Configure a trust anchor for the CA that issues the workload's certificate
   chain. Create a profile that permits the role you intend the job to assume.
2. Restrict the role's [trust policy](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/trust-model.html)
   to the intended trust anchor using its canonical ARN in `aws:SourceArn`.
   With the URI SAN mapped to a principal tag, add this condition to match
   the publisher's SPIFFE ID:

   ```json
   {
     "StringEquals": {
       "aws:PrincipalTag/x509SAN/URI": "spiffe://example.org/build/publisher"
     }
   }
   ```

   Check the profile's
   [attribute mapping](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/attribute-mapping.html)
   if the tag is absent.
3. Give the role permission to write to the intended bucket prefix. The trust
   policy controls who gets the role. Its permissions determine what the job
   can do once it has it.
4. Configure the [AWS SPIFFE Workload Helper](https://github.com/spiffe/aws-spiffe-workload-helper)
   as the [credential process](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sourcing-external.html)
   for an AWS profile called `publisher`. Use `x509-credential-process` with
   the trust anchor, profile and role ARNs. Set `SPIFFE_ENDPOINT_SOCKET` to
   the Workload API address in the job's environment.

Run this command in the same environment as the job:

```sh
aws sts get-caller-identity --profile publisher
```

Check the account and assumed-role ARN in the
[response](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html).
Then try the upload. If the role is right but the upload fails, check the S3
permissions before changing the trust policy. As a separate test, run the
credential process under another SPIFFE ID and check that it can't assume the
publisher role.

## Other credential exchanges

| Destination | What to configure |
| --- | --- |
| [AWS STS with OIDC](/docs/latest/keyless/oidc-federation-aws/) | Register the JWT issuer in IAM. Restrict the role to the expected subject and audience. Exchange the JWT-SVID with `AssumeRoleWithWebIdentity`. |
| [Google Cloud](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-x509-certificates) | Configure an X.509 provider with the issuing CA. Map the URI SAN to `google.subject` and use an attribute condition to narrow the set of accepted SPIFFE IDs. |
| [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-spiffe-spire) | Create a federated identity credential for the JWT issuer, the exact SPIFFE ID in `sub` and the expected audience. Grant the application access to the target resource. |
| [HashiCorp Vault](https://developer.hashicorp.com/vault/docs/auth/spiffe) | Configure the SPIFFE auth method with a trust bundle and a role matching the workload. Use an X.509-SVID or JWT-SVID to log in and obtain a Vault token. |

The [SPIRE tutorial for Vault](/docs/latest/keyless/vault/readme/) shows a
different approach using Vault's JWT auth method and OIDC discovery.

Check how long the platform credential remains valid. Replacing an SVID
doesn't necessarily invalidate a session the workload already obtained with it.
