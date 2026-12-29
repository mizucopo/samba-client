# SambaClient

Samba サーバーの接続や設定を確認したいときに使う、Alpine Linux ベースの `smbclient` Docker イメージです。

## 必要環境

Docker（Linux AMD64 / ARM64 イメージ）。接続試験時にはアクセス可能な Samba サーバーと利用者の認証情報が必要です。

## イメージの取得と実行

```sh
docker pull mizucopo/samba-client:latest
docker run --rm -it mizucopo/samba-client:latest
```

コンテナ内で、接続先・共有名・ユーザー名を実際の値に置き換えて実行します。パスワードは対話で入力してください。

```sh
smbclient //server.example/share -U username
```

サーバーに接続せず、クライアントの導入だけを確認することもできます。

```sh
docker run --rm --network none mizucopo/samba-client:latest smbclient --version
```

## 文書索引

- [開発・品質確認](docs/development.md)
- [採番・公開と復旧手順](docs/release.md)
- [MIT ライセンス](LICENSE)
