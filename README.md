# Railway Photo Archive

個人運営の鉄道写真アーカイブ。GitHub Pagesでの公開を想定した静的サイトです。

## 技術構成

- HTML / CSS / JavaScript
- JSONによる写真・更新情報管理
- GitHub Pages
- GitHub Actionsによる自動デプロイ

## ディレクトリ

```text
.
├── index.html
├── assets/
│   ├── css/style.css
│   └── js/main.js
├── data/
│   ├── photos.json
│   └── updates.json
└── .github/workflows/deploy.yml
```

## 写真を追加する

`data/photos.json` に写真情報を追加します。

```json
[
  {
    "id": "20250726-001",
    "title": "EF210-15",
    "image": "image/2025/ef210-15.webp",
    "thumbnail": "image/2025/ef210-15-thumb.webp",
    "date": "2025-07-26",
    "country": "Japan",
    "company": "JR Freight",
    "series": "EF210",
    "vehicle": "EF210-15",
    "location": "南草津駅",
    "line": "東海道本線",
    "train_number": "1066レ",
    "description": ""
  }
]
```

画像ファイルは、JSON内の `image` / `thumbnail` に指定したパスに配置してください。
現段階では画像のアップロード画面や自動変換機能はまだ実装していません。

## ローカルでの確認

`index.html` を直接開くと、ブラウザの制限によりJSONの読み込みが動作しない場合があります。
GitHub Pagesへ公開するか、ローカルHTTPサーバー経由で確認してください。

## GitHub Pagesで公開する

1. 新規GitHubリポジトリを作成する（例：`railway-photo-archive`）。
2. このフォルダ内のファイルをリポジトリ直下に配置する。
3. GitHubの Settings → Pages を開く。
4. Build and deployment の Source を GitHub Actions にする。
5. `main` ブランチへ push するとデプロイされます。

## 現時点の実装範囲

- レスポンシブ対応トップページ
- モバイル用ナビゲーション
- JSONから最新写真を表示
- JSONから更新情報を表示
- トップページ上の簡易キーワード検索

車両・編成・事業者・撮影地の個別ページ生成、管理画面、画像変換、詳細検索は次の開発段階で実装します。
