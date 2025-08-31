docs.paqua.life
================

軽量な静的サイト構成（ビルド不要）。GitHub Pages で配信します。

構成
----

- `CNAME`: カスタムドメイン `docs.paqua.life`
- `index.html`: トップページ
- `about.html`, `privacy.html`: 追加ページ
- `404.html`: 404 ページ（Pages対応）
- `assets/styles.css`: 共通スタイル
- `docs/`: ドキュメントセクション

ローカルでの確認
----------------

Pythonがあれば簡易サーバーで確認できます。

```bash
python -m http.server 4173
# http://localhost:4173 を開く
```

デプロイ
--------

- この構成はビルド不要です。リポジトリ直下のファイルがそのまま公開対象です。
- GitHub Actions の設定により公開先ブランチ/ディレクトリが異なる場合は、配信対象に `CNAME` が含まれるようにしてください。

メモ
----

- 将来的に Astro / MkDocs / VitePress などへ移行してもURLやアセットパスがシンプルなので移行しやすい設計です。

