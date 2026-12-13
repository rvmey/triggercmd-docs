# TRIGGERcmd MCPサーバー — ユーザーガイド

TRIGGERcmd MCPサーバーを使うと、Claude、ChatGPT、または
[Model Context Protocol](https://modelcontextprotocol.io) に対応したあらゆる
AIアシスタントが、あなたのTRIGGERcmdコマンドを認識し、普段どおりの会話だけで
あなたのコンピューター上で実行できるようになります。たとえば、アシスタントに
「オフィスのパソコンで何が実行できる?」「地下室の照明を消して」のように尋ねる
だけで、適切なTRIGGERcmdコマンドを見つけ出し、代わりに実行してくれます。

すべてのTRIGGERcmdアカウントですでに動作しているため、利用するためにあなたの
コンピューターに何かをインストールする必要はありません。

## クイックリファレンス

| | |
| --- | --- |
| サーバーURL | `https://www.triggercmd.com/mcp` |
| Transport | Streamable HTTP |
| 認証 | OAuth 2.1(動的クライアント登録とPKCE)、または `Authorization: Bearer <TRIGGERcmdのトークン>` |
| ツール | `list_commands`、`run_command`、`get_run_result`、およびMCP Tool Descriptionがあるコマンドごとの `run_<コンピューター>_<コマンド>` ツール |

---

## AIアシスタントを接続する

接続方法は、お使いのAIツールが何に対応しているかによって2通りあります。

### オプション1 — Streamable HTTP(推奨)

「リモートMCPサーバー」や「コネクタ」に対応した最近のAI製品の多くは
(Claude.aiやChatGPTなど)、インターネット経由で直接TRIGGERcmdと通信できます。
AIツールがMCPサーバーのURLを尋ねてきたら、次のURLを入力してください。

```
https://www.triggercmd.com/mcp
```

このサーバーは標準のOAuth2に対応しているため、コネクタとして追加すると、
AIツールが自動的にTRIGGERcmdのサインイン/認可ページを開きます。一度承認すれ
ば、アシスタントはあなたのTRIGGERcmdアカウントのコマンドを参照・実行できる
ようになります。

#### Claude(claude.aiとClaude Desktop)

TRIGGERcmdはすぐに使えるコネクタとして提供されています。
**https://claude.ai/directory/triggercmd** から追加して、TRIGGERcmdアカウントで
サインインするだけです。URLの入力や設定は不要です。

自分で追加することもできます。**Settings → Connectors → Add custom connector** を
開き、URLに `https://www.triggercmd.com/mcp` を入力します。

#### Claude Code

ターミナルで次を実行します。

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp
```

次にClaude Codeを起動し、`/mcp` と入力して **triggercmd** を選び、サインインします。
現在のプロジェクトだけでなくすべてのプロジェクトでTRIGGERcmdを使うには、上の
コマンドに `--scope user` を追加します。

#### ChatGPT

TRIGGERcmdはすぐに使えるアプリとして提供されています。
**https://chatgpt.com/apps/triggercmd/asdk_app_694c84d39cb881918c6d181ae69e33fc**
からインストールして、TRIGGERcmdアカウントでサインインするだけです。URLの入力や設定は不要です。

#### VS Code

プロジェクトの `.vscode/mcp.json` に次を追加します(またはコマンドパレットから
**MCP: Add Server** を実行します)。その後サーバーを起動し、求められたらサインイン
します。

```json
{
  "servers": {
    "triggercmd": {
      "type": "http",
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Cursor

`~/.cursor/mcp.json`(またはプロジェクトの `.cursor/mcp.json`)に次を追加します。

```json
{
  "mcpServers": {
    "triggercmd": {
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### その他のAIツール

サーバーURLに `https://www.triggercmd.com/mcp` を指定し、トランスポートには
「HTTP」または「Streamable HTTP」を選びます。OAuthの詳細は
`https://www.triggercmd.com/.well-known/oauth-protected-resource/mcp` で公開
されているので、ほとんどのツールは自動的に見つけます。

### サインインの代わりにトークンを使う

AIツールがOAuthでサインインできない場合(たとえばスクリプト、CIジョブ、
ブラウザなしで動くエージェントなど)は、代わりにTRIGGERcmdのトークンを
`Authorization` ヘッダーで送れます。トークンは
[Instructions](https://www.triggercmd.com/user/computer/create)ページからコピー
します。

Claude Codeの場合:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp \
  --header "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

その他のツールでは、MCPサーバーのヘッダーを設定できる場所に
`Authorization: Bearer <トークン>` ヘッダーを追加します。

> **トークンは秘密にしてください。** トークンがあれば、あなたのコマンドの実行を
> 含め、TRIGGERcmdアカウントにフルアクセスできます。共有する設定ファイルや
> ソース管理にコミットするファイルには書かず、環境変数を使ってください。
> 漏れた場合は、[Token Usage](https://www.triggercmd.com/user/tokenusage)
> ページの **Revoke All Tokens** で無効にしてください(その後、エージェントには
> 新しいトークンが必要になります)。ツールが対応していれば、OAuthでの
> サインインのほうが安全です。

### オプション2 — ローカルstdioサーバー

AIツールがローカルで動く(「stdio」)MCPサーバーにしか対応していない場合は、
代わりに次のコンパニオンプロジェクトを使ってください。

**https://github.com/rvmey/triggercmd-mcp-stdio**

これはあなたのコンピューター上で小さなプロセスとして動作し、TRIGGERcmd
アカウントのトークンでサインインして、以下で説明するものとまったく同じ
ツール群を提供します。

---

## 接続後にアシスタントができること

接続すると、アシスタントはあなたのTRIGGERcmdアカウントに限定されたツールにアクセスできるようになります — あなたが持つすべてのコンピューターとコマンドを認識し、代わりに実行し、その結果を読むことができます。ツールには4種類あります。

### `list_commands`

「どんなコマンドがあるか?」を尋ねるツールです。あなたのすべてのコンピュー
ターにあるコマンドを、次の情報とともにすべて返します。

- どのコンピューター上にあるか
- その名前
- その音声トリガーフレーズ(設定されている場合)
- そのMCPツールの説明(設定されている場合 — 詳しくは下記の「コマンドごとの
  動的ツール」を参照)

「TRIGGERcmdのコマンドは何がある?」「オフィスのPCで何が実行できる?」のよう
に尋ねたとき、アシスタントは何かを実行する前に、まず通常これを呼び出して
何が利用できるかを把握します。

### `run_command`

「何でも実行する」ための汎用ツールです。MCPツールの説明が設定されているか
どうかに関わらず、**どの**コンピューター上の**どんな**コマンドにも使えます。

アシスタントは次の項目を入力します。

- `computer` — そのコマンドを持つコンピューターの名前
- `command` — 実行するコマンドの名前
- `parameters` *(任意)* — パラメーターを受け付けるコマンドに渡す追加のテキスト
- `timeoutSeconds` *(任意)* — コマンドの出力を待つ時間（下の「結果を受け取る」を参照）

「ベッドルームのPCで『おやすみ』を実行して」「リビングのコンピューターで
Roku Playをトリガーして」のように、名前を指定して何かを実行するよう頼んだ
ときに、これが使われるのを目にすることが多いでしょう。

### コマンドごとの動的ツール

**MCP Tool Description**を入力したコマンドについては、TRIGGERcmdがそのコマンド
専用のツールを自動的に作成します。名前は `run_<コンピューター>_<コマンド>`
のような形式になります(小文字に変換され、スペースや特殊文字はアンダース
コアに置き換えられます)。

たとえば、「Office PC」というコンピューター上の「Play Music」というコマンド
は、アシスタントには `run_office_pc_play_music` という名前のツールとして表示
され、その説明にはMCP Tool Descriptionに入力したテキスト — たとえば
「オフィスのスピーカーで仕事用のプレイリストを再生します」のような内容
が使われます。

**これが役立つ理由:** コマンドに明確で具体的な説明を持つ専用ツールを与え
ることで、アシスタントは次のことができるようになります。

- 短い名前や汎用的な名前から推測するのではなく、*正しい*コマンドを素早く
  見つけて選ぶ
- コマンドのパラメーターをどのように整形すればよいか、いつ使うべきかを
  把握する
- 実行する前に、それが何をしようとしているのかを平易な言葉であなたに説明
  する

そのコマンドで**Allow Params**もオンになっている場合、その動的ツールは
`run_command` と同様に、任意の `parameters` 値を受け付けます。Allow Params
がオフの場合、その動的ツールは入力を受け付けず、単純にコマンドを実行する
だけです。どちらの場合も、`run_command` と同様に任意の `timeoutSeconds` を受け付けます。

### `get_run_result`

アシスタントが実行したときにまだ実行中だったコマンドの結果を取得します。アシスタントはコマンドの実行時に受け取った `runId` を渡し、`timeoutSeconds` を付けると結果を最大55秒待つことができます。コマンドが終了したかどうかと、終了していればその出力をアシスタントに伝えます。

---

## 結果を受け取る

コマンドで **Return Output** が有効な場合（または **Voice/MCP Reply** で {{result}} を使っている場合）、実行するとコマンドの終了を待ち、その結果をアシスタントに渡します：

- コマンドが出力した内容 (stdout)
- stderr に出力した内容（ある場合）。アシスタントが警告やエラーを確認できます
- 失敗した場合は終了コード

Return Output を有効にする方法は [コマンドの出力を受け取る](./jp/Commands.md) を参照してください。 例は[フォーラムの投稿](https://www.triggercmd.com/forum/topic/3408/ai-mcp-responses-can-include-your-command-s-stdio-and-stdout)をご覧ください。

既定では、アシスタントは最大15秒待ちます。`timeoutSeconds` で最大55秒まで長く待つことも、0 にしてまったく待たないこともできます。時間内にコマンドが終わらなかった場合も実行は続き、アシスタントは `runId` を受け取ります。これを後で `get_run_result` に渡して確認できます。そのため、時間のかかるコマンドが会話を止めることはありません。

その他のコマンドは待ちません。アシスタントにはコマンドが送信されたことが伝えられ、コンピューターがコマンドを開始したかどうかを確認するための `runId` が渡されます。

---

## コマンドに専用のツールを持たせる

コマンドをAIアシスタントに専用の名前付きツールとして表示させるには:

1. TRIGGERcmdエージェントのGUI Command Editorでコマンドを開きます(または
   `commands.json` を直接編集します — 下記参照)。
2. **MCP Tool Description**に、そのコマンドが何をするか、および/または
   いつ使うべきかを説明する短く明確な一文を入力します — たとえば「地下の
   照明をすべて消す」「Plexサーバーを再起動する」など。
3. *(任意)* アシスタントからのテキストをコマンドのパラメーターとして
   受け付けたい場合は、**Allow Params**をオンにします。
4. *(任意)* アシスタントにコマンドの出力を見せたい場合は **Return Output** を有効にします。
5. 保存してエージェントを同期させます。MCPツールの説明が設定された
   コマンドの横には、TRIGGERcmdのコマンド一覧に🔧アイコンが表示されます。

次回アシスタントがツール一覧を取得すると、そのコマンド専用のツールが、
あなたが書いたとおりの説明とともに表示されます。

### 良い説明文を書くためのヒント

- *何が*起きるかを書きましょう。「地下の照明を点ける、または明るさを
  調整する。パラメーターには50のような明るさのパーセンテージを指定でき
  る」のように書き、単に「照明」とだけ書かないようにします。
- 短くまとめましょう — 一文か二文で十分です。アシスタントはツールを
  使うかどうかを判断するたびに、この説明を読みます。
- コンピューター名とコマンド名も短くしましょう。ツール名は両方から作られ、
  AIツールによっては64文字を超えるツール名を受け付けません。

### commands.jsonを直接編集する

コマンドは、ホームフォルダーの `.TRIGGERcmdData` フォルダーにある
`commands.json` に、あなたのコンピューター上で保存されています。ファイルに
アクセスできるAIエージェントは、ここでコマンドを追加・編集できます。MCPに
関係するフィールドをすべて入力したエントリの例です。

```json
{
  "trigger": "Basement Lights",
  "command": "python C:\\scripts\\lights.py basement",
  "offCommand": "",
  "ground": "foreground",
  "voice": "basement lights",
  "voiceReply": "",
  "allowParams": "true",
  "quoteParams": "false",
  "returnOutput": "true",
  "mcpToolDescription": "Turns on the basement lights, or sets brightness. The parameter can be a percentage like 50.",
  "icon": "💡"
}
```

- `trigger` はコマンドの名前で、`mcpToolDescription` はMCP Tool Descriptionです。
- true/falseのフィールドは文字列です: `"true"` または `"false"`。
- ファイルはこのようなエントリのJSON配列です。有効なJSONのままにしてください。編集前にバックアップを取りましょう。
- エージェントが変更を検出してアカウントに同期します。各フィールドの意味は[コマンド](./jp/Commands.md)を参照してください。

---

## AIエージェント向けの注意事項

あなたがこれらのツールを使うAIエージェントなら、ツールは次のように動作します。

- **まず `list_commands` を呼びます。** コマンドごとに1行を返します。例:
  `**Office PC**: Play Music (voice: "music") 🔧 *Plays my work playlist*`。
  🔧の部分は、コマンドにあればそのMCP Tool Descriptionです。
- **名前は一覧のとおりに渡します。** `run_command` には、`list_commands` が表示するコンピューター名とコマンド名を指定します。
- **結果。** コマンドを実行すると、24文字の `runId` を含むテキストの結果が返ります。コマンドが0以外の終了コードで終わった場合、結果はエラー(`isError`)として扱われます。
  - コマンドが出力を返す場合は、stdout、stderr(あれば)、終了コード(失敗した場合)を受け取ります。
  - 出力を返さない場合は、送信されたことが伝えられます。コンピューターが開始したかどうかは `get_run_result` で確認します。
- **時間のかかるコマンド。** `timeoutSeconds`(既定15秒、最大55秒)以内に出力が届かなくても、コマンドは実行を続けます。`runId` を付けて `get_run_result` を呼びます。こちらの `timeoutSeconds` は既定で0なので、待つ場合は指定してください。
- **オフラインのコンピューター。** `get_run_result` が、エージェントがコマンドの開始をまだ確認していないと返す場合、そのコンピューターはおそらくオフラインか、TRIGGERcmdエージェントが動いていません。
- **実際のプログラムが動きます。** コマンドはコンピューターのシャットダウン、デバイスの操作、ユーザーが書いた任意のスクリプトの実行ができます。ユーザーが明確に頼んだ場合を除き、影響の大きいものを実行する前にユーザーに確認してください。

---

## トラブルシューティング

- **サインインに失敗する、または「401 Unauthorized」になる** — AIツールからサーバーを削除し、もう一度追加してサインインをやり直してください。トークンを使っている場合は、有効なトークンが `Authorization: Bearer <トークン>` として送られているか確認してください。
- **ツールが3つしか表示されない** — どのコマンドにもMCP Tool Descriptionを設定していなければ正常です。`run_command` でどのコマンドも実行できます。
- **コマンドが実行されない** — コンピューターの電源が入っていて、TRIGGERcmdエージェントが起動してサインインしていることを確認してください。
- **アシスタントに出力が届かない** — コマンドの **Return Output** をオンにしてください(エージェントのバージョン1.0.65以降)。[コマンドの出力を受け取る](./jp/Commands.md)を参照してください。
- **新しいコマンドが表示されない** — エージェントの同期を待ってから、AIツールで再接続するかツールを更新してください。ツールの一覧を接続時にしか読み込まないツールもあります。
