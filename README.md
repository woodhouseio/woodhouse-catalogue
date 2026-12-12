# woodhouse-catalogue

The signed catalogue of official Woodhouse clients (bridges and reactors)
that woodhouse-core can install. Core fetches from here on its own. Nothing
in this repo needs to be installed by hand.

## Layout

| Path | Contents |
| --- | --- |
| `channels/<channel>/index.json` | Catalogue index for the channel (`beta`, `stable`) |
| `channels/<channel>/index.json.sig` | Detached index signature (base64) |
| `keys/catalogue.pub` | Public key core verifies with |

Client images live on GHCR (`ghcr.io/woodhouseio/<client>`). The index pins
each version by digest, so the registry is not trusted: only images listed in
a signed index are installed.

## Verification

Core accepts an index only if all of these hold:

1. The signature verifies against `keys/catalogue.pub` (ML-DSA-65, FIPS 204,
   context string `woodhouse-catalogue index v1`).
2. The index is for the channel core asked for.
3. `expires` has not passed. The index is re-signed regularly, so an
   expired index means the publisher has stopped publishing.
4. `serial` is not lower than the last one core accepted (no rollback).

Key fingerprint (sha256 of the FIPS 204 public key):
`524f1e41f9e6ff36c29755854de75df8a405409d26d386738e17d3bbebed16b5`

The index format and the `whcatalogue` tool that writes it are in
[woodhouse-sign](https://github.com/woodhouseio/woodhouse-sign).
