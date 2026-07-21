# SNS Quick Launcher

複数のSNSアカウントをワンクリックで開けるPWA（プログレッシブウェブアプリ）。

## 🎯 特徴

- **グループ化機能** — アカウントを「プライベート」「ビジネス」など複数グループで整理
- **ワンクリック起動** — ブラウザを開かずにワンクリックでSNSにアクセス
- **オフライン対応** — インターネット接続がなくても オフライン表示可能（Service Worker対応）
- **デバイス横断** — PC、スマートフォン、タブレットで全て利用可能
- **ホーム画面追加対応** — iPhoneやAndroidのホーム画面に追加可能
- **データ永続化** — ブラウザのLocalStorageにデータを安全に保存

## 📱 対応プラットフォーム

- Threads
- X (Twitter)
- Substack
- Instagram
- TikTok
- YouTube
- Bluesky
- note

## 🚀 使用方法

### オンライン版（推奨）

GitHub Pages で公開されているため、以下のURLから直接アクセス可能：

```
https://dorago-04.github.io/01/
```

または、Claude Artifact 版：

```
https://claude.ai/code/artifact/0e791b12-a46e-49ff-9537-b384ce037ccb
```

### ローカルで実行

1. リポジトリをクローン
```bash
git clone https://github.com/dorago-04/01.git
cd 01
```

2. ローカルサーバーで起動
```bash
# Python 3
python3 -m http.server 8080

# または Node.js
npx http-server -p 8080
```

3. ブラウザで開く
```
http://localhost:8080/sns-launcher/
```

## 💾 データ管理

### アカウント情報の保存

すべてのアカウント情報は**ブラウザ内の LocalStorage** に保存されます。
- 同じブラウザでは、次回アクセス時に自動的に復元
- ブラウザのキャッシュ削除時に失われる可能性あり

### データのバックアップ

編集画面からグループ・アカウント情報をエクスポート（予定）

## 🛠️ 技術スタック

- **HTML5** — マークアップ
- **CSS3** — スタイリング（グラデーション、レスポンシブ対応）
- **Vanilla JavaScript** — ロジック（フレームワーク不要）
- **Service Worker** — オフライン対応
- **PWA Manifest** — ホーム画面追加対応

## 📂 ファイル構成

```
01/
├── index.html                 # リダイレクト（ルート）
├── README.md                  # このファイル
├── .github/
│   └── workflows/
│       └── deploy.yml         # GitHub Actions デプロイ設定
└── sns-launcher/
    ├── index.html             # メインアプリケーション
    ├── manifest.json          # PWA マニフェスト
    ├── sw.js                  # Service Worker
    ├── README.md              # sns-launcher ドキュメント
    └── icons/
        └── icon.svg           # アプリアイコン
```

## 🔄 更新・デプロイ

このリポジトリは GitHub Actions により自動デプロイされます。

- `main` ブランチに `push` すると自動的に GitHub Pages に反映
- デプロイ完了後、5〜10分程度で https://dorago-04.github.io/01/ で確認可能

## 📝 今後の拡張予定

- [ ] データのエクスポート/インポート機能
- [ ] ドラッグ&ドロップでのアカウント並び替え
- [ ] アカウント検索機能
- [ ] ダークモード対応
- [ ] 複数デバイス間でのデータ同期

## ⚖️ ライセンス

MIT License

## 👨‍💻 開発者向け情報

### 機能の追加方法

1. `sns-launcher/index.html` を編集
2. `main` ブランチに commit & push
3. GitHub Pages に自動デプロイ

### バグ報告・提案

Issues セクションでバグ報告や機能提案を受け付けています。
