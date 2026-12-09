---
title: "OTP Update: CVE fixes for TLS, X.509, SFTP, TCP packet parsing, JIT, compiler"
author: Dan Janowski
---
# OTP Release on 2026-12-09

Today the OTP team released the following new OTP versions:

- [OTP-29.2](https://www.erlang.org/patches/OTP-29.2)
- [OTP-28.5.0.10](https://github.com/erlang/otp/releases/tag/OTP-28.5.0.10)
- [OTP-27.3.4.21](https://www.erlang.org/patches/OTP-27.3.4.21)

## CVEs and security advisories resolved

- [CVE-2026-116963](https://cna.erlef.org/cves/CVE-2026-116963.html) / [GHSA-3mmc-xjxm-qx9w](https://github.com/erlang/otp/security/advisories/GHSA-3mmc-xjxm-qx9w) - SFTP root confinement bypass via symlinked path components
- [CVE-2026-123639](https://cna.erlef.org/cves/CVE-2026-123639.html) / [GHSA-2h93-86rm-vw2c](https://github.com/erlang/otp/security/advisories/GHSA-2h93-86rm-vw2c) - TLS: Denial-of-Service with Unorder and Extraneous Certificates
- [CVE-2026-125415](https://cna.erlef.org/cves/CVE-2026-125415.html) / [GHSA-w529-g9cj-9xcv](https://github.com/erlang/otp/security/advisories/GHSA-w529-g9cj-9xcv) - x86-64 JIT: variable-size binary skip with a huge size moves the match position backwards
- [CVE-2026-128875](https://cna.erlef.org/cves/CVE-2026-128875.html) / [GHSA-2vvw-vjfq-f59r](https://github.com/erlang/otp/security/advisories/GHSA-2vvw-vjfq-f59r) - Heap buffer overflow in inet_drv TCP packet parsing with read_ahead disabled
- [CVE-2026-129343](https://cna.erlef.org/cves/CVE-2026-129343.html) / [GHSA-c27v-55x7-wfvf](https://github.com/erlang/otp/security/advisories/GHSA-c27v-55x7-wfvf) - public_key: Flawed Name Constraints Intersection of Permitted Subtrees
- [CVE-2026-130425](https://cna.erlef.org/cves/CVE-2026-130425.html) / [GHSA-89j7-9chq-5cc9](https://github.com/erlang/otp/security/advisories/GHSA-89j7-9chq-5cc9) - public_key: X.509 Signature Algorithm is Taken From an Unchecked Label
- [CVE-2026-133560](https://cna.erlef.org/cves/CVE-2026-133560.html) / [GHSA-75q3-ppwc-2ghp](https://github.com/erlang/otp/security/advisories/GHSA-75q3-ppwc-2ghp) - Compiler: the destructive update pass updates literals in place, which corrupts them or crashes the runtime system
- [CVE-2026-133565](https://cna.erlef.org/cves/CVE-2026-133565.html) / [GHSA-jg9p-6p65-g6mj](https://github.com/erlang/otp/security/advisories/GHSA-jg9p-6p65-g6mj) - Maximum packet-4 length wraps and exposes VM memory beyond the allocated binary

# Description

The best approach is to upgrade to OTP 29.2, 28.5.0.10, or 27.3.4.21. However, if you cannot immediately upgrade, take note of "Pre-upgrade mitigation" under each issue below.

### SFTP root confinement bypass via symlinked path components

[CVE-2026-116963](https://cna.erlef.org/cves/CVE-2026-116963.html) / [GHSA-3mmc-xjxm-qx9w](https://github.com/erlang/otp/security/advisories/GHSA-3mmc-xjxm-qx9w)


**Who is affected:** Applications on OTP 27/28/29 prior to this release that run an `ssh` SFTP server with the `root` option set to confine clients to a directory.

**Impact:** If a symbolic link inside the SFTP root points outside it, an SFTP client can follow it to read, create, modify and delete files outside the root. The server only checked paths textually against the root.

After the upgrade, SFTP clients can no longer follow symlinks inside the root that point outside it. If you rely on such links to expose shared directories, replace them with bind mounts or move the target inside the root. Custom `file_handler` modules are now called with `read_link/2` for every path component.

**Pre-upgrade mitigation:** Remove any symbolic links inside the SFTP root that point outside it, and make sure SFTP clients cannot create new ones.

### TLS: Denial-of-Service with Unorder and Extraneous Certificates

[CVE-2026-123639](https://cna.erlef.org/cves/CVE-2026-123639.html) / [GHSA-2h93-86rm-vw2c](https://github.com/erlang/otp/security/advisories/GHSA-2h93-86rm-vw2c)


**Who is affected:** `ssl` TLS and DTLS servers that request client certificates, and TLS clients that connect to a server an attacker controls or can intercept, on OTP 27.3.4.15, 28.5.0.4, 29.0.4 and later releases prior to this one. This code was added by the earlier fix for CVE-2026-58227, which only partly mitigated that issue.

**Impact:** A peer that sends an out-of-order certificate chain padded with extra certificates can keep one scheduler busy for about a minute per handshake. The work happens before any trust decision, so it needs no valid certificate and `verify` settings don't help, and the `ssl:handshake/2` timeout does not interrupt it. A few concurrent connections can occupy all schedulers and delay other work on the node. Confidentiality and integrity are not affected.

**Pre-upgrade mitigation:** Lower the `max_handshake_size` option (this may break peers with very large certificate chains), limit connection rate and concurrency at the network level, and have clients connect only to servers you trust.

### x86-64 JIT: variable-size binary skip with a huge size moves the match position backwards

[CVE-2026-125415](https://cna.erlef.org/cves/CVE-2026-125415.html) / [GHSA-w529-g9cj-9xcv](https://github.com/erlang/otp/security/advisories/GHSA-w529-g9cj-9xcv)


**Who is affected:** Nodes running OTP 27/28/29 prior to this release (and older releases back to OTP 24) on x86-64 with the JIT enabled; check with `erlang:system_info(emu_flavor)`. Only code that skips a variable-size binary segment whose size comes from input, such as `<<Len:64, _:Len/binary, Rest/binary>>`, is exposed. The interpreter and the ARM64 JIT are not affected.

**Impact:** An attacker who supplies a huge length (2^56 bytes or more) can make the match succeed when it should fail and move the match position backwards, so the parser re-reads bytes it already consumed. A loop over length-prefixed frames can run forever, or exhaust memory if it accumulates results. Memory outside the binary is not read.

**Pre-upgrade mitigation:** Check untrusted lengths before skipping, for example with a guard such as `Len =< byte_size(Bin)`. Alternatively, run the emulator without the JIT (`erl -emu_flavor emu` or build with `--disable-jit`).

### Heap buffer overflow in inet_drv TCP packet parsing with read_ahead disabled

[CVE-2026-128875](https://cna.erlef.org/cves/CVE-2026-128875.html) / [GHSA-2vvw-vjfq-f59r](https://github.com/erlang/otp/security/advisories/GHSA-2vvw-vjfq-f59r)


**Who is affected:** Applications on OTP 27/28/29 prior to this release that open `gen_tcp` sockets with the default `inet` backend and `{read_ahead, false}`, combined with either packet type `asn1`, `line` or an `http` variant, or any other packet type with a `buffer` smaller than the packet header.

**Impact:** Any peer that can connect to such a socket can overflow a heap buffer in the VM by never completing a packet header, crashing the whole VM and every application on it. If the application echoes received data back to the peer, or the emulator is a non-PIE build running without ASLR, the peer can also execute arbitrary code as the VM's OS user.

**Pre-upgrade mitigation:** Keep the default `{read_ahead, true}` on sockets that use `asn1`, `line` or `http` packet types. For other packet types with `{read_ahead, false}`, don't set `buffer` smaller than the packet header.

### public_key: Flawed Name Constraints Intersection of Permitted Subtrees

[CVE-2026-129343](https://cna.erlef.org/cves/CVE-2026-129343.html) / [GHSA-c27v-55x7-wfvf](https://github.com/erlang/otp/security/advisories/GHSA-c27v-55x7-wfvf)


**Who is affected:** Applications on OTP 27/28/29 prior to this release that verify certificates with `ssl` or `public_key:pkix_path_validation/3` against a CA hierarchy where a CA permits several name subtrees of one type and a subordinate CA narrows them. Chains with only one CA that sets name constraints are not affected.

**Impact:** The holder of a subordinate CA key can issue certificates for DNS names, URI hosts or email domains outside what it is permitted, and validation accepts them. Servers that verify client certificates (mutual TLS) can be fooled into authenticating a client under such a name. Against TLS clients, the attacker also needs a man-in-the-middle position.

**Pre-upgrade mitigation:** Trust only CA hierarchies in which no subordinate CA narrows the name constraints of a CA above it, or add a `verify_fun` that rejects peer certificates whose subjectAltName entries fall outside the subordinate CA's intended scope.

### public_key: X.509 Signature Algorithm is Taken From an Unchecked Label

[CVE-2026-130425](https://cna.erlef.org/cves/CVE-2026-130425.html) / [GHSA-89j7-9chq-5cc9](https://github.com/erlang/otp/security/advisories/GHSA-89j7-9chq-5cc9)


**Who is affected:** TLS 1.3 applications on OTP 27/28/29 prior to this release that use `{verify, verify_peer}` with `signature_algs_cert` or `signature_algs` to exclude some EdDSA, ML-DSA or SLH-DSA parameter sets, and that trust a CA with such a key. Applications that make decisions based on a certificate's or CRL's signature algorithm from `public_key` are also affected. RSA and ECDSA CA keys are not affected.

**Impact:** A peer holding a certificate from a trusted CA can relabel its signature algorithm and get it accepted even though your `signature_algs_cert` policy excludes it. The attacker cannot forge a certificate or CRL.

**Pre-upgrade mitigation:** Don't rely on `signature_algs_cert`/`signature_algs` to restrict EdDSA, ML-DSA or SLH-DSA parameter sets; trust only CAs whose key types meet your policy. If you sign certificates with `public_key:pkix_sign/2`, derive the signature algorithm from the signing key, never from the requester's input.

### Compiler: the destructive update pass updates literals in place, which corrupts them or crashes the runtime system

[CVE-2026-133560](https://cna.erlef.org/cves/CVE-2026-133560.html) / [GHSA-75q3-ppwc-2ghp](https://github.com/erlang/otp/security/advisories/GHSA-75q3-ppwc-2ghp)


**Who is affected:** Any code compiled with OTP 27/28/29 prior to this release (and OTP 26) that contains an affected code pattern, including your dependencies.

**Impact:** An attacker who can reach an affected code path can change a literal that every process on the node shares, or crash the runtime system.

Upgrading the runtime is not enough: modules built by an affected compiler keep the faulty code. After upgrading, recompile all modules, dependencies included. There is no fix for OTP 26.

**Pre-upgrade mitigation:** Recompile all modules, dependencies included, with `+no_ssa_opt_destructive_update` (on OTP 26, `+no_ssa_opt_private_append`).

### Maximum packet-4 length wraps and exposes VM memory beyond the allocated binary

[CVE-2026-133565](https://cna.erlef.org/cves/CVE-2026-133565.html) / [GHSA-jg9p-6p65-g6mj](https://github.com/erlang/otp/security/advisories/GHSA-jg9p-6p65-g6mj)


**Who is affected:** Applications on OTP 27.3.4.17, 28.5.0.6, 29.0.6 and later releases prior to this one that use `{packet, 4}` with an explicit `packet_size` of `16#fffffffd` or higher, on `gen_tcp`, `ssl` or `erlang:decode_packet/3`. The default `packet_size` is not affected.

**Impact:** A remote, unauthenticated peer can send a crafted length header. With the default `inet` backend, the VM aborts. With `{inet_backend, socket}` or `ssl`, the application receives a binary that points past the received data. If the application sends a slice of it back, the peer receives VM memory; most other uses abort the VM.

**Pre-upgrade mitigation:** For packet type 4, leave `packet_size` unset or set it no higher than `16#7ffffffb`.
