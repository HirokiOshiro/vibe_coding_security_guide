<!-- markdownlint-configure-file {"MD024": {"siblings_only": true}} -->

# Changelog

このファイルはこのプロジェクトの主要な変更履歴を記録します。

運用方針:

- 形式は Keep a Changelog を参考
- バージョンは `v0.x.y` で管理
- 変更区分は `Added / Changed / Fixed / Removed` を基本とする

## [v0.2.0] - 2026-12-13

### Changed

- ガイド名称を「Vibe Coding Security Guide」から「Agentic Coding Security Guide」へ変更（公開URL・リポジトリ名は維持）
- 本文・メタ情報・Deep Diveプロンプト・用語コピー用プロンプトを「エージェンティック・コーディング」（AIエージェントが計画・実装・テストを担う開発）前提の記述へ更新
- 関連ガイドの表示名を「Agentic Coding Preflight Guide」に更新（URLは変更なし）
- SECTION 01: OWASP Top 10 の参照を2025年版に更新し、A01〜A10 との対応を追加。OWASP Top 10 for LLM Applications 2025 の表をID付きで整理
- SECTION 01: AI生成コードに関する統計を一次情報で確認できたもの（NYU、Veracode 2025、CodeRabbit 2025）に差し替え、出典と条件を明記
- SECTION 01・05: AIコーディングツールの脆弱性（CVE-2025-54135 / 54136 / 59536）の説明を CVE レコードの記載内容に合わせて修正
- SECTION 02: 漏洩時の対処を「まず無効化・再発行、履歴の書き換えは必要な場合に `git filter-repo`」の順に修正（GitHub Docs・Git 公式ドキュメントに準拠）
- SECTION 03: 学習利用設定の名称を ChatGPT・GitHub Copilot の現在の表記に更新
- SECTION 04: パッケージ幻覚の調査結果を論文の数値（576,000件、商用5.2%以上・OSS 21.7%）に修正
- SECTION 05: SQLite 参考実装 MCP サーバー、Cursor の MCP 再承認問題の記述を、アーカイブ済み・修正済みという現状に合わせて修正
- SECTION 06: Claude Code の設定ファイル（`.claude/settings.json` を追加）と評価順序の説明を公式ドキュメントに合わせて修正
- SECTION 06: settings.json のサンプルを有効な JSON に修正（コメントを削除し、説明は表に移動）。パッケージ追加・`git push` を `ask` に移し、`gh` コマンドや `sed` などの包括的な allow を削除
- SECTION 06: gitleaks のコマンドを `gitleaks git` / `gitleaks dir` に更新（`detect` は v8.19.0 で非推奨）
- チェックリストを A〜D の4区分に再編（「C. エージェント作業中」を追加し、デプロイ前を D に）
- `404.html` のタイトル、`sitemap.xml` の lastmod、README を更新

### Added

- 名称変更の経緯と、バイブコーディング／エージェンティック・コーディングの違いの説明
- 「守るべき対象は2つ（作ったアプリ／作業するエージェント自身）」という全体の見取り図
- SECTION 01: 3つの OWASP リストの使い分け、OWASP Top 10 for Agentic Applications 2026（ASI01〜06, 09）と本ガイドの対策箇所の対応表
- SECTION 02: 「AIエージェントとシークレット」（読み取り制限、本番認証情報の分離、GitHub のユーザー向けプッシュ保護）
- SECTION 03: エージェントが作業中に読んだファイルも AI に送られる点
- SECTION 04: エージェントによる自動インストールのリスク、AIツール利用者を狙う偽パッケージの事例（2025年5月）
- SECTION 05: 攻撃の入口としてのルールファイル（Rules File Backdoor）、信頼確認前のコード実行、設定ファイル変更の差分確認
- SECTION 06: 最小権限の原則、`ask` を含む設定例と各行の理由、Claude Code の Bash サンドボックスと「deny ルール・サンドボックスはセキュリティ境界ではない」という公式の注意、managed-settings.json の配置場所
- SECTION 07: 「エージェントの変更は差分で見る」、設定・権限の確認項目、OWASP A10:2025 との対応
- 用語索引「エージェンティック・コーディング」分類
- 参照元に OWASP Top 10:2025、OWASP Top 10 for Agentic Applications 2026、Claude Code 公式ドキュメント、GitHub Docs、AGENTS.md を追加

### Removed

- 一次情報で確認できなかった記述（「45〜56%」「Veracode 2024年調査の36%」「SQLインジェクション発生率2.74倍」、出典のない被害事例、出典のない漏洩事例（RAG導入企業）、「push後数秒以内にスキャンされる」）

### Fixed

- `<p>` で囲まれていなかった本文段落を修正
- OWASP LLM Top 10 の表で、2023年版の名称「Overreliance」を2025年版の番号に混在させていた問題を修正（LLM09 Misinformation に整理）
- 「スロップスクワッティングの実例」として紹介していた `sw-cur` 等のパッケージを、実際の手口（偽ユーティリティを装ったマルウェア）に合わせて再分類
- 「AI事業者ガイドライン」の発行元を IPA から総務省・経済産業省に修正し、第1.2版に更新

## [v0.1.0] - 2026-03-05

### Added

- INTRODUCTION: なぜセキュリティを学ぶ必要があるか
- SECTION 01: AIが生成するコードのリスクを知る
- SECTION 02: シークレット管理の基本
- SECTION 03: AIに送ってはいけない情報
- SECTION 04: サプライチェーンを守る
- SECTION 05: MCPサーバーのセキュリティ
- SECTION 06: 開発環境のセキュリティ設定
- SECTION 07: AIが生成したコードのレビュー方法
- セキュリティチェックリスト（開発開始前 / コード生成時 / デプロイ前）
- 用語索引（AIセキュリティ / Webセキュリティ / インフラ・環境 / サプライチェーン）
- 各セクションにAI Deep Diveプロンプト付き
- GitHub Pages公開用メタ情報・補助ファイル（404.html, robots.txt, sitemap.xml）
