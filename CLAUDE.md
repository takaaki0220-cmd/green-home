# CLAUDE.md — green-home 開発ガイド

住宅型有料老人ホーム「グリーンホーム」（三重県桑名市、運営: 有限会社タウンボイス）のコーポレートサイト。Claude Design（claude.ai/design）の同名プロジェクトから取り込んだ静的HTMLサイト。バックエンドなし・秘匿情報なし・完全静的サイト。

## 構成 / 技術スタック

- **UI**: `public/index.html`（トップページ）・`public/privacy.html`（プライバシーポリシー）。バニラHTML/CSS、ビルド不要
- **画像**: `public/assets/photos/`
- **ホスティング**: Cloudflare Workers（Static Assets として `public/` を配信。Pages ではない）
  - 公開URL: `https://green-home.tkak2-studio.workers.dev`（Cloudflare連携後に確定）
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

## 既知の未解決事項

- **写真4枚が未取り込み**: `dining.jpeg` / `exterior-front.jpeg` / `exterior-side.jpeg` / `sign-streetview.jpeg` は元ファイルが256KiBを超えており、MCP経由では壊れたファイルしか取得できなかったため未配置。`index.html` 側は該当 `<img>` タグを残してあるので、画像を用意し次第 `public/assets/photos/` に同名で置けば表示される。入手方法は元写真（iPhone撮影、Exifあり）を持っている人から直接もらうか、Claude Designのプロジェクト画面からブラウザで個別にダウンロードする。
- 取得済みの `corridor.jpeg`・`room.jpeg` は256KiB未満だったため正常。

## デプロイ（運用ルール）

- **main へ push すると Cloudflare Workers Builds が自動ビルド＆本番反映（2〜3分）**
- `claude/<topic>` ブランチへの push はプレビューのみ。本番は変わらない
- 初回のCloudflare連携手順・緊急時の手動デプロイは `DEPLOY.md` を参照

## 注意点

- このプロジェクトはビルド変数・秘匿情報・環境変数が一切ない。どのセッション・環境からでも正しくビルドできる。
- Cloudflareダッシュボードのビルド設定: Build command `exit 0` / Build output directory `public`（ビルド不要な静的サイトのため）。

## 共通ルール(webセッションを含む全セッションが従う)

- 調査・確認の依頼では修正せず、調査結果の報告のみ。修正は指示があってから。
- 変更は最小限。指示範囲外のリファクタリング・整形はしない。
- push は本番反映につながる操作として扱う。実行前に「差分レビュー → 秘密情報チェック → ビルド確認」を行い、結果を見せて OK をもらってから push する。
- 秘密情報(APIキー・トークン・.envの中身)を表示・保存しない。
- 作業終了時はリポジトリ直下の HANDOFF.md に引き継ぎを書く(やったこと / いまの状態 / 次の一歩 / 動作確認方法)。
- ローカル(Mac)のセッションでは ~/.agents/skills/ の共通スキルにも従う。
