![Banner](./.github/banner.svg)

# ⛩️ 分散おみくじAPI - `jinjya-api`

## 概要

このプロジェクトは、**複数の神社（管理者）がおみくじを分散管理**できるAPIです。
ユーザーは `/api/draw` でおみくじを生成し、`/api/submit` で結果を投稿します。投稿されたデータは一時的にCloudflare KVに保存され、1時間ごとにバッチ処理で各神社のGoogle Apps Script（GAS）へ送信されます。

**神社側（スプレッドシート提供者）とユーザー側の役割が分かれています。**

---

## 📖 詳細ドキュメント / Full documentation

この README は要約版です。詳細仕様・履歴・実験記録などの全文は [docs/README-full.md](docs/README-full.md) に移動しました。

- [概要](docs/README-full.md#概要)
- [🧙‍♂️ 神社を建てたい人向け（管理者）](docs/README-full.md#-神社を建てたい人向け管理者)
- [👤 一般ユーザー（参拝者）](docs/README-full.md#-一般ユーザー参拝者)
- [🧾 API一覧](docs/README-full.md#-api一覧)
- [🗃️ データ構造テンプレ](docs/README-full.md#-データ構造テンプレ)
- [🛡️ 安全設計・データ検証](docs/README-full.md#-安全設計データ検証)
- [💡 今後のアイデア（予定）](docs/README-full.md#-今後のアイデア予定)
- [🛠️ 開発・デプロイ](docs/README-full.md#-開発デプロイ)
- [📮 運営](docs/README-full.md#-運営)

---

**Sponsor:** If this project is useful to you, consider [sponsoring @eightman999](https://github.com/sponsors/eightman999).
