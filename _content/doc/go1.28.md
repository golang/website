---
title: Go 1.28 Release Notes
template: false
---

<style>
  main ul li { margin: 0.5em 0; }
</style>

## DRAFT RELEASE NOTES — Introduction to Go 1.28 {#introduction}

**Go 1.28 is not yet released. These are work-in-progress release notes.
Go 1.28 is expected to be released in February 2027.**

## Changes to the language {#language}

<!-- go.dev/issue/12854 -->

Go 1.28 allows [omitting the type](/ref/spec#Omitting_composite_literal_types)
of a [composite literal](/ref/spec#Composite_literals) whenever its type can be
[inferred](/issue/12854) from [assignment context](/ref/spec#Assignability).
Previously, a composite literal could omit its type only when appearing within
an enclosing array, slice, or map literal.

```
type Point struct{ X, Y float64 }

var origin Point  = {}      // Point{}
var ptr    *Point = {1, 2}  // &Point{1, 2}
```

<!-- go.dev/issue/3939 -->

Starting with Go 1.28, the [conversion](/ref/spec#Conversions_to_and_from_a_string_type)
of an integer value `x` to a string type is valid only if `x`'s underlying type is `byte`
or `rune`, or if `x` is an untyped rune constant.
The ability to convert any integer value to a string type has been removed.
This new restriction lifts a long-existing `vet` check to the language level.
See [issue #3939](/issue/3939) for a discussion of this change.

```
string('a')     // "a"
string(97)      // invalid: 97 is not a rune constant
```

## Tools {#tools}

### Go command {#go-command}

<!-- go.dev/issue/81250 -->
The `GOFIPS140=certified` alias now selects v1.26.0 of the
[FIPS 140-3 Go Cryptographic Module](/doc/security/fips140), which obtained
[CMVP Certificate #5581](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5581).

<!-- go.dev/issue/60338 -->
The `GOAMD64` environment variable now accepts a new value `local`,
which selects the highest microarchitecture level (`v1`–`v4`) supported by
the local CPU.

<!-- go.dev/issue/83639 -->
When verifying signatures from `sum.golang.org`, the Go command now requires an
ML-DSA-44 signature in addition to the existing Ed25519 signature. Setting
`GOSUMDB` to explicitly use only the Ed25519 key
(`GOSUMDB=sum.golang.org+033de0ae+Ac4zctda0e5eza+HJyk9SxEdh+s3Ux18htTTAD8OuAn8`)
restores the previous behavior.

### Vet {#vet}

<!-- go.dev/issue/17747 -->
The new [`scannererr`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/scannererr)
analyzer checks for failure to handle scanner errors after a loop
around [`bufio.Scanner.Scan`](/pkg/bufio#Scanner.Scan), which may cause scanning or I/O errors to
go unreported.

The [`sqlrowserr`](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/sqlrowserr)
analyzer performs a similar check for loops around [`sql.Rows.Next`](/pkg/database/sql#Rows.Next),
so that iteration errors are correctly distinguished from a smaller result.

## Runtime {#runtime}

### Process memory profile {#procmem-profile}
<!-- go.dev/issue/79179 -->

A new profile type that breaks down the process's memory usage into Go and
non-Go memory is now available.
It can be accessed as `procmem` via [`runtime/pprof.Lookup`](/pkg/runtime/pprof#Lookup)
and [`net/http/pprof`](/pkg/net/http/pprof).

Go developers are often confused when the heap profile shows less than half of
a process's resident set size (RSS).
That's because it only accounts for live heap objects, leaving out dead objects
(often around half the heap under default GC settings) and other Go and non-Go
memory.

The `procmem` profile closes this gap.
Go memory is taken from [`runtime/metrics`](/pkg/runtime/metrics) and split
into the heap, stacks, and runtime metadata. The heap includes sampled live and
dead objects from the most recent GC cycle.
Non-Go memory, such as C allocations, is estimated from OS memory statistics
(currently RSS on Linux and Darwin), so the profile typically totals RSS. On
Linux, it is further split into file-backed/shared and anonymous memory.

Since `procmem` is a superset of the `inuse_space` heap profile, it should be
preferred for most uses.

The runtime work supporting `procmem` can be disabled with
`GODEBUG=procmemprofile=0`. If you encounter a need to set this `GODEBUG`, please [file an issue](/issue/new).

Special thanks to Felix Geisendörfer and Nick Ripley at Datadog for
contributing this work.

## Compiler {#compiler}

<!-- go.dev/issue/83032 -->

[Generic type aliases](/ref/spec#Alias_declarations) were introduced in
[Go 1.24](/doc/go1.24#language), but due to an oversight, the compiler and
[`go/types`](/pkg/go/types) checked for language version Go 1.23 instead of Go 1.24.
Starting with Go 1.28, declaring a generic type alias requires language
version Go 1.24 or later. Packages targeting Go 1.23 (for instance, via
`go 1.23` in `go.mod`) that declare generic type aliases will now be
rejected unless updated to at least `go 1.24`.
See [issue #83032](/issue/83032).

<!-- go.dev/issue/83837 -->
The compiler now rejects the conversion of a value to an interface type
if the type contains [`runtime/cgo.Incomplete`](/pkg/runtime/cgo#Incomplete), such as a C struct type
that is declared but not defined. Go does not necessarily have complete
size or layout information for these types, so they must not be
allocated on the Go heap, or copied by Go. A pointer to such a value can
still be converted to an interface type.

## Linker {#linker}

<!-- go.dev/issue/62577 -->
<!-- go.dev/issue/82729 -->
On macOS and iOS, the linker now supports emitting DWARF debug information
into a separate file in `<out>.dSYM/Contents/Resources/DWARF/<out>`, instead
of combining it into the output binary.
By default, split DWARF is enabled for `-buildmode=c-shared` and
`-buildmode=plugin`, and disabled for executables.
(On macOS, `-buildmode=c-shared` previously defaulted to `-w` to omit DWARF;
it now emits split DWARF by default.)
When split DWARF is enabled, `go build` and `go test -c` output the `.dSYM`
directory alongside the built binary, whereas `go install` does not install
the `.dSYM` directory.
`go clean` removes it along with the binary.

The `.dSYM` directory follows the platform convention used by the C toolchain
and the `dsymutil` tool.
LLDB understands this convention and will load the debug information automatically
from the split DWARF file.
(Note: LLDB does not understand compressed DWARF, so the binary needs to be
built with the `-ldflags=-compressdwarf=0` build option.)
<!-- TODO: mention Delve once Delve supports it -->
The [`debug/macho.File.DWARF`](/pkg/debug/macho#File.DWARF) method is also
updated to load the debug information from the split DWARF file if available.

A linker command line option `-splitdwarf` can be used to enable or disable
split DWARF.
This option may be removed in a future Go release.

## Bootstrap {#bootstrap}

<!-- go.dev/issue/69315 -->
As mentioned in the [Go 1.26 release notes](/doc/go1.26#bootstrap), Go 1.28 now requires
Go 1.26.0 or later for bootstrap.
We expect that Go 1.30 will require a minor release of Go 1.28 or later for bootstrap.

## Standard library {#library}

### SIMD {#simd}

The new [`simd`](/pkg/simd) and [`simd/archsimd`](/pkg/simd/archsimd) packages provide access to SIMD
(single instruction, multiple data) operations. The [`simd`](/pkg/simd) package
provides portable, vector-size-agnostic types and operations, and the
[`simd/archsimd`](/pkg/simd/archsimd) package provides architecture-specific vector types and
operations on amd64, arm64, and WebAssembly.

These packages, and the compiler support for them, can be disabled by
setting `GOEXPERIMENT=nosimdstable` at build time. This setting is
expected to be removed in a future release.

Additional, experimental API, including arm64 SVE support, is available
by setting `GOEXPERIMENT=simd` at build time. That API is not subject
to the Go 1 compatibility promise.

TODO: Expand.
<!-- go.dev/issue/83009 -->

### Minor changes to the library {#minor_library_changes}

#### [`crypto/ecdsa`](/pkg/crypto/ecdsa/)

<!-- 6-stdlib/99-minor/crypto/ecdsa/hashlen.md -->
[`SignASN1`](/pkg/crypto/ecdsa#SignASN1), [`Sign`](/pkg/crypto/ecdsa#Sign), and [`PrivateKey.Sign`](/pkg/crypto/ecdsa#PrivateKey.Sign) now return an error, and [`VerifyASN1`](/pkg/crypto/ecdsa#VerifyASN1)
and [`Verify`](/pkg/crypto/ecdsa#Verify) now return false, if the hash is shorter than 16 bytes or longer
than 64 bytes. Such inputs are not the output of a supported hash function, and
suggest a message is being passed instead of its hash, which can be severely
insecure.

#### [`crypto/tls`](/pkg/crypto/tls/)

<!-- 6-stdlib/99-minor/crypto/tls/81199.md -->
The `signature_algorithms_cert` extension is no longer sent, because some
middleboxes reject it when it includes ML-DSA. As a result, support for SHA-1
signatures in certificates is no longer advertised by default. The extension
can be re-enabled, without ML-DSA, with the `tlssigalgscert=1` `GODEBUG` option.

<!-- 6-stdlib/99-minor/crypto/tls/82402.md -->
Clients now check server certificates against a local
[UPKI revocation cache](https://c2sp.org/upki-revocation) and reject
certificates the cache reports as revoked. For programs targeting Go 1.28
or later, checking is on by default whenever a cache is found, so a
program's behavior can change when its host
starts running a cache updater such as `upki fetch`, which some operating
system distributions ship. The cache is looked for in the user cache
directory and then the system cache directory: `~/.cache/upki/revocation`
and `/var/cache/upki/revocation` on Linux and other Unix systems,
`~/Library/Caches/dev.rustls.upki/revocation` and
`/Library/Caches/dev.rustls.upki/revocation` on macOS, and
`%LocalAppData%\rustls\upki\cache\revocation` and
`%ProgramData%\rustls\upki\cache\revocation` on Windows. Certificates the
cache has no information about, and certificates without embedded Signed
Certificate Timestamps, are accepted. Revocation lookups require a cache
and a certificate chain verified by the TLS client. This includes the ECH
public-name certificate when ECH is rejected and
[`Config.EncryptedClientHelloRejectionVerify`](/pkg/crypto/tls#Config.EncryptedClientHelloRejectionVerify) is nil, even when
[`Config.InsecureSkipVerify`](/pkg/crypto/tls#Config.InsecureSkipVerify) is set.

The new [`Config.UPKIRevocation`](/pkg/crypto/tls#Config.UPKIRevocation) field, of type [`UPKIRevocationConfig`](/pkg/crypto/tls#UPKIRevocationConfig),
selects a cache directory explicitly, adjusts the policy for inconclusive
checks, or opts out with its `Disabled` field. Automatic discovery skips
missing or inaccessible cache paths. Applications can set
[`UPKIRevocationConfig.MissingData`](/pkg/crypto/tls#UPKIRevocationConfig.MissingData) to [`UPKIRevocationPolicyReject`](/pkg/crypto/tls#UPKIRevocationPolicyReject) to require
an available index for lookups, or to [`UPKIRevocationPolicyAllow`](/pkg/crypto/tls#UPKIRevocationPolicyAllow) to tolerate
an unavailable index in an explicitly configured cache. A malformed embedded
SCT extension causes verification to fail when a cache is explicitly
configured or found during discovery. A revoked certificate is
reported as a [`CertificateVerificationError`](/pkg/crypto/tls#CertificateVerificationError) wrapping [`ErrUPKIRevoked`](/pkg/crypto/tls#ErrUPKIRevoked).
The [`GODEBUG` setting](/doc/godebug) `tlsupki=0` disables checking with
the platform-default cache. Programs targeting Go 1.27 or earlier use this
setting by default and can opt in with `tlsupki=1`.

#### [`crypto/x509`](/pkg/crypto/x509/)

<!-- 6-stdlib/99-minor/crypto/x509/79860.md -->
[`ParseCertificate`](/pkg/crypto/x509#ParseCertificate), [`ParseCertificateRequest`](/pkg/crypto/x509#ParseCertificateRequest), [`ParseRevocationList`](/pkg/crypto/x509#ParseRevocationList) and
[`ParsePKIXPublicKey`](/pkg/crypto/x509#ParsePKIXPublicKey) now reject trailing data after the parameters of an
AlgorithmIdentifier, after the RSAPublicKey structure of an RSA public key
and after its public exponent, and after the named curve of an ECDSA public key.

[`ParseECPrivateKey`](/pkg/crypto/x509#ParseECPrivateKey) now rejects trailing data after the ECPrivateKey
structure, matching [`ParsePKCS1PrivateKey`](/pkg/crypto/x509#ParsePKCS1PrivateKey). This also applies to EC keys
embedded in PKCS #8 and parsed with [`ParsePKCS8PrivateKey`](/pkg/crypto/x509#ParsePKCS8PrivateKey).

<!-- 6-stdlib/99-minor/crypto/x509/81798.md -->
[`ParseCertificate`](/pkg/crypto/x509#ParseCertificate) and [`ParseCertificateRequest`](/pkg/crypto/x509#ParseCertificateRequest) now reject trailing data
after the value of the key usage, basic constraints, subject alternative
name, extended key usage and certificate policies extensions.

<!-- 6-stdlib/99-minor/crypto/x509/params.md -->
Signature algorithm parameters other than NULL or absent for RSA PKCS #1 v1.5
and ECDSA are no longer accepted in certificates, certificate requests, and
revocation lists.

#### [`debug/macho`](/pkg/debug/macho/)

<!-- 6-stdlib/99-minor/debug/macho/62577.md -->
If a Mach-O file does not contain DWARF sections, [`File.DWARF`](/pkg/debug/macho#File.DWARF) now loads
the debug information from the associated split DWARF file in
`<file>.dSYM/Contents/Resources/DWARF/<file>` if available.

#### [`debug/pe`](/pkg/debug/pe/)

<!-- 6-stdlib/99-minor/debug/pe/81594.md -->
The [`ImportDirectory`](/pkg/debug/pe#ImportDirectory) type is now marked as deprecated.
It was exported by accident, is an internal detail of the package,
and should not be used directly.

#### [`embed`](/pkg/embed/)

<!-- 6-stdlib/99-minor/embed/80822.md -->
<!-- go.dev/issue/80822 -->

The `ReadAt` methods of files returned by [`embed.FS`](/pkg/embed#FS) now return
[`io.EOF`](/pkg/io#EOF) when called with an offset at or beyond the end of the
file, as required by [`io.ReaderAt`](/pkg/io#ReaderAt).

#### [`encoding/base32`](/pkg/encoding/base32/)

<!-- 6-stdlib/99-minor/encoding/base32/20235.md -->
[`Encoding.EncodedLen`](/pkg/encoding/base32#Encoding.EncodedLen) now panics if the encoded length overflows `int`,
rather than returning a negative number.

#### [`encoding/base64`](/pkg/encoding/base64/)

<!-- 6-stdlib/99-minor/encoding/base64/20235.md -->
[`Encoding.EncodedLen`](/pkg/encoding/base64#Encoding.EncodedLen) now panics if the encoded length overflows `int`,
rather than returning a negative number.

#### [`flag`](/pkg/flag/)

<!-- 6-stdlib/99-minor/flag/65675.md -->
The new [`FlagSet.All`](/pkg/flag#FlagSet.All) method returns an iterator over all the flags in the `FlagSet`;
the function [`All`](/pkg/flag#All) does the same for the global [`CommandLine`](/pkg/flag#CommandLine) flag set.
The new [`Flag.IsSet`](/pkg/flag#Flag.IsSet) field indicates whether the flag has been set.

#### [`go/analysis`](/pkg/go/analysis/)

<!-- 6-stdlib/99-minor/go/analysis/82465.md -->
<!-- go.dev/issue/82465 -->

The API of the Go analysis framework, first published in 2019 at
[`golang.org/x/tools/go/analysis`](https://pkg.go.dev/golang.org/x/tools/go/analysis) as part of the Go 1.12 reorganization
of `cmd/vet`, is now part of the standard library.
The new [`go/analysis`](/pkg/go/analysis) package declares the types, such as [`Analyzer`](/pkg/go/analysis#Analyzer),
[`Pass`](/pkg/go/analysis#Pass), and [`Diagnostic`](/pkg/go/analysis#Diagnostic), that define the interface between analysis
drivers (such as `cmd/vet`, `gopls`, and `staticcheck`), and specific
analyzers (sometimes called checks or linters).
Aside from the package name, the actual API is identical.

<!-- TODO: I will expand this into a whole section of the
     release notes when the #82464 work lands. --adonovan
-->

#### [`go/build`](/pkg/go/build/)

<!-- 6-stdlib/99-minor/go/build/75129.md -->
The [`ArchChar`](/pkg/go/build#ArchChar) function is deprecated, as it no longer varies by architecture.

#### [`go/doc`](/pkg/go/doc/)

<!-- 6-stdlib/99-minor/go/doc/80118.md -->
The new [`Deprecated`](/pkg/go/doc#Deprecated) function reports the deprecation notice in a doc comment, if any.

#### [`go/parser`](/pkg/go/parser/)

<!-- 6-stdlib/99-minor/go/parser/79802.md -->
The [`ResolveFile`](/pkg/go/parser#ResolveFile) function performs legacy syntactic identifier
resolution on an [`ast.File`](/pkg/go/ast#File) syntax tree. This resolution is
deprecated; new applications should instead use [`go/types`](/pkg/go/types).
This function is provided to ease the transition away from the old
resolution in applications that mostly parse files in
[`SkipObjectResolution`](/pkg/go/parser#SkipObjectResolution) mode but later encounter some cases where the
old resolution is needed.

#### [`go/types`](/pkg/go/types/)

<!-- 6-stdlib/99-minor/go/types/60994.md -->
The new [`CommonUnderlying`](/pkg/go/types#CommonUnderlying) function returns the common underlying type
(if any) of the types in a type set. If its argument is a type
parameter, the result is the single underlying type (if it exists) of
all types in its constraint's type set; otherwise, the result is the
type's underlying type. (This is equivalent to the "core type" concept
formerly used in the Go specification.)

<!-- 6-stdlib/99-minor/go/types/72059.md -->
The new [`StrictlyComparable`](/pkg/go/types#StrictlyComparable) function reports whether values of a given type are [strictly comparable](/ref/spec#Comparison_operators).

<!-- 6-stdlib/99-minor/go/types/79603.md -->
The new [`NewTypeList`](/pkg/go/types#NewTypeList) and [`NewTypeParamList`](/pkg/go/types#NewTypeParamList) functions
create [`TypeList`](/pkg/go/types#TypeList) and [`TypeParamList`](/pkg/go/types#TypeParamList) instances
from slices of their respective element types.

<!-- 6-stdlib/99-minor/go/types/80449.md -->
The new [`Scope.Objects`](/pkg/go/types#Scope.Objects) method returns the sequence of [`Object`](/pkg/go/types#Object)s in the [`Scope`](/pkg/go/types#Scope).

#### [`log/slog`](/pkg/log/slog/)

<!-- 6-stdlib/99-minor/log/slog/81838.md -->
<!-- go.dev/issue/81838 -->
Previously, direct calls to [`Handler.WithGroup`](/pkg/log/slog#Handler.WithGroup) that passed `""`, including
those inside [`MultiHandler`](/pkg/log/slog#MultiHandler), would erroneously insert a group with name `""`
instead of doing nothing. This bug is now fixed.

#### [`maps`](/pkg/maps/)

<!-- 6-stdlib/99-minor/maps/81698.md -->
The new [`Grow`](/pkg/maps#Grow) function increases the capacity of an existing map
so that a known number of additional entries can be added without
repeated incremental growth, for example before a [`Copy`](/pkg/maps#Copy) into a map
that cannot be replaced.

#### [`math`](/pkg/math/)

<!-- 6-stdlib/99-minor/math/82653.md -->
The new [`FMA32`](/pkg/math#FMA32) function computes `x*y + z` for `float32` values with only one
rounding. It uses a hardware fused multiply-add instruction where available.

#### [`net`](/pkg/net/)

<!-- 6-stdlib/99-minor/net/29678.md -->
The [`IPMask`](/pkg/net#IPMask), and [`HardwareAddr`](/pkg/net#HardwareAddr) types each now implement
a [`encoding.TextUnmarshaler`](/pkg/encoding#TextUnmarshaler) method. This method will recognize
the current marshaling of those types, as well as a planned future
marshaling format. The future marshaling format will be readable
in JSON format, unlike the current format which is a base64 encoding.
The future marshaling format will become the default in Go 1.30.
This is being done as a two-step process so that JSON generated
by this release of Go can still be read by earlier releases of Go.

<!-- 6-stdlib/99-minor/net/63118.md -->
<!-- go.dev/issue/63118 -->
The unused [`DNSConfigError`](/pkg/net#DNSConfigError) type is deprecated.

#### [`net/http`](/pkg/net/http/)

<!-- 6-stdlib/99-minor/net/http/53208.md -->
<!-- go.dev/issue/53208 -->
The new [`HTTP2Config.EnableConnectProtocol`](/pkg/net/http#HTTP2Config.EnableConnectProtocol) field enables support for the
Extended CONNECT protocol defined in [RFC 8441](https://www.rfc-editor.org/rfc/rfc8441).
When enabled, HTTP/2 servers advertise support for Extended CONNECT requests.

<!-- 6-stdlib/99-minor/net/http/77441.md -->
The new method [`Server.HandleRequest`](/pkg/net/http#Server.HandleRequest) handles a request as if it was received by the server.

<!-- 6-stdlib/99-minor/net/http/79040.md -->
The long-deprecated [`Transport.CancelRequest`](/pkg/net/http#Transport.CancelRequest) now does nothing.
Use [`NewRequestWithContext`](/pkg/net/http#NewRequestWithContext) (available since Go 1.13)
to create a cancellable request.
The previous behavior can be restored with the `httptransportcancelrequest=1` `GODEBUG` setting.

<!-- 6-stdlib/99-minor/net/http/79656.md -->
<!-- go.dev/issue/79656 -->

[`ProxyFromEnvironment`](/pkg/net/http#ProxyFromEnvironment) now prioritizes lowercase proxy environment variables
(`http_proxy`, `https_proxy`, and `no_proxy`) over the uppercase versions if
both are set to different values. This change also affects default proxy lookups
in [`DefaultTransport`](/pkg/net/http#DefaultTransport) and [`DefaultClient`](/pkg/net/http#DefaultClient) by extension.

<!-- 6-stdlib/99-minor/net/http/80058.md -->
<!-- go.dev/issue/80058 -->
The new [`MethodQuery`](/pkg/net/http#MethodQuery) constant represents the HTTP QUERY method defined in
[RFC 10008](https://www.rfc-editor.org/rfc/rfc10008).

<!-- 6-stdlib/99-minor/net/http/80735.md -->
<!-- go.dev/issue/80735 -->
The HTTP/2 server now lets a connection's serve goroutine exit while
the connection has nothing to do, restarting it on demand. This
reduces memory usage for servers with many idle connections or many
handlers idling mid-response (such as long polls).

<!-- 6-stdlib/99-minor/net/http/82272.md -->
<!-- go.dev/issue/82272 -->

[`Transport`](/pkg/net/http#Transport) uses an entirely rewritten connection pool,
which manages HTTP/1 and HTTP/2 connections in a single pool.

Transport connection limits now consistently apply to all connections:
[`Transport.MaxIdleConns`](/pkg/net/http#Transport.MaxIdleConns), [`Transport.MaxIdleConnsPerHost`](/pkg/net/http#Transport.MaxIdleConnsPerHost), and [`Transport.MaxConnsPerHost`](/pkg/net/http#Transport.MaxConnsPerHost)
all apply to the combined total of HTTP/1 and HTTP/2 connections.
Previously, these limits were applied inconsistently or not at all to HTTP/2 connections.

Concurrent requests to the same host now coalesce onto a single dial
when HTTP/2 is enabled. If HTTP/2 is negotiated, the requests will share
the new connection.

#### [`net/url`](/pkg/net/url/)

<!-- 6-stdlib/99-minor/net/url/79946.md -->
<!-- go.dev/issue/79946 -->
The new [`MustParse`](/pkg/net/url#MustParse) function returns the parsed [`URL`](/pkg/net/url#URL)
or panics on error.
It can simplify some common uses of [`Parse`](/pkg/net/url#Parse).
For instance, initializing variables with valid URL string constants.

#### [`reflect`](/pkg/reflect/)

<!-- go.dev/issue/83837 -->
[`Value.Interface`](/pkg/reflect#Value.Interface),
[`TypeAssert`](/pkg/reflect#TypeAssert),
and [`Value.Convert`](/pkg/reflect#Value.Convert) now panic for a
type that contains [`runtime/cgo.Incomplete`](/pkg/runtime/cgo#Incomplete),
such as a C struct type that is declared but not defined,
and [`Value.CanInterface`](/pkg/reflect#Value.CanInterface) and
[`Value.CanConvert`](/pkg/reflect#Value.CanConvert) report false.
Go does not necessarily have complete size or layout information for these types,
so values of them must not be allocated or copied by Go,
and each of these operations makes a copy.
For the same reason, [`Value.Call`](/pkg/reflect#Value.Call) and
[`MakeFunc`](/pkg/reflect#MakeFunc) panic for a function
type with a parameter or result of such a type.
In-place operations, such as [`Value.Set`](/pkg/reflect#Value.Set),
[`Value.SetZero`](/pkg/reflect#Value.SetZero),
[`Value.Field`](/pkg/reflect#Value.Field),
and [`Value.Addr`](/pkg/reflect#Value.Addr),
are unchanged, as are [`Zero`](/pkg/reflect#Zero) and all
operations on pointers to such values.

<!-- 6-stdlib/99-minor/reflect/83633.md -->

[`Type.CanSeq`](/pkg/reflect#Type.CanSeq) now reports false for send-only channel types, since
[`Value.Seq`](/pkg/reflect#Value.Seq) panics when it tries to receive from such a channel.

#### [`regexp`](/pkg/regexp/)

<!-- 6-stdlib/99-minor/regexp/61902.md -->
<!-- go.dev/issue/61902 -->
New [`Regexp.All`](/pkg/regexp#Regexp.All), [`Regexp.AllIndex`](/pkg/regexp#Regexp.AllIndex), [`Regexp.AllString`](/pkg/regexp#Regexp.AllString), [`Regexp.AllStringIndex`](/pkg/regexp#Regexp.AllStringIndex),
[`Regexp.AllStringSubmatch`](/pkg/regexp#Regexp.AllStringSubmatch), [`Regexp.AllStringSubmatchIndex`](/pkg/regexp#Regexp.AllStringSubmatchIndex), [`Regexp.AllSubmatch`](/pkg/regexp#Regexp.AllSubmatch), and
[`Regexp.AllSubmatchIndex`](/pkg/regexp#Regexp.AllSubmatchIndex) iterator methods on [`Regexp`](/pkg/regexp#Regexp) allow incremental matching of the input.

The new [`Regexp.SplitSeq`](/pkg/regexp#Regexp.SplitSeq) method iterates over the results of splitting the input with the
regular expression.

#### [`simd`](/pkg/simd/)

<!-- 6-stdlib/99-minor/simd/83009.md -->
The new [`simd`](/pkg/simd) package provides portable, vector-size-agnostic SIMD
types and operations. On architectures supported by [`simd/archsimd`](/pkg/simd/archsimd),
the simd package uses multi-compilation and runtime feature detection to
transparently utilize the largest vectors and latest CPU features
supported by the hardware a program is running on, regardless of where
it was compiled. On unsupported architectures, or if hardware vector
acceleration isn't available, it falls back to emulation.
<!-- go.dev/issue/83009 -->
<!-- TODO: expand into a release note section for simd and simd/archsimd. -->

#### [`simd/archsimd`](/pkg/simd/archsimd/)

<!-- 6-stdlib/99-minor/simd/archsimd/83009.md -->
The new [`simd/archsimd`](/pkg/simd/archsimd) package provides access to architecture-specific
SIMD (single instruction, multiple data) vector types and operations on
amd64, arm64, and wasm.
<!-- go.dev/issue/83009 -->

#### [`strconv`](/pkg/strconv/)

<!-- 6-stdlib/99-minor/strconv/82205.md -->
When [`Unquote`](/pkg/strconv#Unquote) is applied to a string containing a single-quoted rune
literal, it now correctly returns the rune's UTF-8 encoding, even when
the literal uses a hexadecimal or octal escape, as in
``Unquote(`'\xff'`)``. (Previously it would return a string whose
sole byte had the same numeric value as the rune, which is incorrect
for non-ASCII.)

#### [`sync`](/pkg/sync/)

<!-- 6-stdlib/99-minor/sync/80645.md -->
<!-- go.dev/issue/80645 -->
The new [`Counter`](/pkg/sync#Counter) type is a sharded counter of `int64`, `uint64`, or `float64`
values that is optimized for frequent concurrent updates ([`Add`](/pkg/sync#Counter.Add))
and infrequent reads ([`Value`](/pkg/sync#Counter.Value)).
Updates are spread across per-processor shards, so `Add` remains fast even when many goroutines update the same counter,
while `Value` sums the shards and takes time proportional to `GOMAXPROCS`.
The zero value of a `Counter` is ready to use.

#### [`syscall`](/pkg/syscall/)

<!-- 6-stdlib/99-minor/syscall/68595.md -->
On Linux, [`SysProcAttr`](/pkg/syscall#SysProcAttr) has new fields to support enforcement of Landlock policies
(`UseLandlock`, `LandlockFD`, and `LandlockFlags`) and the `PR_SET_NO_NEW_PRIVS` flag
for newly spawned subprocesses.

<!-- 6-stdlib/99-minor/syscall/80415.md -->
<!-- go.dev/issue/80415 -->
On Windows, [`SysProcAttr`](/pkg/syscall#SysProcAttr) has several new fields to support additional process
creation features: `Jobs` (`[]Handle`) specifies a list of job object handles
to associate with the new process, `Console` (`Handle`) specifies a console
handle to connect to the process, `Desktop` (`string`) specifies the name of
the desktop on which the process will start, and `AppContainer`
(`*AppContainer`) specifies a pointer to a new [`AppContainer`](/pkg/syscall#AppContainer) struct to create
the process within an AppContainer using the provided SID and capabilities.

#### [`testing/fstest`](/pkg/testing/fstest/)

<!-- 6-stdlib/99-minor/testing/fstest/80822.md -->
<!-- go.dev/issue/80822 -->

The `ReadAt` methods of files returned by [`testing/fstest.MapFS.Open`](/pkg/testing/fstest#MapFS.Open)
now return [`io.EOF`](/pkg/io#EOF) when called with an offset at or beyond the end
of the file, as required by [`io.ReaderAt`](/pkg/io#ReaderAt).

#### [`testing/synctest`](/pkg/testing/synctest/)

<!-- 6-stdlib/99-minor/testing/synctest/77320.md -->
The new [`Subtest`](/pkg/testing/synctest#Subtest) convenience function combines [`testing.T.Run`](/pkg/testing#T.Run) and [`testing/synctest.Test`](/pkg/testing/synctest#Test).

#### [`time`](/pkg/time/)

<!-- 6-stdlib/99-minor/time/26032.md -->
[`Parse`](/pkg/time#Parse) and [`ParseInLocation`](/pkg/time#ParseInLocation) now accept a numeric time zone abbreviation
with minutes, such as `"+0530"`, where the layout has a zone abbreviation
(`MST`). A numeric abbreviation that the location does not define now gets
the offset it denotes rather than a zero offset. Numeric abbreviations
with three or more than four digits are no longer accepted.

<!-- 6-stdlib/99-minor/time/67066.md -->
<!-- go.dev/issue/67066 -->

On Windows, the monotonic clock used by [`Now`](/pkg/time#Now) now has a resolution of
100 nanoseconds. Previously, its resolution was on the order of milliseconds.
This improves the precision of elapsed-time measurements, such as those
made with [`Since`](/pkg/time#Since).

## Ports {#ports}

### AIX {#aix}

<!-- go.dev/issue/83648 -->

The aix/ppc64 port (`GOOS=aix GOARCH=ppc64`) has been marked [broken](/wiki/PortingPolicy#broken-ports).
See [issue 83648](/issue/83648) for details.

### WebAssembly {#wasm}

<!-- go.dev/issue/63131 -->

A fully 32-bit implementation of the WebAssembly port has been added under `GOARCH=wasm32` on `GOOS=wasip1`. This is similar to `GOARCH=wasm`, except that pointers and `int` are 32-bit, providing better interoperability with the host.
Compared to `GOARCH=wasm`, this port is expected to use a smaller amount of the linear memory.

## TODO

### TODO: accepted [proposal 21865](/issue/21865) (from RELNOTE comment in [CL 762120](/cl/762120))
- `runtime/secret: add new package`
- `runtime/secret: enable secret support on loong64`

### TODO: accepted [proposal 28152](/issue/28152) (from RELNOTE comment in [CL 799002](/cl/799002))
- `cmd/go: drop support for binary-only packages`
- `cmd/go: identify error for binary-only packages when loading`

### TODO: accepted [proposal 35487](/issue/35487) (from RELNOTE comment in [CL 851546](/cl/851546))
- `x/tools/go/analysis/vet: export cmd/vet and cmd/fix's []*Analyzer suites`
- `go/analysis/unitchecker: make main.go example use vet.Suite`

### TODO: accepted [proposal 40337](/issue/40337) (from RELNOTE comment in [CL 848607](/cl/848607))
- `crypto/dsa: deprecate and remove from crypto/x509 and x/crypto/ssh`
- `ssh: remove DSA support`

### TODO: accepted [proposal 54312](/issue/54312) (from RELNOTE comment in [CL 732420](/cl/732420))
- `` go/doc: reconsider comment rewrites of `''` to `”` ``
- `go/doc/comment: never rewrite into smart quotes`

### TODO: accepted [proposal 60630](/issue/60630) (from RELNOTE comment in [CL 846345](/cl/846345), RELNOTE comment in [CL 846365](/cl/846365), RELNOTE comment in [CL 848069](/cl/848069))
- `golang.org/x/exp/collection/sorted: add Map/Set based on key order`
- `collections/sorted: Map, a map based on key order`
- `collections/sorted: Set, a set based on key order`
- `collections/sorted: treap implementation of Map`

### TODO: accepted [proposal 61236](/issue/61236) (from RELNOTE comment in [CL 790320](/cl/790320), RELNOTE comment in [CL 790321](/cl/790321))
- `sync/atomic: add Uint64Pair`
- `cmd/compile: add align128 compiler marker for 128-bit struct alignment`
- `cmd/internal/obj/arm64: add CASPA/CASPAL/CASPL pair atomic instructions`

### TODO: accepted [proposal 61839](/issue/61839) (from RELNOTE comment in [CL 852145](/cl/852145))
- `testing: report non-zero exit status in -json output`
- `cmd/test2json: report non-zero exit status in JSON output`

### TODO: accepted [proposal 62595](/issue/62595) (from RELNOTE comment in [CL 797320](/cl/797320))
- `go/analysis/passes/printf: disallow %d formatting of pointers`
- `go/analysis/passes/printf: reject %d of pointer or chan`

### TODO: accepted [proposal 63131](/issue/63131) (from RELNOTE comment in [CL 836645](/cl/836645), RELNOTE comment in [CL 836646](/cl/836646), RELNOTE comment in [CL 836647](/cl/836647), RELNOTE comment in [CL 836648](/cl/836648), RELNOTE comment in [CL 836651](/cl/836651), RELNOTE comment in [CL 836652](/cl/836652), RELNOTE comment in [CL 836653](/cl/836653), RELNOTE comment in [CL 836654](/cl/836654), RELNOTE comment in [CL 836655](/cl/836655), RELNOTE comment in [CL 836656](/cl/836656), RELNOTE comment in [CL 839465](/cl/839465), RELNOTE comment in [CL 839485](/cl/839485))
- `cmd/compile: create GOARCH=wasm32 [freeze exception]`
- `cmd/compile: preserve nil checks for SIMD array operations`
- `cmd/compile: optimize constant-size equality with 32-bit lengths`
- `cmd/compile: fold redundant extensions on WebAssembly`
- `cmd/compile, cmd/link, runtime: distinguish pointer and register widths`
- `internal/goarch, cmd/internal/sys: define the wasm32 architecture`
- `cmd/compile, cmd/internal/obj: add wasm32 code generation`
- `runtime, cmd/link, reflect: support wasm32 function values`
- `runtime, internal: implement wasm32 runtime and assembly`
- `all: share WebAssembly library implementations with wasm32`
- `runtime, syscall: use typed WASI pointers on wasm32`
- `cpu: share WebAssembly CPU definitions with wasm32`
- `go/analysis/passes/asmdecl: support wasm32`

### TODO: accepted [proposal 63659](/issue/63659) (from RELNOTE comment in [CL 802680](/cl/802680))
- `all: standardize -help behavior in go project tools`
- `cmd/go: print flags in -h / -help`

### TODO: accepted [proposal 63999](/issue/63999) (from RELNOTE comment in [CL 802980](/cl/802980))
- `sync/atomic: add Max/Min operators`
- `cmd/internal/obj/arm64: add LDSMAX, LDSMIN, LDUMAX, LDUMIN instructions`

### TODO: accepted [proposal 65611](/issue/65611) (from RELNOTE comment in [CL 843445](/cl/843445), RELNOTE comment in [CL 864842](/cl/864842))
- `x/sys/windows: allow specifying Security Capabilities in SysProcAttr`
- `syscall: update Windows SysProcAttr with new features`
- `syscall: update Windows SysProcAttr with new features`

### TODO: accepted [proposal 66107](/issue/66107) (from RELNOTE comment in [CL 813680](/cl/813680))
- `text/template: range over func and int`
- `text/template: update range documentation`

### TODO: accepted [proposal 68021](/issue/68021) (from RELNOTE comment in [CL 836966](/cl/836966))
- `go/ast: add ParseDirective`
- `internal/astutil: drop Directive in favor of go1.26's ast.Directive`

### TODO: accepted [proposal 69095](/issue/69095) (from RELNOTE comment in [CL 816501](/cl/816501), RELNOTE comment in [CL 817083](/cl/817083), RELNOTE comment in [CL 817641](/cl/817641), RELNOTE comment in [CL 817642](/cl/817642), RELNOTE comment in [CL 817742](/cl/817742), RELNOTE comment in [CL 817761](/cl/817761), RELNOTE comment in [CL 817820](/cl/817820), RELNOTE comment in [CL 817840](/cl/817840), RELNOTE comment in [CL 817841](/cl/817841), RELNOTE comment in [CL 817842](/cl/817842), RELNOTE comment in [CL 817860](/cl/817860), RELNOTE comment in [CL 817880](/cl/817880), RELNOTE comment in [CL 817881](/cl/817881), RELNOTE comment in [CL 817900](/cl/817900), RELNOTE comment in [CL 817920](/cl/817920), RELNOTE comment in [CL 817921](/cl/817921), RELNOTE comment in [CL 817940](/cl/817940), RELNOTE comment in [CL 817960](/cl/817960), RELNOTE comment in [CL 817980](/cl/817980), RELNOTE comment in [CL 817981](/cl/817981), RELNOTE comment in [CL 818000](/cl/818000), RELNOTE comment in [CL 818020](/cl/818020), RELNOTE comment in [CL 818021](/cl/818021), RELNOTE comment in [CL 818040](/cl/818040), RELNOTE comment in [CL 818060](/cl/818060), RELNOTE comment in [CL 818080](/cl/818080))
- `all, x/build/cmd/relui: automate go directive maintenance in golang.org/x repositories`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`
- `all: upgrade go directive to at least 1.26.0 [generated]`

### TODO: accepted [proposal 69230](/issue/69230) (from RELNOTE comment in [CL 845385](/cl/845385), RELNOTE comment in [CL 860921](/cl/860921))
- `golang.org/x/exp/collection/set: new package with a generic set type`
- `collection/set: Set, a canonical representation for map-based sets`
- `collection/set: pre-size Union and compare map pointers directly`

### TODO: accepted [proposal 69491](/issue/69491) (from RELNOTE comment in [CL 826645](/cl/826645), RELNOTE comment in [CL 861988](/cl/861988), RELNOTE comment in [CL 862135](/cl/862135), RELNOTE comment in [CL 862136](/cl/862136), RELNOTE comment in [CL 863174](/cl/863174), RELNOTE comment in [CL 863701](/cl/863701), RELNOTE comment in [CL 864553](/cl/864553), RELNOTE comment in [CL 864554](/cl/864554), RELNOTE comment in [CL 864555](/cl/864555), RELNOTE comment in [CL 864556](/cl/864556), RELNOTE comment in [CL 864557](/cl/864557), RELNOTE comment in [CL 864558](/cl/864558), RELNOTE comment in [CL 864559](/cl/864559), RELNOTE comment in [CL 864560](/cl/864560), RELNOTE comment in [CL 866026](/cl/866026), RELNOTE comment in [CL 866169](/cl/866169), RELNOTE comment in [CL 866561](/cl/866561), RELNOTE comment in [CL 866562](/cl/866562), RELNOTE comment in [CL 866563](/cl/866563), RELNOTE comment in [CL 866564](/cl/866564), RELNOTE comment in [CL 866565](/cl/866565), RELNOTE comment in [CL 866671](/cl/866671), RELNOTE comment in [CL 866708](/cl/866708), RELNOTE comment in [CL 866864](/cl/866864), RELNOTE comment in [CL 869381](/cl/869381), RELNOTE comment in [CL 869402](/cl/869402))
- `go/types/exportdata: add Encode, Decode functions [freeze exception]`
- `go/gcexportdata: update package docs + minor tweaks`
- `internal/gcimporter: break dependency on objectpath`
- `internal/gcimporter: {En,De}code API`
- `internal/gcimporter: remove old API`
- `internal/gcimporter: move legacy code to gcexportdata`
- `internal/gcimporter: lossless position encoding`
- `internal/gcimporter: use only the public API in tests`
- `internal/gcimporter: delete dead and duplicate tests`
- `internal/gcimporter: split gcimporter_test.go by kind of test`
- `internal/gcimporter: enable K case of TestIssue61561`
- `internal/gcimporter: express compiler tests as a txtar corpus`
- `internal/gcimporter: dissolve iexport_go118_test.go`
- `internal/gcimporter: compare std export data from go list with source`
- `internal/gcimporter: add compatibility test for export data`
- `internal/exportdata: rename from internal/gcimporter`
- `internal/exportdata: improve package doc`
- `internal/gcimporter: merge the std round-trip tests`
- `internal/gcimporter: type-check corpus cases against decoded deps`
- `internal/gcimporter: move remaining source-text tests to the corpus`
- `internal/gcimporter: tighten comparison of decoded packages`
- `internal/gcimporter: reorganize test files`
- `{std,cmd}/vendor: update x/tools to 1257c91`
- `go/types/exportdata: publish codec for i-format type export data`
- `internal/exportdata: isolate environment-specific test code`
- `all: use go/types/exportdata instead of vendored gcexportdata`
- `internal/exportdata: delegate to go/types/exportdata in go1.28`

### TODO: accepted [proposal 69559](/issue/69559) (from RELNOTE comment in [CL 845326](/cl/845326))
- `golang.org/x/exp/collection/hashed: Map, a generic hash table with custom hash function and equivalence relation`
- `collection/hashed: Map, a hash-table based mapping`

### TODO: accepted [proposal 69573](/issue/69573) (from RELNOTE comment in [CL 845885](/cl/845885), RELNOTE comment in [CL 845886](/cl/845886), RELNOTE comment in [CL 846705](/cl/846705))
- `x/tools/go/gcexportdata: drop experimental bundle API`
- `cmd/apidiff: plumb token.FileSet from main; trim LoadMode`
- `cmd/apidiff: stop using gcexportdata.{Read,Write}Bundle`
- `go/gcexportdata: remove bundle functionality`

### TODO: accepted [proposal 6977](/issue/6977) (from RELNOTE comment in [CL 855321](/cl/855321))
- `spec: allow embedding overlapping interfaces`
- `go/types, types2: avoid repeated checking of same type in validType`

### TODO: accepted [proposal 70638](/issue/70638) (from RELNOTE comment in [CL 798580](/cl/798580), RELNOTE comment in [CL 801000](/cl/801000))
- `go/types: add Info.ImplicitConversions mapping`
- `gopls/internal/analysis/ptrtoerror: detect inconsistent use of E/*E as error`
- `gopls/internal/analysis/ptrtoerror: support type assert and instances`

### TODO: accepted [proposal 71105](/issue/71105) (from RELNOTE comment in [CL 805300](/cl/805300), RELNOTE comment in [CL 807460](/cl/807460), RELNOTE comment in [CL 807461](/cl/807461))
- `cmd/compile: change GORISCV64=rva20u64 to include compressed instructions`
- `cmd/internal/obj/riscv: use compressed branch instructions`
- `cmd/internal/obj/riscv: compress function returns`
- `cmd/internal/obj/riscv: compress jumps with known immediates`

### TODO: accepted [proposal 71151](/issue/71151) (from RELNOTE comment in [CL 814440](/cl/814440))
- `strings, bytes: add CutLast`
- `go/analysis/passes/modernize: support {strings,bytes}.CutLast in stringscut`

### TODO: accepted [proposal 71497](/issue/71497) (from RELNOTE comment in [CL 806921](/cl/806921), RELNOTE comment in [CL 808061](/cl/808061), RELNOTE comment in [CL 809760](/cl/809760), RELNOTE comment in [CL 810320](/cl/810320), RELNOTE comment in [CL 810321](/cl/810321), RELNOTE comment in [CL 811740](/cl/811740), RELNOTE comment in [CL 811780](/cl/811780), RELNOTE comment in [CL 813081](/cl/813081), RELNOTE comment in [CL 813440](/cl/813440), RELNOTE comment in [CL 814781](/cl/814781))
- `encoding/json/v2: new API for encoding/json`
- `_content/doc/jsonv2-migration: encoding/json/v2 migration guide`
- `encoding/json/v2: add Multiline example`
- `encoding/json/v2: make Deterministic doc more approachable`
- `encoding/json/v2: document custom marshal option adherence`
- `encoding/json/v2: add MarshalerTo and UnmarshalerFrom examples`
- `encoding/json/v2: clarify "string" invalid types`
- `encoding/json/jsontext: clarify safety of AvailableBuffer`
- `encoding/json/v2: further clarify "string" wording`
- `_content/doc/tutorial/json: add encoding/json/v2 tutorial`
- `encoding/json: reference v2 tutorial and migration guide from package docs`

### TODO: accepted [proposal 71671](/issue/71671) (from RELNOTE comment in [CL 690655](/cl/690655))
- `all: remove support for windows/arm`
- `windows: drop arm`

### TODO: accepted [proposal 73101](/issue/73101) (from RELNOTE comment in [CL 843885](/cl/843885))
- `x/crypto/acme: support for acme profiles`
- `acme: adds support for profiles draft`

### TODO: accepted [proposal 73787](/issue/73787) (from RELNOTE comment in [CL 819140](/cl/819140))
- `simd/archsimd: architecture-specific SIMD intrinsics under a GOEXPERIMENT`
- `simd, simd/archsimd: correct package documentation`

### TODO: accepted [proposal 74958](/issue/74958) (from RELNOTE comment in [CL 802144](/cl/802144))
- `` go/scanner: add `(*Scanner).End()` ``
- `cmd/cover: use Scanner.End for token end positions`

### TODO: accepted [proposal 75836](/issue/75836) (from RELNOTE comment in [CL 827644](/cl/827644))
- `all: end support for macOS 12 in Go 1.27`
- `internal/dl: update minimum macOS version for Go 1.27`

### TODO: accepted [proposal 76975](/issue/76975) (from RELNOTE comment in [CL 732420](/cl/732420), RELNOTE comment in [CL 801520](/cl/801520))
- `cmd/gofmt: don't rewrite into smart quotes`
- `go/doc/comment: never rewrite into smart quotes`
- `/internal/godoc/dochtml/internal/render: fix tests`

### TODO: accepted [proposal 77704](/issue/77704) (from RELNOTE comment in [CL 817000](/cl/817000))
- `x/crypto/acme: support standards compliant order finalization`
- `acme: support standards-compliant order finalization`

### TODO: accepted [proposal 78064](/issue/78064) (from RELNOTE comment in [CL 819740](/cl/819740))
- `x/net/http2: deprecate Transport and Server`
- `http2: deprecate Transport and Server`

### TODO: accepted [proposal 78387](/issue/78387) (from RELNOTE comment in [CL 816700](/cl/816700))
- `` cmd/go: disallow `go list ...` in module mode ``
- `gopls/internal/test/marker: do not use go list ... in module mode`

### TODO: accepted [proposal 78902](/issue/78902) (from RELNOTE comment in [CL 801681](/cl/801681), RELNOTE comment in [CL 819140](/cl/819140))
- `simd: architecture and vector-size agnostic SIMD intrinsics under a GOEXPERIMENT`
- `internal/cpu: detect RISC-V VLENB when the vector extension is available`
- `simd, simd/archsimd: correct package documentation`

### TODO: accepted [proposal 78995](/issue/78995) (from RELNOTE comment in [CL 859422](/cl/859422))
- `x/tools/go/ast/inspector: add Cursor.Unparen{,Enclosing} methods`
- `go/ast/inspector: add Cursor.Unparen{,Enclosing} methods`

### TODO: accepted [proposal 79427](/issue/79427) (from RELNOTE comment in [CL 805500](/cl/805500), RELNOTE comment in [CL 824004](/cl/824004), RELNOTE comment in [CL 826624](/cl/826624), RELNOTE comment in [CL 826645](/cl/826645), RELNOTE comment in [CL 829444](/cl/829444), RELNOTE comment in [CL 852225](/cl/852225), RELNOTE comment in [CL 861988](/cl/861988), RELNOTE comment in [CL 863174](/cl/863174), RELNOTE comment in [CL 866671](/cl/866671))
- `cmd/compile,cmd/go: decouple export data formats used by compiler and x/tools`
- `cmd/export: implement a simple cmd/export tool`
- `go/analysis/unitchecker: export type information`
- `go/analysis/unitchecker: remove export data framing`
- `go/gcexportdata: update package docs + minor tweaks`
- `go/gcexportdata: restrict transitive dependencies`
- `go/gcexportdata: clarify which export files require NewReader`
- `internal/gcimporter: break dependency on objectpath`
- `internal/gcimporter: move legacy code to gcexportdata`
- `{std,cmd}/vendor: update x/tools to 1257c91`

### TODO: accepted [proposal 80024](/issue/80024) (from RELNOTE comment in [CL 790900](/cl/790900))
- `all: blanket approval for String and GoString methods`
- `go/types/internal/play: show Cursor path`

### TODO: accepted [proposal 80584](/issue/80584) (from RELNOTE comment in [CL 845508](/cl/845508))
- `golang.org/x/exp/collection/hashed: Set, a set based on a hash table that uses the element type's custom hash function and equivalence relation`
- `collection/hashed: Set, a hash-table based set`

### TODO: accepted [proposal 81227](/issue/81227) (from RELNOTE comment in [CL 847566](/cl/847566), RELNOTE comment in [CL 847567](/cl/847567), RELNOTE comment in [CL 848205](/cl/848205), RELNOTE comment in [CL 848225](/cl/848225), RELNOTE comment in [CL 857142](/cl/857142))
- `x/crypto/openpgp: isolate, tag, delete`
- `openpgp: carve out openpgp as a module`
- `openpgp: delete module`
- `openpgp: make carved out openpgp module fetchable`
- `openpgp: tidy module`
- `data/reports: update GO-2026-5932`

### TODO: accepted [proposal 81662](/issue/81662) (from RELNOTE comment in [CL 832864](/cl/832864))
- `cmd/cgo: add cgo without a C toolchain as a GOEXPERIMENT`
- `internal/goexperiment: add cgobindings experiment`

### TODO: accepted [proposal 82690](/issue/82690) (from RELNOTE comment in [CL 863561](/cl/863561))
- `GOEXPERIMENT=vetfiles to guard support for go.vet-file specified analyzers in go test`
- `cmd/go: add GOEXPERIMENT=vetfiles flag`
