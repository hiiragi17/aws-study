# Rails 自動生成の Docker 関連ファイル(参考用)

`rails new` を実行した時に、Rails 7.2 が自動生成した Docker 関連ファイルのオリジナル。

教材では「自分で Dockerfile を書く」スタイルで進めるため、
これらのファイルは `my-project/` から削除した。ただし将来の参考として残しておく。

## ファイル一覧

| ファイル | 元の場所 | 役割 |
|---|---|---|
| `Dockerfile.rails-default` | `my-project/Dockerfile` | Rails 標準の本番用 Docker イメージ定義 |
| `dockerignore.rails-default` | `my-project/.dockerignore` | Docker ビルド時の除外ファイル |
| `docker-entrypoint.rails-default` | `my-project/bin/docker-entrypoint` | コンテナ起動時のエントリースクリプト |

## 教材の Dockerfile との違い

Rails 自動生成版は以下のような特徴がある(教材の Dockerfile よりモダン):

- **マルチステージビルド** ... 本番イメージを軽量化する技法
- **非 root ユーザー実行** ... セキュリティのベストプラクティス
- **最小限のシステムパッケージ**
- **jemalloc によるメモリ最適化**

Phase 4 完走後の発展課題として、教材版を Rails 標準に近づける改修ができる。

## 生成された Rails のバージョン

Rails 7.2.3.1 / Ruby 3.4.2 / 2026年5月時点
