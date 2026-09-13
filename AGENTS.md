# AGENTS.md

このリポジトリのガイドは `CLAUDE.md` にある。作業内容に適用される章を確認すること。公開・反映に関わる場合だけDEPLOY.mdも読む。

- `CLAUDE.md` — 目的・構成・デプロイ運用・未解決事項(プロジェクト全般)
- `DEPLOY.md` — Cloudflare連携・デプロイ手順

特に重要:

- 秘匿情報・環境変数は一切ない静的サイト。
- デプロイは `git push origin main` だけ(Workers Builds が自動ビルド＆配信、2〜3分で反映)。
