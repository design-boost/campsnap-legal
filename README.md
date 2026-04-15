# campsnap-legal

CampSnap の [ご利用規約](docs/terms-of-service.html)・[プライバシーポリシー](docs/privacy-policy.html)・[コミュニティガイドライン](docs/community-guidelines.html)を **GitHub Pages** で公開するためのリポジトリです（アプリ本体とは別の **Public** リポジトリ）。

公開 URL（Pages 有効化後）: **https://design-boost.github.io/campsnap-legal/**

## GitHub Pages の有効化

1. 本リポジトリの **Settings → Pages**
2. **Build and deployment**: Branch `main`、フォルダ **`/docs`** を選択して Save

反映まで数分かかることがあります。

## メインリポジトリとの同期

CampSnap 本体の `docs/` を編集したあと、本体リポジトリで次を実行するとここへコピーできます。

```bash
./scripts/publish-campsnap-legal.sh
```

（`CampSnap` リポジトリ内のスクリプト）

## 初回セットアップ（開発者向け）

このフォルダは `CampSnap` と別の Git リポジトリです。リモート未登録の場合:

```bash
cd /path/to/campsnap-legal
gh auth login   # 未ログインなら
gh repo create design-boost/campsnap-legal --public --source=. --remote=origin --push
```

GitHub 上で空の `campsnap-legal` を既に作っている場合:

```bash
git remote add origin git@github.com:design-boost/campsnap-legal.git
git branch -M main
git push -u origin main
```
