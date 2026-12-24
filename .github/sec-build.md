```yaml
╭ [0] ╭ Target         : nmaguiar/nearless:build (alpine 3.25.1) 
│     ├ Class          : os-pkgs 
│     ├ Type           : alpine 
│     ├ Packages        
│     ╰ Vulnerabilities ╭ [0]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.1 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:ff2967fa365998096802b03d9fb57ebb044fe41093230f5907227
│                       │      │                   e50c9cc08db 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [1]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.1 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:5e45c1d4c0c7822656c12f76acba9d5f4e4d1bf229481da2a9b81
│                       │      │                   40a8d6e23a0 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [2]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.1 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7b8a1e6a5cce3f0a29fe695b8dc629adda8d9e5271ac50066ff2c
│                       │      │                   a40c455bed5 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [3]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox@1.38.0-r9 
│                       │      ├ PkgName         : busybox 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox@1.38.0-r9?arch=x86_64&distro=3
│                       │      │                  │       .25.1 
│                       │      │                  ╰ UID : 4192c7a8c91e27a8 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:6dc96f998567ab102ccf150e4ba9593f79111bf80898245e732b0
│                       │      │                   21445bd0617 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                       │      │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                       │      │                  │      53495.html 
│                       │      │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                       │      │                  │      ec026adc311092 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091817.html 
│                       │      │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091818.html 
│                       │      │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                       │      │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250828/e7f90492/attachment.htm 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [4]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.1 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a343351b90dc8c825fb7a1be2e46868df2fa9a468871d31d07313
│                       │      │                   e95f36aac15 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [5]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.1 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a8ed6ce61fd6dcf026d57b968f6dd96e577f3e928198d1d0ca165
│                       │      │                   c7f05971305 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [6]  ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.1 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:7da093be244ad5faea4bfd8cfcaf4dd82c4ac31bc41903756e3b1
│                       │      │                   8c03767304c 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ├ [7]  ╭ VulnerabilityID : CVE-2025-60876 
│                       │      ├ PkgID           : busybox-binsh@1.38.0-r9 
│                       │      ├ PkgName         : busybox-binsh 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/busybox-binsh@1.38.0-r9?arch=x86_64&di
│                       │      │                  │       stro=3.25.1 
│                       │      │                  ╰ UID : 48629a8347323c3e 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r11 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:8c9e261202bb39c85e27d86e553bb9f07bad01f204e5aa190b699
│                       │      │                   066a532bdb8 
│                       │      ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                       │      │                   injection 
│                       │      ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                       │      │                    other C0 control bytes in the HTTP request-target
│                       │      │                   (path/query), allowing the request line to be split and
│                       │      │                   attacker-controlled headers to be injected. To preserve the
│                       │      │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                       │      │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                       │      │                    be rejected (clients should use %20). 
│                       │      ├ Severity        : LOW 
│                       │      ├ CweIDs           ─ [0]: CWE-284 
│                       │      ├ VendorSeverity   ╭ redhat: 1 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                       │      │                           │           /A:N 
│                       │      │                           ╰ V3Score : 5.4 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                       │      │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                       │      │                  │      53495.html 
│                       │      │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                       │      │                  │      ec026adc311092 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091817.html 
│                       │      │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                       │      │                  │      ber/091818.html 
│                       │      │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                       │      │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                       │      │                  │      s/20250828/e7f90492/attachment.htm 
│                       │      │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                       │      │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                       │      ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                       │      ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
│                       ├ [8]  ╭ VulnerabilityID : CVE-2026-124747 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.1 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r12 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-124747 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:63cd382ebf1229e4d84923d363fc57a9497febe8ee90655e49681
│                       │      │                   3ce343aac7e 
│                       │      ├ Title           : busybox: Heap buffer overflow in wget FTP resume when the
│                       │      │                   resume offset exceeds the reported file size 
│                       │      ├ Description     : A flaw was found in BusyBox. When resuming a download over
│                       │      │                   File Transfer Protocol (FTP), the wget utility fails to
│                       │      │                   verify that the resume offset does not exceed the file size
│                       │      │                   reported by the server, resulting in an integer calculation
│                       │      │                   error. A malicious FTP server or an on-path network attacker
│                       │      │                    can exploit this issue by returning crafted file size
│                       │      │                   metadata, triggering a heap-based buffer overflow with
│                       │      │                   attacker-controlled data. Successful exploitation may allow
│                       │      │                   an attacker to execute arbitrary code or crash the
│                       │      │                   application, resulting in a denial of service (DoS). 
│                       │      ├ Severity        : HIGH 
│                       │      ├ CweIDs           ─ [0]: CWE-787 
│                       │      ├ VendorSeverity   ╭ redhat: 3 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-124747 
│                       │      │                  ├ [1]: https://bugzilla.redhat.com/show_bug.cgi?id=2569520 
│                       │      │                  ├ [2]: https://nvd.nist.gov/vuln/detail/CVE-2026-124747 
│                       │      │                  ╰ [3]: https://www.cve.org/CVERecord?id=CVE-2026-124747 
│                       │      ├ PublishedDate   : 2026-11-10T13:18:22.343Z 
│                       │      ╰ LastModifiedDate: 2026-11-14T03:17:23.86Z 
│                       ├ [9]  ╭ VulnerabilityID : CVE-2026-38753 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.1 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r10 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38753 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:a24e9f13cc96bffed6bb4432bbe09ed30b12459713ccb4a82a568
│                       │      │                   02f20bef82e 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via crafted AWK script
│                       │      │                   in awk_sub() function 
│                       │      ├ Description     : A use-after-free in the awk_sub() function (editors/awk.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted AWK script. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ─ [0]: CWE-416 
│                       │      ├ VendorSeverity   ╭ azure : 2 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 7.5 
│                       │      ├ References       ╭ [0]: http://busybox.com 
│                       │      │                  ├ [1]: https://access.redhat.com/security/cve/CVE-2026-38753 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092352.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38753 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38753 
│                       │      ├ PublishedDate   : 2026-07-15T21:16:36.677Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:58.763Z 
│                       ├ [10] ╭ VulnerabilityID : CVE-2026-38755 
│                       │      ├ PkgID           : ssl_client@1.38.0-r9 
│                       │      ├ PkgName         : ssl_client 
│                       │      ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                       │      │                  │       o=3.25.1 
│                       │      │                  ╰ UID : ec82c431ba667847 
│                       │      ├ InstalledVersion: 1.38.0-r9 
│                       │      ├ FixedVersion    : 1.38.0-r13 
│                       │      ├ Status          : fixed 
│                       │      ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                       │      │                  │         f5e530cfe2766b1d427e 
│                       │      │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                       │      │                            1684d7cc5eef16e34b80 
│                       │      ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-38755 
│                       │      ├ DataSource       ╭ ID  : alpine 
│                       │      │                  ├ Name: Alpine Secdb 
│                       │      │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                       │      ├ Fingerprint     : sha256:981d739f3a6311a2bfaea0c551cd7fa732e15c4a30e06b38eabb6
│                       │      │                   e8d971a1a2d 
│                       │      ├ Title           : busybox: Busybox: Denial of Service via heap overflow in
│                       │      │                   evalcommand() function 
│                       │      ├ Description     : A heap overflow in the evalcommand() function (shell/ash.c)
│                       │      │                   of Busybox v1.38.0 allows attackers to cause a Denial of
│                       │      │                   Service (DoS) via supplying a crafted input. 
│                       │      ├ Severity        : MEDIUM 
│                       │      ├ CweIDs           ╭ [0]: CWE-674 
│                       │      │                  ╰ [1]: CWE-122 
│                       │      ├ VendorSeverity   ╭ azure : 3 
│                       │      │                  ├ redhat: 2 
│                       │      │                  ╰ ubuntu: 2 
│                       │      ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:N
│                       │      │                           │           /A:H 
│                       │      │                           ╰ V3Score : 5.5 
│                       │      ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2026-38755 
│                       │      │                  ├ [1]: https://busybox.com 
│                       │      │                  ├ [2]: https://busybox.net 
│                       │      │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2026-June/
│                       │      │                  │      092354.html 
│                       │      │                  ├ [4]: https://nvd.nist.gov/vuln/detail/CVE-2026-38755 
│                       │      │                  ╰ [5]: https://www.cve.org/CVERecord?id=CVE-2026-38755 
│                       │      ├ PublishedDate   : 2026-07-15T22:16:47.34Z 
│                       │      ╰ LastModifiedDate: 2026-07-20T16:16:59.113Z 
│                       ╰ [11] ╭ VulnerabilityID : CVE-2025-60876 
│                              ├ PkgID           : ssl_client@1.38.0-r9 
│                              ├ PkgName         : ssl_client 
│                              ├ PkgIdentifier    ╭ PURL: pkg:apk/alpine/ssl_client@1.38.0-r9?arch=x86_64&distr
│                              │                  │       o=3.25.1 
│                              │                  ╰ UID : ec82c431ba667847 
│                              ├ InstalledVersion: 1.38.0-r9 
│                              ├ FixedVersion    : 1.38.0-r11 
│                              ├ Status          : fixed 
│                              ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357b
│                              │                  │         f5e530cfe2766b1d427e 
│                              │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e
│                              │                            1684d7cc5eef16e34b80 
│                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2025-60876 
│                              ├ DataSource       ╭ ID  : alpine 
│                              │                  ├ Name: Alpine Secdb 
│                              │                  ╰ URL : https://secdb.alpinelinux.org/ 
│                              ├ Fingerprint     : sha256:dd2392f097005a462c51b9f8dc2ef56ea395ee15121e335104d17
│                              │                   a66a9fc2015 
│                              ├ Title           : busybox: BusyBox wget: HTTP request-target allows header
│                              │                   injection 
│                              ├ Description     : BusyBox wget thru 1.3.7 accepted raw CR (0x0D)/LF (0x0A) and
│                              │                    other C0 control bytes in the HTTP request-target
│                              │                   (path/query), allowing the request line to be split and
│                              │                   attacker-controlled headers to be injected. To preserve the
│                              │                   HTTP/1.1 request-line shape METHOD SP request-target SP
│                              │                   HTTP/1.1, a raw space (0x20) in the request-target must also
│                              │                    be rejected (clients should use %20). 
│                              ├ Severity        : LOW 
│                              ├ CweIDs           ─ [0]: CWE-284 
│                              ├ VendorSeverity   ╭ redhat: 1 
│                              │                  ╰ ubuntu: 2 
│                              ├ CVSS             ─ redhat ╭ V3Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:L/I:L
│                              │                           │           /A:N 
│                              │                           ╰ V3Score : 5.4 
│                              ├ References       ╭ [0]: https://access.redhat.com/security/cve/CVE-2025-60876 
│                              │                  ├ [1]: https://cert-portal.siemens.com/productcert/html/ssa-2
│                              │                  │      53495.html 
│                              │                  ├ [2]: https://gist.github.com/subyumatest/41554af6a72aedaaca
│                              │                  │      ec026adc311092 
│                              │                  ├ [3]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                              │                  │      ber/091817.html 
│                              │                  ├ [4]: https://lists.busybox.net/pipermail/busybox/2025-Novem
│                              │                  │      ber/091818.html 
│                              │                  ├ [5]: https://lists.busybox.net/pipermail/busybox/attachment
│                              │                  │      s/20250823/ccdc96ef/attachment-0001.htm 
│                              │                  ├ [6]: https://lists.busybox.net/pipermail/busybox/attachment
│                              │                  │      s/20250828/e7f90492/attachment.htm 
│                              │                  ├ [7]: https://nvd.nist.gov/vuln/detail/CVE-2025-60876 
│                              │                  ╰ [8]: https://www.cve.org/CVERecord?id=CVE-2025-60876 
│                              ├ PublishedDate   : 2025-11-10T20:15:48.683Z 
│                              ╰ LastModifiedDate: 2026-06-17T09:50:10.33Z 
╰ [1] ╭ Target         : Java 
      ├ Class          : lang-pkgs 
      ├ Type           : jar 
      ├ Packages        
      ╰ Vulnerabilities ─ [0] ╭ VulnerabilityID : CVE-2026-142242 
                              ├ VendorIDs        ─ [0]: GHSA-j78m-9g88-c867 
                              ├ PkgName         : io.jsonwebtoken:jjwt-impl 
                              ├ PkgPath         : openaf/openaf.jar 
                              ├ PkgIdentifier    ╭ PURL: pkg:maven/io.jsonwebtoken/jjwt-impl@0.13.0 
                              │                  ╰ UID : fb75cc968ac3dc0d 
                              ├ InstalledVersion: 0.13.0 
                              ├ Status          : affected 
                              ├ Layer            ╭ Digest: sha256:47e4bed96f6cdd23415c3f98e1aeb4a77ffe48cb357bf
                              │                  │         5e530cfe2766b1d427e 
                              │                  ╰ DiffID: sha256:80c12ce71ea7027b612a993dc38a2b754e1d6896814e1
                              │                            684d7cc5eef16e34b80 
                              ├ SeveritySource  : ghsa 
                              ├ PrimaryURL      : https://avd.aquasec.com/nvd/cve-2026-142242 
                              ├ DataSource       ╭ ID  : ghsa 
                              │                  ├ Name: GitHub Security Advisory Maven 
                              │                  ╰ URL : https://github.com/advisories?query=type%3Areviewed+ec
                              │                          osystem%3Amaven 
                              ├ Fingerprint     : sha256:7f194041c61ee139005338a984d1f51b7b760f894da1e16e148e8d
                              │                   94a1869fa6 
                              ├ Title           : JWT vulnerable to memory exhaustion through unbounded JWE
                              │                   decompression 
                              ├ Description     : JJWT through 0.13.0 contains an unbounded decompression
                              │                   vulnerability in DefaultJwtParser that allows unauthenticated
                              │                    remote attackers to exhaust memory by submitting highly
                              │                   compressible JWEs. Attackers who know the recipient's public
                              │                   key can craft small DEF or GZIP compressed JWEs using
                              │                   RSA-OAEP, RSA1_5 or ECDH-ES that inflate to hundreds of
                              │                   megabytes, causing OutOfMemoryError and denial of service. 
                              ├ Severity        : HIGH 
                              ├ CweIDs           ─ [0]: CWE-409 
                              ├ VendorSeverity   ─ ghsa: 3 
                              ├ CVSS             ─ ghsa ╭ V3Vector : CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H 
                              │                         ├ V40Vector: CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:
                              │                         │            N/VA:H/SC:N/SI:N/SA:N 
                              │                         ├ V3Score  : 5.9 
                              │                         ╰ V40Score : 8.2 
                              ├ References       ╭ [0]: https://github.com/jwtk/jjwt 
                              │                  ├ [1]: https://github.com/jwtk/jjwt/blob/0.13.0/impl/src/main/
                              │                  │      java/io/jsonwebtoken/impl/DefaultJwtParser.java#L567-L5
                              │                  │      91 
                              │                  ├ [2]: https://github.com/jwtk/jjwt/blob/0.13.0/impl/src/main/
                              │                  │      java/io/jsonwebtoken/impl/compression/AbstractCompressi
                              │                  │      onAlgorithm.java#L153-L168 
                              │                  ├ [3]: https://nvd.nist.gov/vuln/detail/CVE-2026-142242 
                              │                  ╰ [4]: https://www.vulncheck.com/advisories/jjwt-through-0.13.
                              │                         0-memory-exhaustion-via-unbounded-jwe-payload-decompres
                              │                         sion 
                              ├ PublishedDate   : 2026-12-02T17:17:48.28Z 
                              ╰ LastModifiedDate: 2026-12-04T16:29:40.94Z 
```
