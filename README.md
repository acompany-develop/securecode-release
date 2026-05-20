> [!NOTE]
> このリポジトリは公開準備中です。Phase 1 のバイナリ配布開始までは private のまま整備されます。

# SecureCode

機密ソースコードを漏洩させずに AI コーディング支援を実現する、Acompany のセキュアなコーディングエージェントです。

[![SecureCode demo](https://img.youtube.com/vi/QCwp4IbuP2I/maxresdefault.jpg)](https://youtu.be/QCwp4IbuP2I?si=Qx4Za7sfdluWB0Ca)

[製品サイト](https://www.acompany.tech/) | [お問い合わせ](https://www.acompany.tech/contact) | [English](./README.en.md)

## 概要

SecureCode は、機密ソースコードを Confidential Computing 環境に送信し、秘匿化された実行領域で LLM 推論を行うことで、インフラ事業者やモデル提供者を含む第三者から処理中データを見えなくしたまま AI コーディング支援を提供します。

企業の機密コードを扱う開発組織でも、既存のターミナル中心のワークフローを崩さずに、コード生成、レビュー、リファクタリング、バグ修正、テスト生成を進められることを狙っています。

## 主な特長

- **機密コードの保護**: Trusted Execution Environment 上で推論を実行し、ソースコードの入出力と LLM 処理を保護
- **開発フローとの親和性**: ターミナル中心の操作性を維持しながら、日常的な実装作業にそのまま組み込み可能
- **監査対応**: AI 利用ログを記録・可視化し、誰がいつどのコードベースで AI を使ったかを追跡
- **利用モデル**: GPT-OSS、Qwen3.5、Qwen3-Coder-Next などのオープンウェイト LLM を利用可能

## インストール

### macOS / Linux

<!-- TODO: 公開時に install スクリプトの URL を確定 -->
```bash
curl -fsSL https://raw.githubusercontent.com/acompany-develop/securecode-release/main/scripts/install.sh | sh
```

インストール後、`securecode` コマンドが PATH に通ります。

### Windows

<!-- TODO: 公開時に Windows 配布形式を確定。Releases から zip ダウンロード or scoop bucket 等 -->
[Releases](https://github.com/acompany-develop/securecode-release/releases) から最新版の Windows 用バイナリをダウンロードしてください。

### 動作要件

- macOS 12+ (arm64 / x64)
- Linux glibc 2.28+ または musl (arm64 / x64)
- Windows 10+ (arm64 / x64)

## クイックスタート

### 1. API キーを設定

SecureCode の利用には Acompany が発行する API キーが必要です。[お問い合わせフォーム](https://www.acompany.tech/contact)からご連絡ください。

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

- **お問い合わせ・契約相談**: https://www.acompany.tech/contact
- **バグ報告 / 機能要望**: 本リポジトリの [Issues](https://github.com/acompany-develop/securecode-release/issues)

## ライセンス

- 本ソフトウェアは proprietary なバイナリとして配布されます。利用規約は各リリースアーカイブに同梱されています
- 同梱する third-party 依存のライセンスは各リリースに同梱される `THIRD-PARTY-LICENSES.txt` を参照してください
- SecureCode は [opencode](https://github.com/sst/opencode) (MIT) を基盤とした fork です。upstream の著作権・ライセンス情報は `THIRD-PARTY-LICENSES.txt` に含まれています

## 関連リンク

- 製品サイト: https://www.acompany.tech/
- プレスリリース: https://prtimes.jp/main/html/rd/p/000000128.000046917.html
- デモ動画: https://youtu.be/QCwp4IbuP2I

---

Copyright © 2026 Acompany Inc. All rights reserved.
