# AGENTS.md

このリポジトリのガイドは `CLAUDE.md` にある。作業前に必ず読むこと。

- `CLAUDE.md` — 目的・構成・デプロイ運用・未解決事項(プロジェクト全般)
- `DEPLOY.md` — Cloudflare連携・デプロイ手順

特に重要:

- 秘匿情報・環境変数は一切ない静的サイト。
- デプロイは `git push origin main` だけ(Workers Builds が自動ビルド＆配信、2〜3分で反映)。
- 写真4枚が未取り込み(`CLAUDE.md` の「既知の未解決事項」参照)。
