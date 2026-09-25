# ainaraomakaseare-coder.github.io

iOSアプリのユニバーサルリンク用に、ドメイン直下へ `/.well-known/apple-app-site-association` を置くためだけのリポジトリです。
各アプリ本体は [my-app](https://github.com/ainaraomakaseare-coder/my-app) にあります。

- `.nojekyll`：GitHub Pagesが `.well-known`（ドットで始まるフォルダ）を公開対象から外さないようにするためのファイル
- 対象アプリ：旅の足跡（`com.hiroyaapps.tabilog`）。`?trip=…` 付きの共有リンクだけをアプリで開く
