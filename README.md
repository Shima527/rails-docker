# README

## 環境構築手順

1. このリポジトリをgit clone でローカル環境へクローンする。
2. ターミナルを開き、1.でクローンしたディレクトリへ移動する。
3. カレントディレクトリで以下のコマンドを実行する。（コンテナを立てる）

```bash
$ docker compose up -d
```

4. データベース作成のコマンドを実行する。

```bash
$ docker compose run web rake db:create
```

5. テーブル作成のコマンドを実行する。

```bash
$ docker compose run web rake db:migrate
```

6. ブラウザにて、[localhost:3000](localhost:3000)にアクセスする。（アプリが立ち上がっていればOK）
