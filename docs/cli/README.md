# kryptos CLI

- Version: generated from source
- OpenCLI: `0.1-draft`

Command-line reference for `kryptos CLI`. Available command areas include pfx, base64, base64url, hmacmd5, hmacsha1, hmacsha256, and more.

Kryptos

## Table of Contents

- [Overview](#overview)
- [Root Options](#root-options)
- [Commands](#commands)
  - [base64](#command-base64)
    - [base64 decode](#command-base64-decode)
    - [base64 encode](#command-base64-encode)
  - [base64url](#command-base64url)
    - [base64url decode](#command-base64url-decode)
    - [base64url encode](#command-base64url-encode)
  - [hmacmd5](#command-hmacmd5)
    - [hmacmd5 hash](#command-hmacmd5-hash)
  - [hmacsha1](#command-hmacsha1)
    - [hmacsha1 hash](#command-hmacsha1-hash)
  - [hmacsha256](#command-hmacsha256)
    - [hmacsha256 hash](#command-hmacsha256-hash)
  - [hmacsha384](#command-hmacsha384)
    - [hmacsha384 hash](#command-hmacsha384-hash)
  - [hmacsha512](#command-hmacsha512)
    - [hmacsha512 hash](#command-hmacsha512-hash)
  - [jwt](#command-jwt)
    - [jwt decode](#command-jwt-decode)
  - [md5](#command-md5)
    - [md5 hash](#command-md5-hash)
  - [oid](#command-oid)
  - [pfx](#command-pfx)
    - [pfx create](#command-pfx-create)
    - [pfx decrypt](#command-pfx-decrypt)
    - [pfx encrypt](#command-pfx-encrypt)
    - [pfx info](#command-pfx-info)
  - [rng](#command-rng)
  - [sha1](#command-sha1)
    - [sha1 hash](#command-sha1-hash)
  - [sha256](#command-sha256)
    - [sha256 hash](#command-sha256-hash)
  - [sha384](#command-sha384)
    - [sha384 hash](#command-sha384-hash)
  - [sha512](#command-sha512)
    - [sha512 hash](#command-sha512-hash)
  - [sri](#command-sri)
    - [sri hash](#command-sri-hash)
  - [uuid](#command-uuid)
  - [zip](#command-zip)
    - [zip info](#command-zip-info)

<a id="overview"></a>
## Overview

### CLI Scope

- Top-level command groups: `19`
- Documented commands: `40`
- Leaf commands: `24`

### Available Commands

- [base64](#command-base64) — Base64
- [base64url](#command-base64url) — Base64 URL
- [hmacmd5](#command-hmacmd5) — Hash based Message Authentication Code - MD5
- [hmacsha1](#command-hmacsha1) — Hash based Message Authentication Code - SHA1
- [hmacsha256](#command-hmacsha256) — Hash based Message Authentication Code - SHA256
- [hmacsha384](#command-hmacsha384) — Hash based Message Authentication Code - SHA384
- [hmacsha512](#command-hmacsha512) — Hash based Message Authentication Code - SHA512
- [jwt](#command-jwt) — JSON Web Token
- [md5](#command-md5) — Message Digest 5
- [oid](#command-oid) — Cryptographic object identifier
- [pfx](#command-pfx) — PFX, PKCS #12
- [rng](#command-rng) — Random Number Generator
- [sha1](#command-sha1) — Secure Hash Algorithm 1
- [sha256](#command-sha256) — Secure Hash Algorithm 2 - 256
- [sha384](#command-sha384) — Secure Hash Algorithm 2 - 384
- [sha512](#command-sha512) — Secure Hash Algorithm 2 - 512
- [sri](#command-sri) — Subresource Integrity
- [uuid](#command-uuid) — Universally Unique Identifier
- [zip](#command-zip) — Zip Archive


<a id="root-options"></a>
## Root Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --version | — | flag | No | No | Declared | — | Show version information | — |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |


<a id="commands"></a>
## Commands

<a id="command-base64"></a>
## `base64`

Base64

### Subcommands

- `decode` — Decode
- `encode` — Encode

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-base64-decode"></a>
### `base64 decode`

Decode

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --text | -t | <TEXT> | No | No | Declared | — | Input Text | TEXT · required · arity 1 |
| --input | -i | <INPUT> | No | No | Declared | — | Input file path | INPUT · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-base64-encode"></a>
### `base64 encode`

Encode

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --text | -t | <TEXT> | No | No | Declared | — | Input Text | TEXT · required · arity 1 |
| --input | -i | <INPUT> | No | No | Declared | — | Input file path | INPUT · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-base64url"></a>
## `base64url`

Base64 URL

### Subcommands

- `decode` — Decode
- `encode` — Encode

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-base64url-decode"></a>
### `base64url decode`

Decode

<a id="command-base64url-encode"></a>
### `base64url encode`

Encode

<a id="command-hmacmd5"></a>
## `hmacmd5`

Hash based Message Authentication Code - MD5

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-hmacmd5-hash"></a>
### `hmacmd5 hash`

Hash

<a id="command-hmacsha1"></a>
## `hmacsha1`

Hash based Message Authentication Code - SHA1

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-hmacsha1-hash"></a>
### `hmacsha1 hash`

Hash

<a id="command-hmacsha256"></a>
## `hmacsha256`

Hash based Message Authentication Code - SHA256

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-hmacsha256-hash"></a>
### `hmacsha256 hash`

Hash

<a id="command-hmacsha384"></a>
## `hmacsha384`

Hash based Message Authentication Code - SHA384

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-hmacsha384-hash"></a>
### `hmacsha384 hash`

Hash

<a id="command-hmacsha512"></a>
## `hmacsha512`

Hash based Message Authentication Code - SHA512

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-hmacsha512-hash"></a>
### `hmacsha512 hash`

Hash

<a id="command-jwt"></a>
## `jwt`

JSON Web Token

### Subcommands

- `decode` — Decode

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-jwt-decode"></a>
### `jwt decode`

Decode

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --text | -t | <TEXT> | No | No | Declared | — | Input Text | TEXT · required · arity 1 |
| --input | -i | <INPUT> | No | No | Declared | — | Input file path | INPUT · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-md5"></a>
## `md5`

Message Digest 5

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-md5-hash"></a>
### `md5 hash`

Hash

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --text | -t | <TEXT> | No | No | Declared | — | Input Text | TEXT · required · arity 1 |
| --input | -i | <INPUT> | No | No | Declared | — | Input file path | INPUT · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-oid"></a>
## `oid`

Cryptographic object identifier

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --text | -t | <TEXT> | No | No | Declared | — | Input Text | TEXT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-pfx"></a>
## `pfx`

PFX, PKCS #12

### Subcommands

- `create` — Create Self Signed Certificate
- `decrypt` — Decrypt
- `encrypt` — Encrypt
- `info` — Information

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-pfx-create"></a>
### `pfx create`

Create Self Signed Certificate

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --subjecttext | -st | <SUBJECTTEXT> | No | No | Declared | — | Subject Text | SUBJECTTEXT · required · arity 1 |
| --keytext | -kt | <KEYTEXT> | No | No | Declared | — | Key Text | KEYTEXT · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-pfx-decrypt"></a>
### `pfx decrypt`

Decrypt

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --text | -t | <TEXT> | No | No | Declared | — | Input Text | TEXT · required · arity 1 |
| --input | -i | <INPUT> | No | No | Declared | — | Input file path | INPUT · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --certinput | -ci | <CERTINPUT> | No | No | Declared | — | Certificate file path (.pfx) | CERTINPUT · required · arity 1 |
| --keytext | -kt | <KEYTEXT> | No | No | Declared | — | Key Text | KEYTEXT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-pfx-encrypt"></a>
### `pfx encrypt`

Encrypt

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --text | -t | <TEXT> | No | No | Declared | — | Input Text | TEXT · required · arity 1 |
| --input | -i | <INPUT> | No | No | Declared | — | Input file path | INPUT · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --certinput | -ci | <CERTINPUT> | No | No | Declared | — | Certificate file path (.pfx) | CERTINPUT · required · arity 1 |
| --keytext | -kt | <KEYTEXT> | No | No | Declared | — | Key Text | KEYTEXT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-pfx-info"></a>
### `pfx info`

Information

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --certinput | -ci | <CERTINPUT> | No | No | Declared | — | Certificate file path (.pfx) | CERTINPUT · required · arity 1 |
| --keytext | -kt | <KEYTEXT> | No | No | Declared | — | Key Text | KEYTEXT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-rng"></a>
## `rng`

Random Number Generator

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --max | -m | <MAX> | No | No | Declared | — | Maximum (exclusive) | MAX · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-sha1"></a>
## `sha1`

Secure Hash Algorithm 1

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-sha1-hash"></a>
### `sha1 hash`

Hash

<a id="command-sha256"></a>
## `sha256`

Secure Hash Algorithm 2 - 256

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-sha256-hash"></a>
### `sha256 hash`

Hash

<a id="command-sha384"></a>
## `sha384`

Secure Hash Algorithm 2 - 384

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-sha384-hash"></a>
### `sha384 hash`

Hash

<a id="command-sha512"></a>
## `sha512`

Secure Hash Algorithm 2 - 512

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-sha512-hash"></a>
### `sha512 hash`

Hash

<a id="command-sri"></a>
## `sri`

Subresource Integrity

### Subcommands

- `hash` — Hash

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-sri-hash"></a>
### `sri hash`

Hash

<a id="command-uuid"></a>
## `uuid`

Universally Unique Identifier

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --no-hyphens | -n, --no-dash | flag | No | No | Declared | — | No Hyphens | — |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-zip"></a>
## `zip`

Zip Archive

### Subcommands

- `info` — Zip File Information

### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |

<a id="command-zip-info"></a>
### `zip info`

Zip File Information

#### Options

| Name | Aliases | Value | Required | Recursive | Scope | Group | Description | Arguments |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| --input | -i | <INPUT> | No | No | Declared | — | Input file path | INPUT · required · arity 1 |
| --output | -o | <OUTPUT> | No | No | Declared | — | Output file path | OUTPUT · required · arity 1 |
| --help | -?, -h | flag | No | No | Declared | — | Show help and usage information | — |
