# unkernel の Debian イメージ — NOTICE

## 出典

- 素材: unkernel 0.3.0-261208-e33fa0c のリリースに含まれる Debian 13.7（trixie）のルートファイルシステム（erofs、aarch64）
  - イメージ名: `debian-13.7-f690ed220a14dcec`
- 配布元: https://github.com/pithings/unkernel/releases/tag/v0.3.0-261208-e33fa0c の `debian.erofs`
  - SHA-256: `15c80aff5089bf6cbcd82964bcecafa1bea5086aa526170bcbd4974b947cdf78`（リリースの `distros.json` の値と一致）
  - 大きさ: 77,791,232 バイト
- イメージの作り方: https://github.com/pithings/unkernel の `guest/distro/debian/build.sh` と `pins.sh`（タグ v0.3.0-261208-e33fa0c）
  - 土台は Debian 公式の `debian:trixie-slim`（arm64）のルートファイルシステム。debuerreotype が公開しているもの（docker-debian-artifacts のコミット `5994ab615f09f401eef80676e152b497e2a7b3ba`、snapshot.debian.org の 2026-11-16 時点）
  - そこに次のパッケージを追加している: curl wget ca-certificates unzip procps less vim-tiny xz-utils zstd iproute2 htop tmux sudo libatomic1 sysv-rc dbus-daemon libxcb-cursor0 libfontconfig1
  - ユーザー `user`（シェルは `/bin/bash`、パスワードなしで `sudo` 可）と、unkernel 用の起動スクリプト（`/usr/local/sbin/kw-init` など。GPL-2.0-or-later）を加えている
- **無加工でコピー**している。

## 中身とライセンス

Debian の main（DFSG に沿った自由なソフトウェア）のパッケージだけで作られている。入っているパッケージは 151 個。
版はイメージ内の `dpkg-query -W`、ライセンスは各パッケージの `/usr/share/doc/<パッケージ>/copyright` の `License:` 行から取った（2026-12-11 にこのイメージを起動して確認）。
「※」は copyright ファイルが機械可読の形式でないため、本文を読んで主なライセンスを書いたもの。正確な条件は各 copyright ファイルを見ること。

| パッケージ | 版 | ソースパッケージ | ライセンス（copyright ファイルに出てくるもの） |
| --- | --- | --- | --- |
| apt | 3.0.4 | apt | BSD-3-clause / Expat / GPL-2 / GPL-2+ / GPL-2+ and curl / curl |
| base-files | 13.8+deb13u7 | base-files | GPL-2+ / verbatim |
| base-passwd | 3.6.7 | base-passwd | GPL-2 / public-domain |
| bash | 5.2.37-2+b10 | bash | BSD-4-clause-UC / BSD-4-clause-UC and MIT-like / GFDL-NIV-1.3 / GPL-2+ / GPL-3+ / GPL-3+ with Bison exception / Latex2e / MIT-like / permissive |
| bsdutils | 1:2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| ca-certificates | 20250419+deb13u1 | ca-certificates | GPL-2+ / MPL-2.0 |
| coreutils | 9.7-3 | coreutils | BSD-4-clause-UC / FSFULLR / GFDL-NIV-1.3 / GPL-3+ / GPL-3+ and BSD-4-clause-UC / GPL-3+ and ISC / ISC |
| curl | 8.14.1-2+deb13u7 | curl | BSD-3-Clause / BSD-3-clause / BSD-4-Clause-UC / FSFULLR / GPL-2+ with Autoconf-data exception / GPL-2+ with Libtool exception / GPL-3+ with Autoconf-data exception / ISC / OLDAP-2.8 / X11 / curl / curl and ISC |
| dash | 0.5.12-12 | dash | BSD-3-Clause / BSD-3-clause / GPL-2+ / public-domain |
| dbus-bin | 1.16.2-2 | dbus | AFL-2.1 / BSD-3-clause / BSD-3-clause and BSD-3-clause-generic / BSD-3-clause-generic / Expat / GPL-2+ / GPL-2+ or AFL-2.1, and Expat and Tcl-BSDish / LGPL-2.1+ / Tcl-BSDish / g10-permissive |
| dbus-daemon | 1.16.2-2 | dbus | AFL-2.1 / BSD-3-clause / BSD-3-clause and BSD-3-clause-generic / BSD-3-clause-generic / Expat / GPL-2+ / GPL-2+ or AFL-2.1, and Expat and Tcl-BSDish / LGPL-2.1+ / Tcl-BSDish / g10-permissive |
| dbus-session-bus-common | 1.16.2-2 | dbus | AFL-2.1 / BSD-3-clause / BSD-3-clause and BSD-3-clause-generic / BSD-3-clause-generic / Expat / GPL-2+ / GPL-2+ or AFL-2.1, and Expat and Tcl-BSDish / LGPL-2.1+ / Tcl-BSDish / g10-permissive |
| debconf | 1.5.91 | debconf | BSD-2-clause |
| debian-archive-keyring | 2025.1 | debian-archive-keyring | GPL-2+ ※ |
| debianutils | 5.23.2 | debianutils | GPL-2+ / SMAIL-GPL / public-domain |
| diffutils | 1:3.10-4 | diffutils | FSFAP / FSFULLR / GFDL-NIV-1.3 / GPL-2+ / GPL-3+ / GPL-3+ and FSFULLR / GPL-3+ with autoconf exception / GPL-3+ with texinfo exception / LGPL-2.0+ / LGPL-2.1+ / LGPL-3.0+ / LGPL-3.0+ or GPL-2+ / X11 / public-domain |
| dpkg | 1.22.22 | dpkg | GPL-2+ / public-domain-s-s-d |
| findutils | 4.10.0-3 | findutils | BSD-3-clause / BSD-3-clause or GPL-3+ / BSD-3-clause or LGPL-2.1+ / BSD-3-clause or LGPL-3+ / FSFAP / FSFULLR / FSFULLR or GPL or LGPL / GFDL-NIV-1.3+ / GFDL-NIV-1.3+ or GFDL-NIV-1.3+ / GPL / GPL with automake exception / GPL-2+ / GPL-2+ with Autoconf-data exception / GPL-3+ / GPL-3+ with Autoconf-data exception / GPL-3+ with Bison-2.2 exception / ISC / ISC or LGPL-2.1+ / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3 / LGPL-3+ / X11 / public-domain |
| fontconfig-config | 2.15.0-2.3 | fontconfig | MIT-like（HPND） ※ |
| fonts-dejavu-core | 2.37-8 | fonts-dejavu | GPL-2+ / bitstream-vera |
| fonts-dejavu-mono | 2.37-8 | fonts-dejavu | GPL-2+ / bitstream-vera |
| gcc-14-base | 14.2.0-19 | gcc-14 | GPL-3+ with GCC Runtime Library Exception ※ |
| grep | 3.11-4+b1 | grep | GPL-3+ |
| gzip | 1.13-1+deb13u1 | gzip | FSF-manpages / GFDL-1.3+-no-invariant / GPL-3+ |
| hostname | 3.25 | hostname | GPL-2 |
| htop | 3.4.1-5 | htop | GPL-2+ |
| init-system-helpers | 1.69~deb13u1 | init-system-helpers | BSD-3-clause / GPL-2+ |
| insserv | 1.26.0-1 | insserv | GPL-2+ ※ |
| iproute2 | 6.15.0-1 | iproute2 | GPL-2 |
| less | 668-1 | less | GPL-3+ / GPL-3+ or Less / GPL-3+ or Less, and X11 / Less / Spencer-86 / X11 / public-domain |
| libacl1 | 2.3.2-2+b1 | acl | GPL-2+ / LGPL-2+ |
| libapparmor1 | 4.1.0-1 | apparmor | BSD-3-clause / BSD-3-clause or GPL-2+ / GPL-2 / GPL-2+ / LGPL-2.1+ |
| libapt-pkg7.0 | 3.0.4 | apt | BSD-3-clause / Expat / GPL-2 / GPL-2+ / GPL-2+ and curl / curl |
| libatomic1 | 14.2.0-19 | gcc-14 | GPL-3+ with GCC Runtime Library Exception ※ |
| libattr1 | 1:2.5.2-3 | attr | GPL-2+ / LGPL-2+ |
| libaudit-common | 1:4.0.2-2+deb13u1 | audit | GPL-2 / LGPL-2.1 |
| libaudit1 | 1:4.0.2-2+deb13u1 | audit | GPL-2 / LGPL-2.1 |
| libblkid1 | 2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| libbpf1 | 1:1.5.0-3 | libbpf | BSD-2-Clause / BSD-3-Clause / GPL-2 with Linux-syscall-note exception / GPL-2 with Linux-syscall-note exception OR BSD-3-Clause / GPL-2+ / GPL-2.0 / LGPL-2.1 / LGPL-2.1 or BSD-2-Clause |
| libbrotli1 | 1.1.0-2+deb13u1 | brotli | MIT |
| libbsd0 | 0.12.2-2 | libbsd | BSD-2-clause / BSD-2-clause-NetBSD / BSD-2-clause-author / BSD-2-clause-verbatim / BSD-3-clause / BSD-3-clause-John-Birrell / BSD-3-clause-Regents / BSD-3-clause-Regents and BSD-2-clause-NetBSD / BSD-3-clause-author / BSD-5-clause-Peter-Wemm / Beerware / Expat / ISC / ISC-Original / public-domain |
| libbz2-1.0 | 1.0.8-6 | bzip2 | BSD-variant / GPL-2 |
| libc-bin | 2.41-12+deb13u4 | glibc | BSD-2-clause / BSD-2-clause or GPL-2 / BSD-3-clause-Berkeley / BSD-3-clause-Berkeley and BSD-3-clause-WIDE / BSD-3-clause-Berkeley and DEC / BSD-3-clause-Berkeley and DEC and IBM and ISC / BSD-3-clause-Berkeley and DEC and ISC / BSD-3-clause-Berkeley and DEC and ISC and LGPL-2.1+ / BSD-3-clause-Berkeley and DEC and LGPL-2.1+ / BSD-3-clause-Berkeley and ISC / BSD-3-clause-Berkeley and LGPL-2.1+ / BSD-3-clause-Berkeley and LGPL-2.1+ and Univ-Coimbra / BSD-3-clause-Carnegie / BSD-3-clause-Oracle / BSD-3-clause-WIDE / BSD-like-Spencer / BSL-1.0 / CORE-MATH / Carnegie / Carnegie and LGPL-2.1+ / DEC / FSFAP / GPL-2 / GPL-2+ / GPL-2+-with-link-exception / GPL-3+ / IBM / IBM and ISC / ISC / ISC and LGPL-2.1+ / Inner-Net / Inner-Net and LGPL-2.1+ / LGPL-2+ / LGPL-2.1+ / LGPL-2.1+ and GPL-2 / LGPL-2.1+ and SunPro / LGPL-2.1+-with-link-exception / LGPL-3+ / MIT-like-Lord / PCRE / SunPro / Unicode-DFS-2016 / Univ-Coimbra / public-domain |
| libc6 | 2.41-12+deb13u4 | glibc | BSD-2-clause / BSD-2-clause or GPL-2 / BSD-3-clause-Berkeley / BSD-3-clause-Berkeley and BSD-3-clause-WIDE / BSD-3-clause-Berkeley and DEC / BSD-3-clause-Berkeley and DEC and IBM and ISC / BSD-3-clause-Berkeley and DEC and ISC / BSD-3-clause-Berkeley and DEC and ISC and LGPL-2.1+ / BSD-3-clause-Berkeley and DEC and LGPL-2.1+ / BSD-3-clause-Berkeley and ISC / BSD-3-clause-Berkeley and LGPL-2.1+ / BSD-3-clause-Berkeley and LGPL-2.1+ and Univ-Coimbra / BSD-3-clause-Carnegie / BSD-3-clause-Oracle / BSD-3-clause-WIDE / BSD-like-Spencer / BSL-1.0 / CORE-MATH / Carnegie / Carnegie and LGPL-2.1+ / DEC / FSFAP / GPL-2 / GPL-2+ / GPL-2+-with-link-exception / GPL-3+ / IBM / IBM and ISC / ISC / ISC and LGPL-2.1+ / Inner-Net / Inner-Net and LGPL-2.1+ / LGPL-2+ / LGPL-2.1+ / LGPL-2.1+ and GPL-2 / LGPL-2.1+ and SunPro / LGPL-2.1+-with-link-exception / LGPL-3+ / MIT-like-Lord / PCRE / SunPro / Unicode-DFS-2016 / Univ-Coimbra / public-domain |
| libcap-ng0 | 0.8.5-4+b1 | libcap-ng | GPL-2+ / GPL-3 / LGPL-2.1+ |
| libcap2 | 1:2.75-10+deb13u1+b3 | libcap2 | BSD-3-clause / BSD-3-clause or GPL-2 / BSD-3-clause or GPL-2+ / GPL-2 / GPL-2+ |
| libcap2-bin | 1:2.75-10+deb13u1+b3 | libcap2 | BSD-3-clause / BSD-3-clause or GPL-2 / BSD-3-clause or GPL-2+ / GPL-2 / GPL-2+ |
| libcom-err2 | 1.47.2-3+b12 | e2fsprogs | 0BSD / Apache-2 / BSD-3-Clause / BSD-3-Clause-Variant / BSD-4-Clause-CMU / Expat / GPL or MIT-US-export / GPL-2 / GPL-2+ / GPL-2+ with Texinfo exception / ISC / Kazlib / LGPL-2 / Latex2e |
| libcrypt1 | 1:4.4.38-1 | libxcrypt | LGPL-2.1+ / BSD-3-clause / BSD-2-clause / 0BSD / public-domain ※ |
| libcurl4t64 | 8.14.1-2+deb13u7 | curl | BSD-3-Clause / BSD-3-clause / BSD-4-Clause-UC / FSFULLR / GPL-2+ with Autoconf-data exception / GPL-2+ with Libtool exception / GPL-3+ with Autoconf-data exception / ISC / OLDAP-2.8 / X11 / curl / curl and ISC |
| libdb5.3t64 | 5.3.28+dfsg2-9 | db5.3 | Artistic or BSD-3-clause / BSD-3-clause / BSD-3-clause-fjord / GPL / GPL or Artistic / GPL-3 / MIT-old / Ms-PL / Sleepycat / Sleepycat and BSD-3-clause / TCL-like / X11 / zlib |
| libdbus-1-3 | 1.16.2-2 | dbus | AFL-2.1 / BSD-3-clause / BSD-3-clause and BSD-3-clause-generic / BSD-3-clause-generic / Expat / GPL-2+ / GPL-2+ or AFL-2.1, and Expat and Tcl-BSDish / LGPL-2.1+ / Tcl-BSDish / g10-permissive |
| libdebconfclient0 | 0.280 | cdebconf | BSD-2-Clause / BSD-2-clause / GPL-2+ |
| libelf1t64 | 0.192-4 | elfutils | BSD-2-clause / GFDL-NIV-1.3 / GPL-3+ / GPL-3+ with Bison exception / LGPL-2.1+ / LGPL-3+ or GPL-2+ |
| libevent-core-2.1-7t64 | 2.1.13-stable-1~deb13u1 | libevent | BSD-2-clause / BSD-3-clause / BSL / Expat / FSFUL / FSFULLR / FSFULLR-No-Warranty / GPL-2+ / GPL-3+ / ISC / curl |
| libexpat1 | 2.9.0-1~deb13u1 | expat | MIT |
| libffi8 | 3.4.8-2 | libffi | Expat / GPL / GPL-2+ / GPL-3+ / MPL-1.1 or GPL-2+ or LGPL-2.1+ / X11 / public-domain |
| libfontconfig1 | 2.15.0-2.3 | fontconfig | MIT-like（HPND） ※ |
| libfreetype6 | 2.13.3+dfsg-1+deb13u1 | freetype | BSD-3-Clause / BSL-1.0 / Expat / FSFAP / FTL / FTL and Expat / GPL-2+ / GPL-3+ / MIT-Modern-Variant / MIT-SMC / OpenGroup-MIT / Public-Domain / Zlib |
| libgcc-s1 | 14.2.0-19 | gcc-14 | GPL-3+ with GCC Runtime Library Exception ※ |
| libgmp10 | 2:6.3.0+dfsg-3 | gmp | GPL-2+ / GPL-2+ or LGPL-3+ / GPL-3+ / GPL-3+ with Bison exception / LGPL-3+ |
| libgnutls30t64 | 3.8.9-3+deb13u4 | gnutls28 | Apache-2.0 / BSD-3-Clause / CC0 license / Expat / FSFAP / GPLv3+ / LGPLv2.1+ / LGPLv3+_or_GPLv2+ / The main library is licensed under GNU Lesser |
| libgssapi-krb5-2 | 1.21.3-5+deb13u1 | krb5 | MIT（Kerberos） ※ |
| libhogweed6t64 | 3.10.1-1 | nettle | Expat / GAP / GPL-2 / GPL-2+ / GPL-3+ with Autoconf exception / LGPL-2+ / LGPL-3+ / LGPL-3+ or GPL-2+ / public-domain |
| libidn2-0 | 2.3.8-2 | libidn2 | Expat / GPL-2+ / GPL-3+ / LGPL-3+ / LGPL-3+ or GPL-2+ / Unicode |
| libjemalloc2 | 5.3.0-3 | jemalloc | BSD-2-Clause / BSD-2-Clause-Chemeris / BSD-3-Clause / BSD-3-Clause-Google / BSD-3-Clause-Hiroshima-University / Expat |
| libk5crypto3 | 1.21.3-5+deb13u1 | krb5 | MIT（Kerberos） ※ |
| libkeyutils1 | 1.6.3-6 | keyutils | GPL-2+ / LGPL-2+ |
| libkrb5-3 | 1.21.3-5+deb13u1 | krb5 | MIT（Kerberos） ※ |
| libkrb5support0 | 1.21.3-5+deb13u1 | krb5 | MIT（Kerberos） ※ |
| liblastlog2-2 | 2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| libldap2 | 2.6.10+dfsg-1 | openldap | BSD-3-clause / BSD-3-clause-California / BSD-3-clause-variant / BSD-4-clause-California / Beerware / Expat / Expat-ISC / Expat-UNM / F5 / FSF-unlimited / FSF-unlimited and GPL-2+ with Autoconf exception / FSF-unlimited and GPL-2+ with Libtool exception / FSF-unlimited and OpenLDAP-2.8 / GPL-2+ / GPL-2+ with Autoconf exception / GPL-2+ with Libtool exception / GPL-2+ with Libtool exception and GPL-3+ with Libtool exception and GPL-3+ / GPL-3+ / GPL-3+ with Autoconf exception / GPL-3+ with Libtool exception / JCG / MIT-XC / NeoSoft-permissive / OpenLDAP-2.8 / OpenLDAP-2.8 and BSD-3-clause / OpenLDAP-2.8 and BSD-3-clause-variant / OpenLDAP-2.8 and BSD-4-clause-California / OpenLDAP-2.8 and Beerware / OpenLDAP-2.8 and Expat / OpenLDAP-2.8 and Expat-ISC / OpenLDAP-2.8 and Expat-UNM / OpenLDAP-2.8 and FSF-unlimited and GPL-2+ with Libtool exception / OpenLDAP-2.8 and JCG and UMich / OpenLDAP-2.8 and UMich / OpenLDAP-2.8 and UMich and F5 / UMich / public-domain |
| liblz4-1 | 1.10.0-4 | lz4 | BSD-2-clause / BSD-2-clause or GPL-2+ / GPL-2+ |
| liblzma5 | 5.8.1-1+deb13u2 | xz-utils | 0BSD / FSFUL / FSFULLR / GPL-2+ / GPL-3.0-or-later-WITH-Autoconf-exception-macro / LGPL-2.1+ / PD / PD-debian / noderivs / none / permissive-nowarranty |
| libmd0 | 1.1.0-2+b1 | libmd | BSD-2-clause / BSD-2-clause-NetBSD / BSD-3-clause / BSD-3-clause-Aaron-D-Gifford / Beerware / ISC / public-domain-md4 / public-domain-md5 / public-domain-sha1 |
| libmnl0 | 1.0.5-3 | libmnl | GPL-2+ / LGPL-2.1 |
| libmount1 | 2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| libncursesw6 | 6.5+20250216-2 | ncurses | BSD-3-clause / MIT/X11 / X11 |
| libnettle8t64 | 3.10.1-1 | nettle | Expat / GAP / GPL-2 / GPL-2+ / GPL-3+ with Autoconf exception / LGPL-2+ / LGPL-3+ / LGPL-3+ or GPL-2+ / public-domain |
| libnghttp2-14 | 1.64.0-1.1+deb13u1 | nghttp2 | BSD-2-clause / Expat / GPL-3+ with autoconf exception / MIT / all-permissive |
| libnghttp3-9 | 1.8.0-1 | nghttp3 | FSFAP / FSFUL / FSFULLR / FSFULLR and MIT / GPL-2+ with Autoconf generic exception / GPL-2+ with Libtool Exception / GPL-3+ / GPL-3+ with Autoconf generic exception / MIT |
| libp11-kit0 | 0.25.5-3 | p11-kit | Apache-2.0 / BSD-3-clause / FSFAP / FSFULLR / GPL-2+ with Autoconf-data exception / GPL-3+ with Autoconf-data exception / ISC / LGPL-2.1+ / X11 / customFSFUL / customFSFULLRWD |
| libpam-modules | 1.7.0-5 | pam | BSD-3-clause or GPL / BSD-tcp_wrappers / Beerware / GPL-2 / GPL-2+ / GPL-3 / GPL-3+ with Bison exception / LGPL-2+ / public-domain |
| libpam-modules-bin | 1.7.0-5 | pam | BSD-3-clause or GPL / BSD-tcp_wrappers / Beerware / GPL-2 / GPL-2+ / GPL-3 / GPL-3+ with Bison exception / LGPL-2+ / public-domain |
| libpam-runtime | 1.7.0-5 | pam | BSD-3-clause or GPL / BSD-tcp_wrappers / Beerware / GPL-2 / GPL-2+ / GPL-3 / GPL-3+ with Bison exception / LGPL-2+ / public-domain |
| libpam0g | 1.7.0-5 | pam | BSD-3-clause or GPL / BSD-tcp_wrappers / Beerware / GPL-2 / GPL-2+ / GPL-3 / GPL-3+ with Bison exception / LGPL-2+ / public-domain |
| libpcre2-8-0 | 10.46-1~deb13u3 | pcre2 | BSD-2-clause / BSD-3-clause / BSD-3-clause-Cambridge with BINARY LIBRARY-LIKE PACKAGES exception / X11 / public-domain |
| libpng16-16t64 | 1.6.48-1+deb13u6 | libpng1.6 | Apache-2.0 / BSD-3-clause / BSD-like-with-advertising-clause / GPL-2+ / GPL-2+ or BSD-like-with-advertising-clause / expat / libpng / libpng OR Apache-2.0 OR BSD-3-clause |
| libproc2-0 | 2:4.0.4-9 | procps | GPL-2.0+ / LGPL-2.0+ / LGPL-2.1+ |
| libpsl5t64 | 0.21.2-1.1+b1 | libpsl | Chromium / MIT / gnulib |
| librtmp1 | 2.4+20151223.gitfa8646d.1-2+b5 | rtmpdump | LGPL-2.1+ ※ |
| libsasl2-2 | 2.1.28+dfsg1-9 | cyrus-sasl2 | BSD-2-clause / BSD-2-clause and MIT-CMU / BSD-2.2-clause / BSD-3-Clause-Attribution / BSD-3-Clause-Attribution and IBM-as-is / BSD-3-Clause-Attribution and MIT-Export / BSD-3-clause / BSD-3-clause-JANET / BSD-3-clause-JANET and BSD-3-Clause-Attribution / BSD-3-clause-PADL / BSD-3-clause-PADL and MIT-OpenVision / BSD-4-clause-UC / FSFULLR / FSFULLR and MIT-CMU / GPL-3 / GPL-3+ / IBM-as-is / MIT-CMU / MIT-Export / MIT-OpenVision / OpenLDAP / RSA-MD |
| libsasl2-modules-db | 2.1.28+dfsg1-9 | cyrus-sasl2 | BSD-2-clause / BSD-2-clause and MIT-CMU / BSD-2.2-clause / BSD-3-Clause-Attribution / BSD-3-Clause-Attribution and IBM-as-is / BSD-3-Clause-Attribution and MIT-Export / BSD-3-clause / BSD-3-clause-JANET / BSD-3-clause-JANET and BSD-3-Clause-Attribution / BSD-3-clause-PADL / BSD-3-clause-PADL and MIT-OpenVision / BSD-4-clause-UC / FSFULLR / FSFULLR and MIT-CMU / GPL-3 / GPL-3+ / IBM-as-is / MIT-CMU / MIT-Export / MIT-OpenVision / OpenLDAP / RSA-MD |
| libseccomp2 | 2.6.0-2 | libseccomp | LGPL-2.1 |
| libselinux1 | 3.8.1-1 | libselinux | GPL-2 / public-domain |
| libsemanage-common | 3.8.1-1 | libsemanage | GPL-2 / LGPL-2.1+ |
| libsemanage2 | 3.8.1-1 | libsemanage | GPL-2 / LGPL-2.1+ |
| libsepol2 | 3.8.1-1 | libsepol | GPL-2 / GPL-2+ / LGPL-2.1+ / Zlib |
| libsmartcols1 | 2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| libsqlite3-0 | 3.46.1-7+deb13u2 | sqlite3 | GPL-2+ / public-domain |
| libssh2-1t64 | 1.11.1-1+deb13u2 | libssh2 | BSD3 / ISC |
| libssl3t64 | 3.5.7-1~deb13u3 | openssl | Apache-2.0 / Artistic / Artistic or GPL-1+ / GPL-1+ |
| libstdc++6 | 14.2.0-19 | gcc-14 | GPL-3+ with GCC Runtime Library Exception ※ |
| libsystemd0 | 257.13-1~deb13u1 | systemd | CC0-1.0 / Expat / GPL-2 with Linux-syscall-note exception / GPL-2+ / LGPL-2.1+ / public-domain |
| libtasn1-6 | 4.20.0-2+deb13u1 | libtasn1-6 | LGPL-2.1+ ※ |
| libtinfo6 | 6.5+20250216-2 | ncurses | BSD-3-clause / MIT/X11 / X11 |
| libtirpc-common | 1.3.6+ds-1 | libtirpc | BSD-2-Clause / BSD-3-Clause / BSD-4-Clause / GPL-2 / LGPL-2.1+ / PERMISSIVE / __AUTO_PERMISSIVE__ |
| libtirpc3t64 | 1.3.6+ds-1 | libtirpc | BSD-2-Clause / BSD-3-Clause / BSD-4-Clause / GPL-2 / LGPL-2.1+ / PERMISSIVE / __AUTO_PERMISSIVE__ |
| libudev1 | 257.13-1~deb13u1 | systemd | CC0-1.0 / Expat / GPL-2 with Linux-syscall-note exception / GPL-2+ / LGPL-2.1+ / public-domain |
| libunistring5 | 1.3-2 | libunistring | BSD-3-clause or LGPL-2.1+ / BSD-3-clause or LGPL-3+ / FreeSoftware / GFDL-1.2+ or GPL-3+ or LGPL-3 / GFDL-1.3+ / GPL-2+ / GPL-2+ with distribution exception / GPL-2+ with distribution exception, Expat and GPL-2+ / GPL-3+ / ISC or LGPL-2.1+ / LGPL-2+ / LGPL-2+ or LGPL-3+ / LGPL-2.1+ / LGPL-3 / LGPL-3+ / Unicode-DFS-2016 / X11 / bsd-3-clause / gfdl-1.2+ / gfdl-1.3+ / isc / public-domain / unicode-dfs-2016 |
| libuuid1 | 2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| libxau6 | 1:1.0.11-1 | libxau | MIT/X11 ※ |
| libxcb-cursor0 | 0.1.5-1 | xcb-util-cursor | MIT/X |
| libxcb-image0 | 0.4.0-2+b2 | xcb-util-image | GPL-2+ / MIT/X11 |
| libxcb-render-util0 | 0.3.10-1 | xcb-util-renderutil | Expat / GPL-2+ |
| libxcb-render0 | 1.17.0-2+b1 | libxcb | MIT/X11 ※ |
| libxcb-shm0 | 1.17.0-2+b1 | libxcb | MIT/X11 ※ |
| libxcb-util1 | 0.4.1-1 | xcb-util | GPL-2+ / MIT |
| libxcb1 | 1.17.0-2+b1 | libxcb | MIT/X11 ※ |
| libxdmcp6 | 1:1.1.5-1 | libxdmcp | MIT/X11 ※ |
| libxtables12 | 1.8.11-2 | iptables | Artistic / GPL-2 / GPL-2+ / custom |
| libxxhash0 | 0.8.3-2 | xxhash | BSD-2-clause / BSD-2-clause or GPL-2+ / GPL-2+ |
| libzstd1 | 1.5.7+dfsg-1 | libzstd | BSD-3-clause / BSD-3-clause or GPL-2 / Expat / GPL-2 / zlib |
| login | 1:4.16.0-2+really2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| login.defs | 1:4.17.4-2 | shadow | BSD-3-clause / GPL-1 / GPL-2+ |
| mawk | 1.3.4.20250131-1 | mawk | CC-BY-3.0 / GPL-2.0-only / X11 |
| mount | 2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| ncurses-base | 6.5+20250216-2 | ncurses | BSD-3-clause / MIT/X11 / X11 |
| ncurses-bin | 6.5+20250216-2 | ncurses | BSD-3-clause / MIT/X11 / X11 |
| openssl | 3.5.7-1~deb13u3 | openssl | Apache-2.0 / Artistic / Artistic or GPL-1+ / GPL-1+ |
| openssl-provider-legacy | 3.5.7-1~deb13u3 | openssl | Apache-2.0 / Artistic / Artistic or GPL-1+ / GPL-1+ |
| passwd | 1:4.17.4-2 | shadow | BSD-3-clause / GPL-1 / GPL-2+ |
| perl-base | 5.40.1-6+deb13u1 | perl | Artistic / Artistic or GPL-1+ / Artistic or GPL-1+ or Artistic-dist / Artistic-2 / Artistic-dist / BSD-3-clause / BSD-3-clause-GENERIC / BSD-3-clause-with-weird-numbering / BSD-4-clause-POWERDOG / BZIP / CC0-1.0 / DONT-CHANGE-THE-GPL / Expat / Expat or GPL-1+ or Artistic / FSFAP / GPL-1+ / GPL-1+ or Artistic / GPL-1+ or Artistic or Artistic-dist / GPL-1+ or Artistic, and BSD-3-clause-GENERIC / GPL-1+ or Artistic, and BSD-4-clause-POWERDOG / GPL-1+ or Artistic, and Expat / GPL-1+ or Artistic, and Unicode / GPL-2+ / GPL-2+ or Artistic / GPL-3+-WITH-BISON-EXCEPTION / LGPL-2.1 / REGCOMP / REGCOMP, and GPL-1+ or Artistic / SDBM-PUBLIC-DOMAIN / TEXT-TABS / Unicode / ZLIB |
| procps | 2:4.0.4-9 | procps | GPL-2.0+ / LGPL-2.0+ / LGPL-2.1+ |
| sed | 4.9-2+deb13u1 | sed | BSD-4-clause-UC / BSL-1 / GFDL-NIV-1.3+ / GPL-3+ / GPL-3+ and ISC / ISC / X11 / pcre |
| sqv | 1.3.0-3+b2 | rust-sequoia-sqv | LGPL-2.0-or-later |
| startpar | 0.66-1 | startpar | GPL-2+ |
| sudo | 1.9.16p2-3+deb13u2 | sudo | BSD-2-Clause / BSD-3-Clause / GPL-2+ / ISC / Zlib / other / public-domain |
| sysv-rc | 3.14-4 | sysvinit | GPL-2.0 / GPL-2.0+ / GPL-3.0 / LGPL-2.1+ |
| sysvinit-utils | 3.14-4 | sysvinit | GPL-2.0 / GPL-2.0+ / GPL-3.0 / LGPL-2.1+ |
| tar | 1.35+dfsg-3.1 | tar | GPL-2+ / GPL-3+ / GPL-3+ with Bison exception / LGPL-2.1+ / LGPL-3+ |
| tmux | 3.5a-3 | tmux | BSD-2-clause / BSD-2-clause or ISC / BSD-2-clause-NetBSD / BSD-3-clause / Expat / FSFUL / FSFULLR / ISC |
| tzdata | 2026f-0+deb13u1 | tzdata | public-domain |
| unzip | 6.0-29+deb13u1 | unzip | Info-ZIP ※ |
| util-linux | 2.41.5-0+deb13u1 | util-linux | BSD-2-clause / BSD-3-clause / BSD-4-clause / BSLA / Expat / GPL-2 / GPL-2+ / GPL-3+ / ISC / LGPL / LGPL-2+ / LGPL-2.1+ / LGPL-3+ / public-domain |
| vim-common | 2:9.1.1230-2+deb13u2 | vim | Apache / Apache or Expat / Artistic-1 / BSD-2-clause / BSD-3-clause / Compaq / EDL-1 / Expat / Expat or GPL-2 / Expat or Vim / GPL-1+ / GPL-1+ or Artistic-1 / GPL-2 / GPL-2+ / GPL-3+ / LGPL-2.1+ / OPL-1+ / UC / Unlicense / Vim / Vim-Regexp / X11 / XPM / public-domain |
| vim-tiny | 2:9.1.1230-2+deb13u2 | vim | Apache / Apache or Expat / Artistic-1 / BSD-2-clause / BSD-3-clause / Compaq / EDL-1 / Expat / Expat or GPL-2 / Expat or Vim / GPL-1+ / GPL-1+ or Artistic-1 / GPL-2 / GPL-2+ / GPL-3+ / LGPL-2.1+ / OPL-1+ / UC / Unlicense / Vim / Vim-Regexp / X11 / XPM / public-domain |
| wget | 1.25.0-2 | wget | GPL-3+ with OpenSSL exception ※ |
| xz-utils | 5.8.1-1+deb13u2 | xz-utils | 0BSD / FSFUL / FSFULLR / GPL-2+ / GPL-3.0-or-later-WITH-Autoconf-exception-macro / LGPL-2.1+ / PD / PD-debian / noderivs / none / permissive-nowarranty |
| zlib1g | 1:1.3.dfsg+really1.3.1-1+deb13u1 | zlib | Zlib |
| zstd | 1.5.7+dfsg-1 | libzstd | BSD-3-clause / BSD-3-clause or GPL-2 / Expat / GPL-2 / zlib |

### ライセンス文

同じフォルダに、このイメージで主に使われているライセンスの全文を置いている（イメージ内の `/usr/share/common-licenses/` から取り出したもの）。

| ファイル | ライセンス |
| --- | --- |
| `LICENSE` | GNU General Public License v2 |
| `GPL-3` | GNU General Public License v3 |
| `LGPL-2.1` | GNU Lesser General Public License v2.1 |
| `LGPL-3` | GNU Lesser General Public License v3 |
| `Apache-2.0` | Apache License 2.0 |
| `MPL-2.0` | Mozilla Public License 2.0 |
| `Artistic` | Artistic License（Perl） |

- 各パッケージの著作権表示とライセンスの全文は、イメージ内の `/usr/share/doc/<パッケージ>/copyright` にある（shell playground で `less /usr/share/doc/bash/copyright` のように読める）。
- ソースコードは Debian のアーカイブから入手できる。この版のものは snapshot.debian.org（2026-11-16 時点の trixie）にある。例: `apt-get source <パッケージ>`、または https://snapshot.debian.org/ と https://sources.debian.org/ 。
- unkernel が重ねる基本システム（`kwbox` など）はイメージではなく `unkernel.wasm` 側に入っている（`vendor/unkernel/`）。

## 使い方

shell playground（`feat/shell_playground.html`）の既定の環境。ブラウザ内で動く Linux（unkernel）の読み取り専用ルートとして使う。
全体はダウンロードせず、URL を渡して必要な部分だけを HTTP の Range リクエストで読む。変更はメモリ上だけに残る。
