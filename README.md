# Agentic Coding Security Guide

AIエージェントに開発を任せる時代（エージェンティック・コーディング）のセキュリティと環境設定を、非エンジニア向けに整理した単一ページガイドです。

> v0.2.0 で旧称「Vibe Coding Security Guide」から改称しました。公開URLとリポジトリ名は、既存リンクを保つため変更していません（GitHub Pages の Project Pages はリポジトリ名変更時にURLが転送されないため）。

## 公開先

- GitHub Pages（Project Pages）で公開
- 公開URL: https://hirokioshiro.github.io/vibe_coding_security_guide/

## 関連ガイド

- [Agentic Coding Preflight Guide](https://hirokioshiro.github.io/vibe_coding_preflight_guide/) — コードを書く前に考えるべきこと（要件定義・設計・品質、エージェントとの協働）

## リポジトリ構成

- `index.html` : 本体（HTML）
- `assets/css/styles.css` : ページスタイル
- `assets/js/main.js` : 画面インタラクション（チェックリスト、コピー、目次ハイライト）
- `404.html` : GitHub Pages用404ページ
- `robots.txt` : クローラー向け設定
- `sitemap.xml` : 検索エンジン向けサイトマップ
- `CHANGELOG.md` : バージョン履歴
- `README.md` : 運用方針・更新手順



## 更新フロー（推奨）

1. 本文を更新
2. フッターの「バージョン」「最終更新日」を更新
3. `CHANGELOG.md` に変更内容を追記
4. ブラウザで最低限の動作確認（下記チェックリスト）
5. コミットメッセージに変更種別を含める（例: `docs:`, `a11y:`, `meta:`）

## 公開前/更新時チェックリスト

- [ ] レイアウト崩れがない（PC/スマホ幅）
- [ ] キーボード操作（Tab, Enter, Space）が機能する
- [ ] コピー操作が機能する
- [ ] 外部リンクに誤りがない
- [ ] OWASP等の外部基準が改訂されていないか（年版の表記と本文の対応）
- [ ] 本文で紹介しているツールの設定名・ファイル名が公式ドキュメントと一致しているか
- [ ] 本文の設定サンプル（JSON）がそのまま有効な形式になっているか
- [ ] フッターのバージョンと `CHANGELOG.md` の最新バージョンが一致する

## バージョニング方針

- 当面は `v0.x.y` で運用
- 目安
  - `x`（minor）: 章追加や構成変更など、内容の拡張
  - `y`（patch）: 誤字修正、リンク修正、軽微なUI/文言修正

## バージョン履歴

| 日付 | バージョン | 区分 | 概要 |
|---|---|---|---|
| 2026-03-05 | v0.1.0 | 初回リリース | 7セクション、チェックリスト、用語索引 |
| 2026-12-13 | v0.2.0 | 内容更新 | Agentic Codingへの改称、OWASP Top 10:2025 / Agentic Applications 2026への対応、エージェント前提の内容更新 |

詳細は `CHANGELOG.md` を参照してください。

## 参照元

- OWASP Top 10:2025
- OWASP Top 10 for Agentic Applications 2026
- OWASP Top 10 for LLM Applications 2025
- IPA「安全なウェブサイトの作り方」
- 総務省・経済産業省「AI事業者ガイドライン（第1.2版）」
- NIST AI Risk Management Framework
- 徳丸浩「体系的に学ぶ 安全なWebアプリケーションの作り方 第2版 脆弱性が生まれる原理と対策の実践」
- Claude Code 公式ドキュメント（Permissions / Sandboxing）
- GitHub Docs「リポジトリからの機密データの削除」
- AGENTS.md
