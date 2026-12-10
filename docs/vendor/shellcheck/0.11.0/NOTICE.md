# ShellCheck — NOTICE

## 出典

- 素材: ShellCheck v0.11.0 の公式ビルド済みバイナリ（Linux aarch64、静的リンク）
- 著作者: Vidar Holen and contributors
- 配布元: https://github.com/koalaman/shellcheck/releases/tag/v0.11.0
  - 取得したファイル: `shellcheck-v0.11.0.linux.aarch64.tar.xz`（SHA-256: `12b331c1d2db6b9eb13cfca64306b1b157a86eb69db83023e261eaa7e7c14588`）
- ライセンス: GNU General Public License v3.0（GPL-3.0）。全文は同じフォルダの `LICENSE.txt`、配布物の説明は `README.txt`
- ソースコード: https://github.com/koalaman/shellcheck/tree/v0.11.0

## 改変について

- 実行ファイル `shellcheck`（55 MB）を、配信サイズを減らすため **gzip で圧縮しただけ**で、中身は変えていない。
  - 圧縮前の SHA-256: `127f13925eadd52c341bca0ebaf9ab0dbd78c6468f30a8f262a528bf8de47546`
- shell playground（`feat/shell_playground.html`）がブラウザで展開し、ブラウザ内で動く Linux（unkernel）の中で実行する。
