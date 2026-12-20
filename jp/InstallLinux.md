# Linuxへのインストール（Ubuntu/Debian/Red Hat）

## ダウンロード

* [Ubuntu/Debianデスクトップ用DEB（x86_64）](https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb)：GUIとトレイアイコン付きのエージェント
* [Ubuntu/Debianサーバー用ヘッドレスDEB（全アーキテクチャ）](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb)：GUIなし、Node.jsのみ必要
* [Red Hat/CentOS/Fedora用RPM（x86_64）](https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm)
* Dockerイメージ：Docker Hubの `rvmey/triggercmdagent`（amd64とarm64）。[Docker](#docker)を参照してください。

これらのリンクは常に最新バージョンをダウンロードします。Raspberry Piについては、[Raspberry Piへのインストール](./jp/InstallRaspberryPi.md)を参照してください。

## Ubuntu/Debianデスクトップへのインストール

ターミナルで、**一般ユーザー**（rootではなく）として次のコマンドを実行します。

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb
sudo apt install ./triggercmdagent_1.0.1_amd64.deb
```

システムでAppArmorを使用している場合は、先にこれを実行します。

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

次にエージェントを起動します。

```bash
triggercmdagent
```

ウィンドウが表示されます。[triggercmd.com](https://www.triggercmd.com)にログインし、[手順ページ](https://www.triggercmd.com/user/computer/create)からトークンをコピーして、トークンの入力欄に貼り付けます。

## Ubuntu/Debianサーバーへのインストール（GUIなし）

デスクトップ用パッケージの代わりに、ヘッドレスパッケージを使います。エージェントに必要な、ディストリビューションのNode.jsパッケージも一緒にインストールされます。

```bash
sudo apt-get -y update
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

エージェントにはNode.js 12以降が必要です。`node --version`で確認してください。Ubuntu 20.04などの古いリリースにはNode.js 10が付属しているため、NodeSourceから新しいバージョンをインストールします。

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

次に、**一般ユーザー**（rootではなく）としてエージェントを起動します。

```bash
triggercmdagent
```

[triggercmd.com](https://www.triggercmd.com)にログインし、[手順ページ](https://www.triggercmd.com/user/computer/create)からトークンをコピーして、求められたら貼り付けます。

セキュリティを強化したサーバーでは、[ヘッドレスエージェントのガイド](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md)（英語）で、トークンをファイルから読み込む方法、サンプルコマンドなしで開始する方法、パラメーターを無効にする方法、コマンド出力を伏せ字にする方法を説明しています。

## ダウンロードの確認（任意） :id=check-the-download-optional

各パッケージにはSHA-256チェックサムがあり、TRIGGERcmdのリリース鍵で署名されています。ダウンロードしたパッケージを確認するには、同じフォルダーで次のコマンドを実行します。

```bash
wget https://agents.triggercmd.com/SHA256SUMS https://agents.triggercmd.com/SHA256SUMS.asc https://agents.triggercmd.com/triggercmd-release-key.asc
sha256sum -c --ignore-missing SHA256SUMS
gpg --show-keys --with-fingerprint triggercmd-release-key.asc
gpg --import triggercmd-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

鍵のフィンガープリントは `67CD 4CA4 E09C 6A33 FA7F  5DF1 A835 E22D 43FD C29E` でなければなりません。これは[GitHub](https://github.com/rvmey/TRIGGERcmd-Agent#linux-release-signing-key)にも記載されています。最後のコマンドで `Good signature from "TRIGGERcmd Release Signing Key"` と表示される必要があります。gpgは、鍵が信頼できる署名で証明されていないという警告も表示しますが、フィンガープリントを自分で確認したので問題ありません。

ヘッドレスエージェントの特定のリリースに固定するには、代わりに `triggercmdagent-headless_<version>_all.deb` と、その `.sha256` ファイルおよび `.sha256.asc` ファイルをダウンロードします。これらのファイルは置き換えられることはありません。[ヘッドレスエージェントのガイド](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#download-and-verify)（英語）を参照してください。

## バックグラウンド サービスのインストール

バックグラウンド サービスは、ログアウト後もエージェントを実行し続けます。エージェントを**root**として実行するため、コマンドもrootとして実行されます。コマンドを一般ユーザーとして実行するには、そのユーザーでエージェントを実行し続けるか、[Dockerイメージ](#docker)を使用してください。

### デスクトップ

TRIGGERcmdのトレイアイコンを右クリックし、**バックグラウンド サービス → バックグラウンド サービスをインストールする**を選択します。

### サーバー（ヘッドレスパッケージ）

まず**CTRL-C**でエージェントを停止してから、次を実行します。

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### サービスの管理

サービスが実行中か確認します。

```bash
systemctl status triggercmdagent
```

デスクトップでバックグラウンド サービスを削除します。

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/removedaemon.sh
```

ヘッドレスパッケージのサーバーでバックグラウンド サービスを削除します。

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Red Hat/CentOS/Fedoraへのインストール

```bash
sudo yum install wget -y
wget https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm
sudo rpm -i triggercmdagent-1.0.1.x86_64.rpm
```

デスクトップでは、上記のデスクトップ用のトークンとバックグラウンド サービスの手順に従ってください。

GUIのないサーバーでは、Node.jsをインストールしてから、**一般ユーザー**としてエージェントをコンソールモードで起動します。

```bash
sudo yum install nodejs -y
node /usr/lib/triggercmdagent/resources/app/src/agent.js --console
```

求められたらトークンを貼り付け、**CTRL-C**でエージェントを停止してから、バックグラウンド サービスをインストールします。

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/installdaemon.sh
```

## Docker

`rvmey/triggercmdagent` イメージは、ヘッドレスエージェントをコンテナーで実行します（amd64とarm64）。[手順ページ](https://www.triggercmd.com/user/computer/create)のトークン、コンピューターの名前、コマンドを指定します。

```bash
docker run -d --name tcmd --restart unless-stopped \
  -v tcmd-data:/root/.TRIGGERcmdData \
  -e TOKEN=your-token \
  -e TCMD_COMPUTER_NAME=docker \
  -e COMMANDS='[{"trigger":"Status","command":"uptime","ground":"foreground","allowParams":"false"}]' \
  rvmey/triggercmdagent
```

コマンドはコンテナー内で実行されます。コンテナーを作り直してもアカウント内で同じコンピューターのままになるように、`tcmd-data` ボリュームは残しておいてください。

本番環境向けには、[ヘッドレスエージェントのガイド](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#docker-image)（英語）で、root権限のないユーザーと読み取り専用ファイルシステムで実行する方法、マウントしたシークレットでトークンを `docker inspect` に表示させない方法、イメージをバージョンまたはダイジェストで固定する方法を説明しています。

## 動作確認

1. [triggercmd.com](https://www.triggercmd.com)にログインします。
2. **View Triggers**をクリックします。コンピューターが、いくつかの組み込みコマンドとともに表示されます。
3. いずれかのコマンドの横にある**Trigger**をクリックしてテストします。

## 動画による説明

[Linuxへのインストール（動画）](https://www.youtube.com/embed/Iv6ifjHyWF4 ':include :type=iframe width=100% height=400px')

## 次のステップ

* [独自のコマンドを追加する](./jp/Commands.md)
* [コマンドをリモートで実行する](jp/TriggerCommands.md)
