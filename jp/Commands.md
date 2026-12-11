# コマンド

コマンドは、TRIGGERcmdを通じてコンピューター上で実行できるアクションです。必要に応じてコマンドを追加、編集、削除できます。

詳細は公式ドキュメントまたはサポートフォーラムをご覧ください。

## コマンドの作成方法

コマンドを追加または編集する最も簡単な方法は、以下に示すGUIコマンドエディターを使用することです。

![GUIエディター](./images/windows-command.png)

| フィールド | commands.json | 説明 |
| --- | --- | ----------- |
| Trigger | `trigger` | トリガーの名前 |
| Command | `command` | トリガーされたときに実行されるコマンド |
| Off Command | `offCommand` | パラメータが「off」の場合に実行されるコマンド（Allow Parametersが有効である必要があります） |
| Ground | `ground` | フォアグラウンドまたはバックグラウンドエージェント |
| Voice | `voice` | AlexaやGoogle Assistantに話しかける言葉 |
| Voice/MCP Reply | `voiceReply` | 旧会話型Alexaスキルがこれを返答し、MCPはこのフィールドに{{result}}がある場合、またはReturn Outputを有効にした場合に結果を受信します |
| Return Output | `returnOutput` | 有効にすると、コマンドの終了時にエージェントがその出力を送り返し、AIアシスタントが読めるようになります — 下の **コマンドの出力を受け取る** を参照 |
| MCP Tool Description | `mcpToolDescription` | AIアシスタントにこのコマンドの機能とパラメータの使い方を伝えます — [MCPサーバー](./jp/MCPServer.md)を参照 |
| Allow Parameters | `allowParams` | パラメータを許可するかどうか |
| Quote Parameters | `quoteParams` | 有効にすると、パラメータが引用符で囲まれ、複数のパラメータではなく1つの文字列として渡されます |
| Icon | `icon` | コマンドのアイコン — リストから選ぶか、独自のものを貼り付けます |

commands.jsonでは、true/falseのフィールドは文字列です: `"true"` または `"false"`。エントリの例は[commands.jsonを直接編集する](./jp/MCPServer.md)を参照してください。

## 詳細

**Trigger** フィールドはコマンドの名前ですが、AlexaやGoogle Assistantはこの名前を使用しません。**Voice** フィールドを使ってトリガーを見つけます。

**Off Command** フィールドは、**Allow Parameters** が有効な場合のみ利用可能で、パラメータが「off」の場合に実行されます。

**Ground** をバックグラウンドに設定するのは、バックグラウンドエージェントをインストールしている場合のみです。バックグラウンドエージェントはWindowsやLinux（Raspberry Pi含む）でインストールできますが、Macではできません。バックグラウンドエージェントはコンピューターの起動時に開始されるため、ログインしていなくても再起動などが可能です。

**Voice/MCP Reply** フィールドは、旧「会話型」Alexaスキルと[MCP](./jp/MCPServer.md)で使用されます。会話型Alexaスキルは以下の通りです：
* [TRIGGERcmd](https://www.amazon.com/gp/product/B06XFN2TZN)
* [TRIGGER command](https://www.amazon.com/gp/product/B074TV61DK)
* [TC](https://www.amazon.com/gp/product/B0BMGG4SHS)

「[TRIGGERcmd Smart Home](https://www.amazon.com/gp/product/B07P1MMFRP)」スキル/アクションは **Voice/MCP Reply** フィールドを使用しません。

**Voice/MCP Reply** フィールドには {{trigger}}、{{computer}}、および [{{result}}](https://www.triggercmd.com/forum/topic/422/have-alexa-or-google-assistant-say-the-result-of-a-command) プレースホルダーを含めることができます。{{result}} プレースホルダーは、Alexaがコマンドの結果を話す場所であり、MCPがコマンドの結果を受信する場所です。結果は **Return Output** または SendResult スクリプトから送られます。どちらも下で説明します。

セキュリティ向上のため、コマンドはクラウドに保存されません。コマンドはコンピューター上の commands.json ファイルにのみ保存されます。ユーザーのホームフォルダー内の .TRIGGERcmdData フォルダーで見つけることができます。ハードディスク故障に備えてバックアップを取ることをおすすめします。

## コマンドの出力を受け取る

コマンドの結果を TRIGGERcmd に送り返す方法は2つあります。送り返すと、[MCP](./jp/MCPServer.md) を使う AI アシスタントがそれを読んだり、Alexa が {{result}} で話したりできます。

### Return Output

**Return Output** を true にすると、コマンドの終了時に、エージェントがコマンドの出力を送り返します。スクリプトを変更する必要はありません。エージェントのバージョン 1.0.65 以降が必要です。

* コマンドが標準出力 (stdout) に出力した内容が結果になります。16 KB を超える場合は、最後の 16 KB が送られます。
* 標準エラー (stderr) に出力した内容は別に送られるので、AI アシスタントは警告やエラーを確認できます。最後の 8 KB が送られます。Alexa の {{result}} は stdout だけを使います。
* コマンドの終了コードも送られます。

commands.json では `"returnOutput": "true"` フィールドです。

### SendResult スクリプト

代わりに特定の値を結果として送るには、スクリプトの最後で SendResult スクリプトを呼び出します。エージェントはこれを .TRIGGERcmdData フォルダーに置きます。

Windows：
```
%USERPROFILE%\.TRIGGERcmdData\SendResult.bat "これはコマンドの結果です。"
```

Mac と Linux：
```
sh ~/.TRIGGERcmdData/sendresult.sh "これはコマンドの結果です。"
```

エージェントが SendResult スクリプトを .TRIGGERcmdData フォルダーにコピーするのは、まだそこにない場合だけです。古いエージェントでコピーされたものも動作しますが、実行 ID を送らないため、同じコマンドが同時に複数回実行されると、結果が別の実行に届くことがあります。新しいスクリプトを入手するには、コピーを削除してエージェントを再起動してください。

### 環境変数

エージェントは、実行するすべてのコマンドに次の環境変数を設定します：

| 変数 | 値 |
| --- | ----------- |
| TCMD_COMPUTER_ID | コンピューターの ID |
| TCMD_COMMAND_ID | コマンドの ID |
| TCMD_RUN_ID | このコマンド実行の ID。結果が、コマンドを実行したリクエストに戻るようにします |

## コマンドの追加方法

コマンドを追加するには、コンピューターページに移動し、目的のコンピューターを選択して「コマンドを追加」をクリックします。必要な詳細を入力して保存します。

## コマンドの例

一般的なコマンド例：
```
{
  "trigger": "notepad",
  "command": "notepad",
  "voice": "notepad",
  "allowParams": true
}
```
## 編集と削除

コマンドの編集や削除は、コンピューターのコマンドページから行えます。
