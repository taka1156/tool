# unkernel の Alpine Linux イメージ — NOTICE

## 出典

- 素材: unkernel 0.3.0-261208-e33fa0c のリリースに含まれる Alpine Linux 3.24.4 のルートファイルシステム（erofs、aarch64）
  - イメージ名: `alpine-3.24.4-aec4c39d8fbadfdc`
- 配布元: https://github.com/pithings/unkernel/releases/tag/v0.3.0-261208-e33fa0c の `alpine.erofs`
  - SHA-256: `dc82c43f120ba8e0ff9444dc80da489519c8e97fcd9c979b99630e12f297046a`（リリースの `distros.json` の値と一致）
- イメージの作り方（ビルドスクリプト）: https://github.com/pithings/unkernel の `guest/build.sh`
- **無加工でコピー**している。

## 中身とライセンス

Alpine Linux の公式パッケージから作られている。入っているパッケージとライセンス（イメージ内の `/lib/apk/db/installed` より）:

| パッケージ | 版 | ライセンス |
| --- | --- | --- |
| alpine-baselayout / alpine-baselayout-data | 3.7.2-r1 | GPL-2.0-only |
| alpine-keys | 2.6-r0 | MIT |
| alpine-release | 3.24.4-r0 | MIT |
| apk-tools / libapk | 3.0.9-r0 | GPL-2.0-only |
| busybox / busybox-binsh / ssl_client | 1.37.0-r31 | GPL-2.0-only |
| ca-certificates-bundle | 20261020-r0 | MPL-2.0 AND MIT |
| doas | 6.8.2-r8 | ISC |
| doas-sudo-shim | 0.2.0-r0 | ISC |
| libcrypto3 / libssl3 | 3.5.9-r0 | Apache-2.0 |
| musl | 1.2.6-r3 | MIT |
| musl-utils | 1.2.6-r3 | MIT AND BSD-2-Clause AND GPL-2.0-or-later |
| scanelf | 1.3.9-r1 | GPL-2.0-only |
| zlib | 1.3.2-r1 | Zlib |

- GPL-2.0 の全文は同じフォルダの `LICENSE`。
- 各パッケージのソースは Alpine Linux の aports（https://gitlab.alpinelinux.org/alpine/aports 、v3.24 ブランチ）と、各パッケージの配布元から入手できる。
- unkernel が重ねる基本システム（ash の設定・`kwbox` など）はイメージではなく `unkernel.wasm` 側に入っている（`vendor/unkernel/`）。

## 使い方

shell playground（`feat/shell_playground.html`）が読み込み、ブラウザ内で動く Linux（unkernel）の読み取り専用ルートとして使う。変更はメモリ上だけに残る。
