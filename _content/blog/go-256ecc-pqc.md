---
title: Go, 256-bit ECC, and Post-Quantum Cryptography
date: 2026-12-17
by:
- Filippo Valsorda (Geomys)
- Neal Patel (Google)
summary: How the latest Go release incorporates the NSA’s guidance towards post-quantum cryptography.
---

On December 2, 2026, the U.S. National Security Agency issued [an advisory][]
urging an immediate transition to post-quantum cryptography following recent
cryptographic discoveries disclosed by frontier AI companies.

The Go project has been working on enabling the transition to post-quantum
cryptography for years, and we are in a good position to protect Go users. We
recommend that developers update to Go 1.27.5 and Go 1.26.12 released on
December 8, 2026. We encourage Go users to remain ready to update Go programs to
the latest toolchains as they are released over the coming months.

## The Go Checksum Database

The security of the Go software supply chain rests on the [Go Checksum
Database][]. Its transparency log now carries both a legacy Ed25519 signature
and a [new ML-DSA-44 signature][].

From Go 1.26.12, Go 1.27.5, and Go 1.28 onwards, `cmd/go` verifies **both**
signatures on the transparency log when downloading Go modules.

*We strongly recommend upgrading your local toolchain and CI systems which
may fetch `go.sum` lines for new or updated dependencies, or
[toolchain updates](/doc/toolchain).*

While older toolchains will continue to work, they should not be considered
secure indefinitely or against every attacker.

## Confidentiality in TLS

`crypto/tls` has supported and preferred the post-quantum hybrid
`X25519MLKEM768` since Go 1.24. TLS connections with other modern peers, for
example browsers, are safe against passive attackers and
harvest-now-decrypt-later (HNDL) attacks. We took action to further protect
connections with legacy peers while allowing you to easily apply stricter
policies.

*Ensure that you are not setting [`tls.Config.CurvePreferences`][], and that
`go.mod` version is not older than `go 1.24`, which may unintentionally
disable post-quantum key exchanges.*

### Changes to default behavior

From Go 1.26.12, Go 1.27.5, and Go 1.28, `crypto/tls` clients negotiating TLS
1.3 will send only `X25519MLKEM768` and P-384 key shares. We evaluated data
indicating this will avoid negotiating X25519 or P-256 with some legacy servers.
However, it will increase latency for connections to servers that support
neither of these key shares. Moreover, all clients and TLS 1.3 servers now
prefer P-384 and P-521 over X25519/P-256 by default. You can restore the
previous behavior with the `tlsdemote256ecc=0` [GODEBUG setting][].

Unlike clients, `crypto/tls` servers negotiating TLS 1.3 currently do not force
an additional round-trip to upgrade X25519/P-256 key shares to P-384 or P-521.
Similarly, TLS 1.2 servers still [respect the client’s preference
order](/issue/83948). We may change this in the future.

These changes have a significant CPU cost on the client side. In our testing, we
measured 26%-33% higher client CPU usage per handshake when connecting to a
PQ-capable server; 110%-147% connecting to other TLS 1.3 servers; and 129%-175%
connecting to TLS 1.2 servers. [We are actively working to improve
this.](/issue/83950)

Note that while the performance cost of connecting to non-PQ servers is
unavoidable for security, the cost of connecting to PQ-capable servers is the
result of TLS 1.3 proactively sending key shares before knowing what the server
supports. You can avoid that by either using the `tlskex=pq` [GODEBUG setting][]
(see below) or combining the `tlskex=no256ecc` and `tlsdemote256ecc=0` settings.
The latter configuration will still connect to non-PQ TLS 1.3 servers that
support P-384 or P-521, at the cost of an extra round-trip.

### Opt-in changes

In addition to re-ordering default choices, we introduced a new [GODEBUG
setting][] to easily enforce stricter policies. A similar GODEBUG setting for
TLS authentication is documented below. Presently, default behavior remains
unchanged if these two GODEBUGs are **not** set. We may change the defaults
in the future.

* With setting `tlskex=pq`, TLS connections **require** post-quantum key
  exchanges as well as TLS 1.3.
* With setting `tlskex=no256ecc`, only standalone X25519/P-256 key exchanges are
  disabled.

*We expect `tlskex=no256ecc` to be practical in many settings and recommend
rolling it out now if possible.*

## Authentication in TLS

Post-quantum TLS authentication is not as available as post-quantum TLS
confidentiality.

If you rely on publicly trusted certificates (for example, those that work in
browsers), there is no available action at this time. [Chrome][], [Apple][],
[Mozilla][], and [Microsoft][] announced that they plan to stop trusting P-256
CAs by March 15, 2027. We are planning on implementing a similar change for
publicly trusted chains. We are also monitoring the evolution of WebPKI towards
Merkle Tree Certificates which aim to provide post-quantum authentication without
blowing up TLS handshakes.

If you rely on private roots, you can use ML-DSA certificates (since Go 1.27) or
P-384, P-521, or RSA certificates. We also introduced a new [GODEBUG setting][]
to easily enforce stricter policies:

* With `tlsauth=no256ecc`, P-256 and Ed25519 keys are rejected while RSA, P-384,
  P-521, and ML-DSA keys continue to function.
* With `tlsauth=pq` (not supported in Go 1.26), only ML-DSA keys continue to
  work. This is enforced for the entire verified chain.

Unfortunately, a change we made in Go 1.27.4 to work around broken middleboxes
is causing interoperability issues with some TLS servers offering ML-DSA chains.
[We are actively working on this.](/issue/84037)

## Confidentiality in SSH

From `golang.org/x/crypto` v0.38.0, the `ssh` package has supported and
preferred the post-quantum `mlkem768x25519-sha256` key exchange when built with
Go 1.24 or later. Connections that negotiate it, such as those with OpenSSH 9.9
or later, are protected against passive and HNDL attacks.

Since v0.62.0, the `ssh` package prefers post-quantum, P-384, P-521, and 3072+
bit Diffie-Hellman key exchanges over `curve25519-sha256` and
`ecdh-sha2-nistp256`.

To require post-quantum key exchange, set `KeyExchanges` to
`[]string{ssh.KeyExchangeMLKEM768X25519}`. Connections to peers that do not
support it will fail rather than fall back to a classical key exchange.

*If you set [`ssh.Config.KeyExchanges`][], ensure your list includes
`ssh.KeyExchangeMLKEM768X25519`.*

## Authentication in SSH

From `golang.org/x/crypto` v0.60.0, programs using the `ssh` package and built
with Go 1.27 or later can use `ssh-mldsa44-ed25519` keys to authenticate hosts
and users. This is the composite key type supported by OpenSSH 10.6 or later.

Standalone ML-DSA keys have been available since v0.58.0 but are not currently
supported by OpenSSH.

Note that to prevent breakages in uses of [`ssh.FixedHostKey`][], Go clients
don’t signal a preference for post-quantum host keys. To migrate, distribute the
new host key to clients, then configure [`ssh.ClientConfig.HostKeyAlgorithms`][]
to prefer it.

We are considering a number of additional changes to `golang.org/x/crypto/ssh`
including but not limited to: GODEBUG settings similar to the `crypto/tls` ones,
additional P-384-based signature algorithms, [host key rotation
support](/issue/37245), optimizing and enabling by default larger Diffie-Hellman
moduli, and potentially adding `sntrup761x25519-sha512@openssh.com` key exchange
support for older OpenSSH versions.

## FIPS 140-3 compliance

Go 1.26.12, Go 1.27.5, and Go 1.28 also ship the final validated version of Go
Cryptographic Module v1.26.0, covered by [CMVP certificate #5581][].

Go Cryptographic Module v1.26.0 is the first version to include ML-DSA (ML-KEM
was already in the first validated version). All ML-DSA options, `tlsauth=pq`
behavior, and ML-DSA Checksum Database signatures are unavailable when
building with Go Cryptographic Module v1.0.0.

*For those using GOFIPS140, we recommend using `GOFIPS140=v1.26.0` to take
advantage of the new validated module with ML-DSA support.*

Note that `GOFIPS140=certified` still selects Go Cryptographic Module v1.0.0
until the upcoming Go 1.28. See the [Go FIPS 140-3
documentation](/doc/security/fips140#go-cryptographic-module-v1260) for more
details.

## Looking forward

The Go project remains well-positioned to act swiftly and safely against threats
to widely used cryptosystems. In addition, we continue to lean heavily on the
feedback from the Go community as we make precautionary changes such as the ones
discussed above.

We will continue monitoring the rapidly evolving developments in the space and
helping to ensure that Go users can transition to post-quantum cryptography
smoothly.

[an advisory]: https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
[Go Checksum Database]: https://sum.golang.org/
[new ML-DSA-44 signature]: https://sum.golang.org/latest
[`tls.Config.CurvePreferences`]: https://pkg.go.dev/crypto/tls#Config.CurvePreferences
[GODEBUG setting]: /doc/godebug
[Chrome]: https://blog.google/security/keeping-https-connections-safe-in-chrome/
[Apple]: https://github.com/apple/apple-root-program/blob/main/policy.md#171-ecdsa-p-256-keys-in-ca-certificates
[Mozilla]: https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c
[Microsoft]: https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/
[`ssh.Config.KeyExchanges`]: https://pkg.go.dev/golang.org/x/crypto/ssh#Config
[`ssh.FixedHostKey`]: https://pkg.go.dev/golang.org/x/crypto/ssh#FixedHostKey
[`ssh.ClientConfig.HostKeyAlgorithms`]: https://pkg.go.dev/golang.org/x/crypto/ssh#ClientConfig
[CMVP certificate #5581]: https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5581
