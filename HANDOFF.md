# HANDOFF — Green Home

## 今回の作業

- 検索表示を意識した `title` / `description` / robots meta を更新
- `LocalBusiness` の構造化データをトップページへ追加
- SNS共有用のOGPメタ情報を追加
- 住所の郵便番号を `511-0821` に統一（日本郵便の「桑名市矢田」表記に合わせた）
- `sitemap.xml` に更新日を追加

## 現在の状態

- 作業対象: `/Users/takaaki/Development/green-home`
- 本番URL: https://greenhome-kuwana.com/
- 本番反映: 完了（commit `2b820a9`、Workers Builds反映済み）
- Googleビジネスプロフィール: 電話認証待ち
- Search Console: 所有権確認・サイトマップ送信の状態は未確認
- 公開URLのSEO情報: title / canonical / robots / LocalBusiness JSON-LD / sitemap / 主要画像を本番で確認済み

## 次の一歩

1. Search ConsoleでトップページのURL検査・インデックス登録リクエスト
2. `https://greenhome-kuwana.com/sitemap.xml` の送信状態を確認
3. Googleビジネスプロフィールの電話認証を完了
4. 施設写真・説明文・口コミをプロフィールへ追加

## 動作確認

- JSON-LD / sitemap.xml / robots.txt の構文検証
- Playwrightでトップページのtitle、canonical、構造化データ、主要画像を確認
- 本番URLで同じ項目とHTTPステータスを確認
