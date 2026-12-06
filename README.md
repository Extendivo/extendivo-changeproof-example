# Extendivo ChangeProof x402 Example

Verifiable web content change detection and cryptographic
proofs for autonomous AI agents.

Monitor public web resources and obtain signed evidence
of observed content changes.

## API

- Endpoint: https://api.extendivo.com/v1/change-proof
- Method: POST
- Price: 0.003 USDC per request
- Protocol: x402 v2
- Network: Base mainnet (eip155:8453)
- Payment scheme: exact
- No API key or subscription

## Features

- Web content change detection
- SHA-256 content fingerprints
- Comparison with previous observations
- Ed25519 signed proofs
- Public verification key
- Machine-readable results
- 30-day observation retention

## Use cases

- API documentation change detection
- OpenAPI specification monitoring
- Website content monitoring
- Agent workflow integrity checks
- Verifiable evidence of observed changes

## Install

    npm ci

## Unpaid preflight

    node index.mjs change-proof

No wallet or private key is required.

The client verifies the price, network, USDC contract
and expected payment recipient.

## Configure paid requests

    cp .env.example .env

Set your wallet private key locally:

    PRIVATE_KEY=0xYOUR_PRIVATE_KEY_HERE

Never commit your private key or .env file.
Use a dedicated wallet with limited funds.

## Execute a paid request

    node index.mjs change-proof --pay 0.003

## Example request

    {
      "url": "https://api.extendivo.com/contract-guard/openapi.json"
    }

The included example monitors the Extendivo ContractGuard
OpenAPI specification.

## Proof verification

Public verification key:

https://api.extendivo.com/change-proof/public-key.json

Signed proofs provide evidence of observations made by
ChangeProof. They do not establish the truth or accuracy
of the source content.

An unchanged result does not guarantee that no temporary
changes occurred between observations.

## Payment safety

- Unpaid mode is the default.
- Explicit payment approval is required.
- Unexpected payment requirements are rejected.
- HTTP redirects are not followed by the payment client.
- Uncertain payments are never automatically retried.
- Review settlement status before authorizing another payment.
- Reported settlement is not independent on-chain verification.

## Official resources

- Website: https://extendivo.com
- Documentation: https://api.extendivo.com/docs/
- OpenAPI: https://api.extendivo.com/portfolio/openapi.json
- Portfolio: https://github.com/Extendivo/extendivo-apis

## Repository scope

Public client integration example only.
The hosted API implementation remains proprietary.
