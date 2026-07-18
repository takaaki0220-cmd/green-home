# DEPLOY.md — デプロイ手順(GitHub 自動デプロイ運用)

役割分担: **コーディング = Claude Code(web/ローカル)**、**デプロイ = GitHub 連携の自動ビルド(Workers Builds)**。
背景・方針は `CLAUDE.md` の「デプロイ(運用ルール)」を参照。

## 初回セットアップ(まだ実施前)

1. GitHubに `takaaki0220-cmd/green-home` リポジトリを作成し、このプロジェクトをpush
2. [dash.cloudflare.com](https://dash.cloudflare.com) → `tkak2-studio` アカウント → 左サイドバー「Workers & Pages」→「Create application」→「Import a repository」の「Get started」
3. GitHubアカウント未接続なら「+ Add account」→「Install & Authorize」→ GitHub側で「Only select repositories」を選び `green-home` のみ許可
4. リポジトリ `green-home` を選択
5. Build設定: **Build command** = `exit 0` / **Build output directory** = `public`
6. 「Save and Deploy」

## 全体フロー(セットアップ後)

```
コーディング → commit → push(claude/<topic> ブランチ)
        ↓ 自動: プレビュー版のみ作成(本番は変わらない)
動作確認 OK → main へ反映
        ↓ 自動: 2〜3分でビルド → 本番デプロイ
https://green-home.tkak2-studio.workers.dev
```

- 本番が変わるのは **main に push したときだけ**。
- ビルド変数・秘匿情報はないため、どのセッションからでも自動ビルドは正しい成果物を作る。

## main への反映(ローカルから)

```bash
git fetch origin && git push origin <作業ブランチ>:main
```

## ビルド結果の確認

- [dash.cloudflare.com](https://dash.cloudflare.com) → Workers & Pages → green-home → デプロイ履歴
- または `npx wrangler deployments list` の末尾に新しいバージョンが出る

## 手動デプロイ(緊急用・通常は使わない)

1. `CLOUDFLARE_API_TOKEN` がシェルに設定済みであること(`npx wrangler whoami` で `tkak2-studio` が出ればOK)
2. `npm run deploy`
