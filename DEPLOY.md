# DEPLOY.md — デプロイ手順(GitHub 自動デプロイ運用)

役割分担: **実装・検証 = Codex / Claude Code（利用環境に応じて選択）**、**デプロイ = GitHub 連携の自動ビルド(Workers Builds)**。
背景・方針は `CLAUDE.md` の「デプロイ(運用ルール)」を参照。

## 初回セットアップ(完了済み・2026-07)

1. ✅ GitHubに `takaaki0220-cmd/green-home` リポジトリを作成しpush
2. ✅ Cloudflare Workers & Pages で `green-home` にGitHub連携(Build command `exit 0` / 出力先 `public`)
3. ✅ カスタムドメイン `greenhome-kuwana.com` をCloudflare Registrarで取得し、Worker の「ドメイン」タブから追加

## カスタムドメインを追加する手順(参考・別ドメイン追加時など)

1. [dash.cloudflare.com](https://dash.cloudflare.com) → `tkak2-studio` アカウント → 「Workers & Pages」→ `green-home`
2. 上部タブ「ドメイン」→ 右上の「+ ドメインを追加」
3. ドメイン名を入力して追加(SSL証明書は数分で自動発行)

## 全体フロー

```
コーディング → commit → push(claude/<topic> ブランチ)
        ↓ 自動: プレビュー版のみ作成(本番は変わらない)
動作確認 OK → main へ反映
        ↓ 自動: 2〜3分でビルド → 本番デプロイ
https://greenhome-kuwana.com (正式URL)
https://green-home.tkak2-studio.workers.dev (workers.dev URL、引き続き有効)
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
