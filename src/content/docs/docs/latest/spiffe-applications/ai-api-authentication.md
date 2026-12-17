---
title: Authenticate to an AI API
description: Exchange a JWT-SVID for a provider access token or use the credentials of the cloud that hosts the endpoint.
sidebar:
  label: AI API authentication
  order: 30
---

A workload can call Claude through Anthropic's API or through Amazon Bedrock.
In the first case it can exchange a JWT-SVID with Anthropic. In the second
it can assume an AWS role and sign the request with temporary AWS credentials.
The model name tells you very little about how to authenticate the request.

## Call OpenAI or Anthropic directly

Suppose the caller is `spiffe://example.org/search/indexer`. Give it a
dedicated service account at the provider and grant that account the
permissions the indexer needs.

Both providers can verify a [JWT-SVID](/docs/latest/spiffe-specs/jwt-svid/)
using your issuer's public keys. Configure the issuer to supply `iss` and
`iat` and to include a key ID (`kid`) in the JWT header. Check that the
provider supports the signing algorithm you use.

For example, an indexer calling Anthropic might receive a token with these
claims, among others:

```json
{
  "iss": "https://issuer.example.org",
  "sub": "spiffe://example.org/search/indexer",
  "aud": ["https://api.anthropic.com"]
}
```

The trust domain in `sub` is `example.org`. The issuer in `iss` is a URL.
If you use SPIRE with [OIDC discovery](https://github.com/spiffe/spire/blob/main/support/oidc-discovery-provider/README.md),
configure the same `jwt_issuer` on the server and discovery provider. Register
that exact issuer URL with the API provider.

### OpenAI

Create a [Workload Identity Provider](https://developers.openai.com/api/docs/guides/workload-identity-federation/spiffe)
and choose a dedicated audience, for example `https://api.openai.com/v1`.
Map the full `sub` value to the service account in the intended project.
Configure the SDK with the provider and service account IDs.

### Anthropic

Create a [federation issuer and rule](https://platform.claude.com/docs/en/manage-claude/wif-providers/spiffe).
Set `audience` to `https://api.anthropic.com`. For this example, set
`subject_prefix` to `spiffe://example.org/search/indexer` with no wildcard.
Select the account and workspace. The
[`workspace:inference` scope](https://platform.claude.com/docs/en/manage-claude/wif-reference)
is sufficient for a caller that only runs inference.

### Make the request

1. From the workload, call `FetchJWTSVID` on the
   [Workload API](/docs/latest/spiffe-specs/spiffe_workload_api/) for the
   selected provider's audience. If the workload has several SPIFFE IDs,
   specify which one to use.
2. Supply the JWT-SVID to the provider's workload identity exchange. The
   examples in the provider guides use SDKs that can perform the exchange
   for you.
3. Use the resulting access token as the bearer credential on the inference
   request. Give the SDK a way to fetch a fresh JWT-SVID when it next needs one.

If the exchange fails, compare `iss`, `sub` and `aud` with the rule. After a
key rotation, check that the provider can find the new `kid`. If you uploaded
keys manually, publish the new public key before the issuer starts using it.
Retain the old key until tokens signed with it have expired.

## Call a cloud-hosted endpoint

Use the [platform's credential exchange](/docs/latest/spiffe-applications/platform-authentication/)
and grant the resulting principal access to the model.

| Endpoint | Authentication path |
| --- | --- |
| [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started-api.html) | Use an X.509-SVID with IAM Roles Anywhere. The AWS SDK signs requests with the temporary role credentials. |
| [Gemini](https://docs.cloud.google.com/gemini/platform/models/start/gcp-auth) or [Grok on Google Cloud](https://docs.grok.com/developers/community/google-cloud-vertex-ai) | Configure Application Default Credentials to use Google Cloud Workload Identity Federation with the workload's X.509-SVID. The client obtains a Google access token. |
| [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-entra-id) | Request a JWT-SVID for `api://AzureADTokenExchange`. Exchange it with Entra ID for a token scoped to the inference endpoint. |

## When an agent acts for a user

The agent's SPIFFE ID identifies the software making the call. If a search
agent retrieves a user's private documents, the document service also needs
evidence of which user authorized the search and what the agent may read.
Carry that delegation separately. An agent could otherwise ask for any user's
documents simply by changing a parameter.
