# SecureCode

機密ソースコードを漏洩させずに AI コーディング支援を実現する、Acompany のセキュアなコーディングエージェントです。

[![SecureCode demo](https://img.youtube.com/vi/QCwp4IbuP2I/maxresdefault.jpg)](https://youtu.be/QCwp4IbuP2I?si=Qx4Za7sfdluWB0Ca)

## 概要

SecureCode は、機密ソースコードを Confidential Computing 環境に送信し、秘匿化された実行領域で LLM 推論を行うことで、インフラ事業者やモデル提供者を含む第三者から処理中データを見えなくしたまま AI コーディング支援を提供します。

企業の機密コードを扱う開発組織でも、既存のターミナル中心のワークフローを崩さずに、コード生成、レビュー、リファクタリング、バグ修正、テスト生成を進められることを狙っています。

## 主な特長

- **機密コードの保護**: Trusted Execution Environment 上で推論を実行し、ソースコードの入出力と LLM 処理を保護
- **開発フローとの親和性**: ターミナル中心の操作性を維持しながら、日常的な実装作業にそのまま組み込み可能
- **監査対応**: AI 利用ログを記録・可視化し、誰がいつどのコードベースで AI を使ったかを追跡
- **利用モデル**: GPT-OSS、Qwen3.5、Qwen3-Coder-Next などのオープンウェイト LLM を利用可能

## インストール

> SecureCode のダウンロード・インストール・実行は、[利用規約 (TERMS.md)](./TERMS.md) への同意が前提となります。インストーラおよびバイナリ初回起動時に同意を確認します。CI など非対話環境では、環境変数 `SECURECODE_ACCEPT_TERMS=1` を設定することで同意済みとして処理を継続できます。

### macOS / Linux

```bash
curl -fsSL https://github.com/acompany-develop/securecode-release/releases/latest/download/install | bash
```

インストール後、`securecode` コマンドが `~/.local/bin/securecode` に配置され、PATH に通ります（既に通っていない場合は shell rc に自動追記されます）。

### Windows

[Releases](https://github.com/acompany-develop/securecode-release/releases) から最新版の `securecode-windows-x64.zip`（または `-arm64`）をダウンロードし、任意の場所に展開して PATH を通してください。

### 動作要件

- macOS 12+ (arm64 / x64)
- Linux glibc 2.28+ または musl (arm64 / x64)
- Windows 10+ (arm64 / x64)

## クイックスタート

### 1. API キーを設定

SecureCode の利用には Acompany が発行する API キーが必要です。

```bash
export SECURECODE_API_KEY=<your-api-key>
```

### 2. プロジェクトディレクトリで起動

```bash
cd /path/to/your/project
securecode
```

TUI が立ち上がり、対話的なコーディング支援セッションを開始できます。

<!-- TODO: 公開時にスクリーンショットを追加 -->

## サポート

- **サポート窓口**: https://www.acompany.tech/contact
- **バグ報告 / 機能要望**: 本リポジトリの [Issues](https://github.com/acompany-develop/securecode-release/issues)

## ライセンス・利用規約

- **SecureCode 本体**: Acompany の proprietary product です。利用条件は [TERMS.md](./TERMS.md) に定めています。個人による試用・学習・評価および法人による評価利用は無償で許諾していますが、**法人による業務利用 (社内開発業務を含む) を行う場合は、別途当社との利用契約が必要です**。お問い合わせ: https://www.acompany.tech/contact
- **upstream**: SecureCode は [opencode](https://github.com/sst/opencode) (MIT License) を基盤とした fork です。リリースアーカイブには upstream の MIT `LICENSE` および集約された `THIRD-PARTY-LICENSES.txt` が同梱されています。第三者ソフトウェアの利用については、これらに記載された各ライセンス条件が適用されます。
- **同意取得**: 本ソフトウェアをダウンロード、インストール、または実行することにより、利用者は [TERMS.md](./TERMS.md) に同意したものとみなされます。

## 関連リンク

- プレスリリース: https://prtimes.jp/main/html/rd/p/000000128.000046917.html
- デモ動画: https://youtu.be/QCwp4IbuP2I

---

Copyright © 2026 Acompany Co., Ltd. All rights reserved.
