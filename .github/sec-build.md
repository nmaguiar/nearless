```yaml
╭ [0] ╭ Target         : nmaguiar/nearless:build (alpine 3.24.4) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox@1.37.0-r31 
│                       │     ├ PkgName         : busybox 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.37.0-r31?arch=x86_64&distro=3
│                       │     │                  │       .24.4 
│                       │     │                  ╰ UID : 63ae16521d12b65a 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:725341e4e691ba4ba68a1d4a1db02045c9537142af026735845457
│                       │     │                   7259c3add5 
│                       │     ╰ Severity        : UNKNOWN 
│                       ├ [1] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : busybox-binsh@1.37.0-r31 
│                       │     ├ PkgName         : busybox-binsh 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.37.0-r31?arch=x86_64&di
│                       │     │                  │       stro=3.24.4 
│                       │     │                  ╰ UID : 42f1f2dd65d3cfe7 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:232704cd736d1734625654e1165793b1b072009964812014ded7a3
│                       │     │                   21bfd23750 
│                       │     ╰ Severity        : UNKNOWN 
│                       ├ [2] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │     ├ PkgName         : libcrypto3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro=
│                       │     │                  │       3.24.4 
│                       │     │                  ╰ UID : 42d36a5505a16919 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:0faccf4190c1ec997f9b50129048609bd6ec24d3cffa76e5abfe8d
│                       │     │                   045e75b5a4 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-401 
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f1
│                       │     │                  │      58fbb13bfbd572a33dbdbf290d2 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037e
│                       │     │                  │      7994a6d86c7e862d71ad59c52c7 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a332804
│                       │     │                  │      6741479482c51cec815839e1b05 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [3] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : libcrypto3@3.5.9-r1 
│                       │     ├ PkgName         : libcrypto3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libcrypto3@3.5.9-r1?arch=x86_64&distro=
│                       │     │                  │       3.24.4 
│                       │     │                  ╰ UID : 42d36a5505a16919 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:3599503b8d6ffaed89f8dffb30676b638e4f2245387d15c85aed7d
│                       │     │                   37b412f379 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs           ─ [0]: CWE-416 
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec55
│                       │     │                  │      8e1808f59d35a8d79e541c4e7d7 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c060
│                       │     │                  │      755b5494a6870922b7c6cdd7dd8 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d4
│                       │     │                  │      0b1bf83334e4a2ec9daf5943a3d 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [4] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : libssl3@3.5.9-r1 
│                       │     ├ PkgName         : libssl3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       4.4 
│                       │     │                  ╰ UID : acfa3e6ea87fad24 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:21875331ac5f88b03e81fb6cffe1852a231ee40430a40ea6261f11
│                       │     │                   3c5de1d194 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-401 
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f1
│                       │     │                  │      58fbb13bfbd572a33dbdbf290d2 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037e
│                       │     │                  │      7994a6d86c7e862d71ad59c52c7 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a332804
│                       │     │                  │      6741479482c51cec815839e1b05 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [5] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : libssl3@3.5.9-r1 
│                       │     ├ PkgName         : libssl3 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/libssl3@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       4.4 
│                       │     │                  ╰ UID : acfa3e6ea87fad24 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:0352f550186658ff4f475d70b0c7569d1a74240be030dcbe8ff87a
│                       │     │                   939ff2841d 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs           ─ [0]: CWE-416 
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec55
│                       │     │                  │      8e1808f59d35a8d79e541c4e7d7 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c060
│                       │     │                  │      755b5494a6870922b7c6cdd7dd8 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d4
│                       │     │                  │      0b1bf83334e4a2ec9daf5943a3d 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [6] ╭ VulnerabilityID : CVE-2026-124709 
│                       │     ├ PkgID           : openssl@3.5.9-r1 
│                       │     ├ PkgName         : openssl 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       4.4 
│                       │     │                  ╰ UID : e6d7a6210cf41dfc 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124709 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:463624cb7fdee79b82597ec1638bce4686f070a2474b6e58c7dca9
│                       │     │                   f296ed02ef 
│                       │     ├ Title           : openssl: openssl: Denial of Service via memory leak in QUIC
│                       │     │                   stream handling 
│                       │     ├ Description     : Issue summary: A QUIC server that rejects a stream opened by
│                       │     │                   the peer may
│                       │     │                   retain that stream's state for the lifetime of the connection
│                       │     │                    if the peer
│                       │     │                   resets the stream before the rejection is signalled, even
│                       │     │                   though the peer's
│                       │     │                   stream credit is returned.
│                       │     │                   
│                       │     │                   Impact summary: A remote client that completes a QUIC
│                       │     │                   handshake can repeatedly
│                       │     │                   open and reset streams, causing server memory to grow without
│                       │     │                    bound until the
│                       │     │                   process runs out of memory and every connection on it is
│                       │     │                   lost. This is a
│                       │     │                   Denial of Service.
│                       │     │                   CWE: CWE-401: Missing Release of Memory after Effective
│                       │     │                   Lifetime
│                       │     │                   Description: QUIC servers track each stream the peer opens.
│                       │     │                   When the incoming
│                       │     │                   stream policy rejects a stream, OpenSSL schedules a
│                       │     │                   STOP_SENDING frame, marks
│                       │     │                   the stream deleted and returns the peer's stream credit. A
│                       │     │                   deleted stream is
│                       │     │                   collected only once its receive part is fully drained, which
│                       │     │                   for a rejected
│                       │     │                   stream means the STOP_SENDING has been acknowledged. If the
│                       │     │                   peer sends
│                       │     │                   RESET_STREAM first, the reset cancels the pending
│                       │     │                   STOP_SENDING, so it is never
│                       │     │                   sent or acknowledged and the stream is never collected.
│                       │     │                   The default configuration reaches this path. Once a
│                       │     │                   connection has a default
│                       │     │                   stream, meaning the application has read from or written to
│                       │     │                   the connection as
│                       │     │                   the tutorial server does, the effective incoming stream
│                       │     │                   policy rejects streams
│                       │     │                   the application does not accept. Applications that set the
│                       │     │                   REJECT policy
│                       │     │                   explicitly are affected too.
│                       │     │                   Each retained stream costs about 300 bytes, and the peer's
│                       │     │                   stream credit
│                       │     │                   window paces how quickly they accumulate. A client that keeps
│                       │     │                    the connection
│                       │     │                   open and keeps opening and resetting streams grows server
│                       │     │                   memory without
│                       │     │                   bound. The severity is Low because growth is slow, needs a
│                       │     │                   long-lived
│                       │     │                   connection, and causes no memory corruption or disclosure.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : HIGH 
│                       │     ├ CweIDs           ─ [0]: CWE-401 
│                       │     ├ VendorSeverity   ╭ redhat: 3 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:H 
│                       │     │                           ╰ V3Score : 7.5 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124709 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/22291a6af12f1
│                       │     │                  │      58fbb13bfbd572a33dbdbf290d2 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/ead311df1037e
│                       │     │                  │      7994a6d86c7e862d71ad59c52c7 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/f3acb0a332804
│                       │     │                  │      6741479482c51cec815839e1b05 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-124709 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-124709 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:27.227Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:22.377Z 
│                       ├ [7] ╭ VulnerabilityID : CVE-2026-107493 
│                       │     ├ PkgID           : openssl@3.5.9-r1 
│                       │     ├ PkgName         : openssl 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/openssl@3.5.9-r1?arch=x86_64&distro=3.2
│                       │     │                  │       4.4 
│                       │     │                  ╰ UID : e6d7a6210cf41dfc 
│                       │     ├ InstalledVersion: 3.5.9-r1 
│                       │     ├ FixedVersion    : 3.5.9-r2 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-107493 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:3cd3567799833f764bf80ba8e2e425e4a6872a785ebbde352c949b
│                       │     │                   0712ece9c5 
│                       │     ├ Title           : openssl: openssl: Denial of Service via malformed PEM data in
│                       │     │                    PEM_X509_INFO_read_bio_ex 
│                       │     ├ Description     : Issue summary: When an application passes a stack to
│                       │     │                   PEM_X509_INFO_read_bio_ex() to add entries to, and reading
│                       │     │                   fails,
│                       │     │                   OpenSSL frees every entry in the stack, both the old ones and
│                       │     │                    any new
│                       │     │                   ones, but leaves them in the stack.
│                       │     │                   
│                       │     │                   Impact summary: An application that passes an existing stack
│                       │     │                   to
│                       │     │                   PEM_X509_INFO_read_bio_ex() and keeps using it after a failed
│                       │     │                    read may
│                       │     │                   use memory that was already freed. This can cause a crash or,
│                       │     │                    in
│                       │     │                   principle, memory corruption. Malformed PEM data can make the
│                       │     │                    read fail,
│                       │     │                   but only applications that pass an existing stack are
│                       │     │                   affected, and
│                       │     │                   OpenSSL itself does not do this.
│                       │     │                   CWE: CWE-416: Use After Free
│                       │     │                   Description: PEM_X509_INFO_read_bio_ex() reads certificates,
│                       │     │                   CRLs and
│                       │     │                   private keys from PEM data and adds them to a stack of
│                       │     │                   X509_INFO
│                       │     │                   structures. If the application passes a stack that is not
│                       │     │                   NULL, the
│                       │     │                   function adds the new entries to it and must leave the
│                       │     │                   entries that are
│                       │     │                   already there unchanged.
│                       │     │                   If reading fails, the function frees every entry in the
│                       │     │                   stack. This
│                       │     │                   includes the entries that were there before the call, and the
│                       │     │                    entries
│                       │     │                   added by the call. It does not remove these entries from the
│                       │     │                   stack, so
│                       │     │                   the stack keeps pointers to freed memory. The failure can
│                       │     │                   happen at any
│                       │     │                   point, even before any entry was added. A PEM item with
│                       │     │                   invalid content
│                       │     │                   is enough.  This also happens if the stack was empty: entries
│                       │     │                    added
│                       │     │                   before the failure are freed but stay in the stack.
│                       │     │                   An application that then reads or frees the stack will use
│                       │     │                   memory that
│                       │     │                   was already freed. This can crash the application or, in
│                       │     │                   principle,
│                       │     │                   corrupt memory.
│                       │     │                   Only applications that pass a stack that is not NULL are
│                       │     │                   affected.
│                       │     │                   OpenSSL itself never does this. Its own callers, including
│                       │     │                   the code that
│                       │     │                   TLS uses to load CA certificates, always pass NULL. When the
│                       │     │                   stack is
│                       │     │                   NULL, the function frees only the entries that it created
│                       │     │                   itself, which
│                       │     │                   is safe. We expect that very few applications pass an
│                       │     │                   existing stack. An
│                       │     │                   attacker can make the read fail with malformed PEM data, but
│                       │     │                   cannot make
│                       │     │                   an application pass an existing stack.
│                       │     │                   The same problem affects PEM_X509_INFO_read_bio(),
│                       │     │                   PEM_X509_INFO_read()
│                       │     │                   and PEM_X509_INFO_read_ex(), which use the same code. OpenSSL
│                       │     │                    1.1.1 and
│                       │     │                   1.0.2 have only the first two of these functions.
│                       │     │                   FIPS impact: no
│                       │     │                   The affected code is outside the FIPS module boundary. 
│                       │     ├ Severity        : LOW 
│                       │     ├ CweIDs           ─ [0]: CWE-416 
│                       │     ├ VendorSeverity   ╭ redhat: 1 
│                       │     │                  ╰ ubuntu: 2 
│                       │     ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/
│                       │     │                           │           A:L 
│                       │     │                           ╰ V3Score : 3.7 
│                       │     ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-107493 
│                       │     │                  ├ [1]: https://github.com/openssl/openssl/commit/0486dfadfec55
│                       │     │                  │      8e1808f59d35a8d79e541c4e7d7 
│                       │     │                  ├ [2]: https://github.com/openssl/openssl/commit/c57a5ccf0c060
│                       │     │                  │      755b5494a6870922b7c6cdd7dd8 
│                       │     │                  ├ [3]: https://github.com/openssl/openssl/commit/c8f6d04f8e6d4
│                       │     │                  │      0b1bf83334e4a2ec9daf5943a3d 
│                       │     │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-107493 
│                       │     │                  ├ [5]: https://openssl-library.org/news/secadv/20261117.txt 
│                       │     │                  ╰ [6]: https://www.cve.org/CVERecord?id=CVE-2026-107493 
│                       │     ├ PublishedDate   : 2026-11-17T09:17:25.87Z 
│                       │     ╰ LastModifiedDate: 2026-11-17T22:17:20.83Z 
│                       ├ [8] ╭ VulnerabilityID : CVE-2026-140044 
│                       │     ├ PkgID           : ssl_client@1.37.0-r31 
│                       │     ├ PkgName         : ssl_client 
│                       │     ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.37.0-r31?arch=x86_64&distr
│                       │     │                  │       o=3.24.4 
│                       │     │                  ╰ UID : 6f442197b414e09b 
│                       │     ├ InstalledVersion: 1.37.0-r31 
│                       │     ├ FixedVersion    : 1.37.0-r32 
│                       │     ├ Status          : fixed 
│                       │     ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                       │     │                  │         3487394e233aa2b5823 
│                       │     │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                       │     │                            1e31835ed00750f3fcc 
│                       │     ├ DataSource       ╭ ID  : alpine 
│                       │     │                  ├ Name: Alpine Secdb 
│                       │     │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │     ├ Fingerprint     : sha256:f9fff704dbc91153fefa2f16bc6a94084e1ae247279e4fa15933fb
│                       │     │                   c1edb8e433 
│                       │     ╰ Severity        : UNKNOWN 
│                       ╰ [9] ╭ VulnerabilityID : CVE-2026-4738 
│                             ├ PkgID           : zlib@1.3.2-r1 
│                             ├ PkgName         : zlib 
│                             ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/zlib@1.3.2-r1?arch=x86_64&distro=3.24.4 
│                             │                  ╰ UID : a36f4f741c6a4024 
│                             ├ InstalledVersion: 1.3.2-r1 
│                             ├ FixedVersion    : 1.4-r0 
│                             ├ Status          : fixed 
│                             ├ Layer            ╭ Digest: sha256:e1fbbc10b22c3267e09ca0099734862fc57c5ff11a5be
│                             │                  │         3487394e233aa2b5823 
│                             │                  ╰ DiffID: sha256:244e971a360fa3756dfba3310058c8d36237c669c63da
│                             │                            1e31835ed00750f3fcc 
│                             ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-4738 
│                             ├ DataSource       ╭ ID  : alpine 
│                             │                  ├ Name: Alpine Secdb 
│                             │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                             ├ Fingerprint     : sha256:d1386eabb9ad409ba591a6c91aa8dca0250edb0483cc92b7ccdfce
│                             │                   d95a249fa0 
│                             ├ Title           : Improper Restriction of Operations within the Bounds of a
│                             │                   Memory Buffe ... 
│                             ├ Description     : Improper Restriction of Operations within the Bounds of a
│                             │                   Memory Buffer vulnerability in OSGeo gdal
│                             │                   (frmts/zlib/contrib/infback9 modules). This vulnerability is
│                             │                   associated with program files inftree9.C‎.
│                             │                   
│                             │                   This issue affects gdal: before 3.11.0. 
│                             ├ Severity        : MEDIUM 
│                             ├ CweIDs           ─ [0]: CWE-119 
│                             ├ VendorSeverity   ╭ bitnami: 4 
│                             │                  ├ julia  : 4 
│                             │                  ╰ ubuntu : 2 
│                             ├ CVSS             ╭ bitnami ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/
│                             │                  │         │            VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y/R
│                             │                  │         │            :U/V:C/RE:L/U:Amber 
│                             │                  │         ╰ V40Score : 9.4 
│                             │                  ╰ julia   ╭ V40Vector: CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:P/VC:H/
│                             │                            │            VI:H/VA:H/SC:H/SI:H/SA:H/E:A/S:P/AU:Y/R
│                             │                            │            :U/V:C/RE:L/U:Amber 
│                             │                            ╰ V40Score : 9.4 
│                             ├ References       ╭ [0]: https://github.com/OSGeo/gdal/pull/12244 
│                             │                  ├ [1]: https://github.com/advisories/GHSA-hp6p-5qh5-w9fj 
│                             │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-4738 
│                             │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-4738 
│                             ├ PublishedDate   : 2026-03-24T04:17:29Z 
│                             ╰ LastModifiedDate: 2026-06-17T10:57:09.03Z 
╰ [1] ╭ Target  : Java 
      ├ Class   : lang-pkgs 
      ├ Type    : jar 
      ╰ Packages 
```
