# CLAUDE.md — green-home 開発ガイド

住宅型有料老人ホーム「グリーンホーム」（三重県桑名市、運営: 有限会社タウンボイス）のコーポレートサイト。Claude Design（claude.ai/design）の同名プロジェクトから取り込んだ静的HTMLサイト。バックエンドなし・秘匿情報なし・完全静的サイト。

## 構成 / 技術スタック

- **UI**: `public/index.html`（トップページ）・`public/privacy.html`（プライバシーポリシー）。バニラHTML/CSS、ビルド不要
- **画像**: `public/assets/photos/`
- **ホスティング**: Cloudflare Workers（Static Assets として `public/` を配信。Pages ではない）
  - 正式URL: `https://greenhome-kuwana.com`（カスタムドメイン、Cloudflare Registrarで取得・接続済み）
  - workers.dev URL: `https://green-home.tkak2-studio.workers.dev`（引き続き有効、外部への案内は正式URLを使う）
- **Cloudflare アカウント**: `tkak2-studio` / **GitHub**: `takaaki0220-cmd/green-home`

## 主要ファイル

| ファイル | 役割 |
|---|---|
| `public/index.html` | トップページ本体（特徴・サービス・料金・会社概要・お問い合わせ導線） |
| `public/privacy.html` | プライバシーポリシー |
| `public/assets/photos/*.jpeg` | 施設写真 |
| `wrangler.jsonc` | Workers名・互換日・Assets配信設定（`assets.directory: ./public`） |

## 元データ（Claude Design プロジェクト）

- プロジェクトURL: `https://claude.ai/design/p/019dddbf-4a21-7e2b-9ce4-20ef63d127d2`
- `index-a.html` / `index-b.html` / `compare.html` / `color-compare.html` / `design-canvas.jsx` は比較検討用の下書きで、公開サイトには含めていない。
- 取り込みは claude_design MCP（`DesignSync` ツール）経由。`get_file` は1ファイルあたり256KiBの上限があるため、それを超える画像は取り込み時に途中で切れて壊れる。

## 写真について

- 6枚とも配置済み(`corridor` / `room` はClaude Designから直接取得。`dining` / `exterior-front` / `exterior-side` / `sign-streetview` はMCPの256KiB上限で壊れたため、たかあきさんから提供されたiPhone撮影の原本をPillowでリサイズ(最大幅1600px・quality82)して配置)。

## デプロイ（運用ルール）

- **main へ push すると Cloudflare Workers Builds が自動ビルド＆本番反映（2〜3分）**
- `claude/<topic>` ブランチへの push はプレビューのみ。本番は変わらない
- 初回のCloudflare連携手順・緊急時の手動デプロイは `DEPLOY.md` を参照

## 注意点

- このプロジェクトはビルド変数・秘匿情報・環境変数が一切ない。どのセッション・環境からでも正しくビルドできる。
- Cloudflareダッシュボードのビルド設定: Build command `exit 0` / Build output directory `public`（ビルド不要な静的サイトのため）。

## 共通ルール（webセッションを含む全セッションが従う）
- 調査・確認・レビュー・提案だけの依頼では、対象ファイルを変更せず、commit・push・デプロイもしない。証拠と未確認事項を報告する。
- 実装・文書更新では、依頼範囲の変更と変更に見合う検証を行う。今回の変更が原因の失敗を修正して関連チェックを再実行し、根拠なく検証範囲を広げない。
- 公開やpushは、このファイルのプロジェクト固有の運用と `DEPLOY.md` に従う。文書・ルールだけの変更は自動デプロイの対象にしない。
- 秘密情報（APIキー・トークン・パスワード・`.env` の中身）を表示・保存しない。見つけたら値を出さず場所だけ報告する。
- 実装・文書更新の完了時、または明示的な引き継ぎ依頼時に、必要な変更があれば HANDOFF.md を更新する。調査・確認・レビューだけでは更新しない。
- 共通Skillは `~/.agents/skills/` の正本に従う。使うのはタスクが発火条件を満たすSkillだけとする。
