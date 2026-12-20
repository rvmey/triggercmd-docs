# Raspberry Piへのインストール

## ダウンロード

* [Raspberry Pi用DEB](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb)

このパッケージは、すべてのRaspberry Piモデルで動作するヘッドレス（GUIなし）エージェントです。このリンクは常に最新バージョンをダウンロードします。

## インストール

ターミナルまたはSSHで、次のコマンドを実行します。

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

エージェントに必要な、Raspberry Pi OSのNode.jsパッケージも一緒にインストールされます。

エージェントにはNode.js 12以降が必要です。`node --version`で確認してください。Raspberry Pi OS Buster以前にはNode.js 10が付属しているため、NodeSourceから新しいバージョンをインストールします。

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

ダウンロードを事前に確認するには、Linuxのページの[ダウンロードの確認](./jp/InstallLinux.md#check-the-download-optional)を参照してください。

## トークンの設定

**一般ユーザー**（rootではなく）としてエージェントを起動します。

```bash
triggercmdagent
```

1. [triggercmd.com](https://www.triggercmd.com)にログインします。
2. [手順ページ](https://www.triggercmd.com/user/computer/create)からトークンをコピーします。
3. ターミナルで求められたら貼り付けます。

## バックグラウンド サービスのインストール

バックグラウンド サービスは、ログアウト後もエージェントを実行し続けます。エージェントを**root**として実行するため、コマンドもrootとして実行されます。

**CTRL-C**でエージェントを停止してから、サービスをインストールします。

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### サービスの管理

サービスが実行中か確認します。

```bash
systemctl status triggercmdagent
```

バックグラウンド サービスを削除します。

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Docker

64ビット版のRaspberry Pi OSでは、`rvmey/triggercmdagent` イメージを使ってエージェントをコンテナーで実行することもできます。Linuxのページの[Docker](./jp/InstallLinux.md#docker)を参照してください。

## 動作確認

1. [triggercmd.com](https://www.triggercmd.com)にログインします。
2. **View Triggers**をクリックします。Raspberry Piが、いくつかの組み込みコマンドとともに表示されます。
3. いずれかのコマンドの横にある**Trigger**をクリックしてテストします。

## 次のステップ

* [独自のコマンドを追加する](./jp/Commands.md)
* [コマンドをリモートで実行する](jp/TriggerCommands.md)
