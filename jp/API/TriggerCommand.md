# コマンド実行

このAPIはあなたのコンピューターの1台でコマンドを実行します。

この例では、Notepadコマンドでパラメータが有効になっている場合、「ノートパソコン」コンピューターでMyNoteパラメータ付きでNotepadが起動します。

```
import requests

url = "https://www.triggercmd.com/api/run/trigger"
json = {
    "computer": "laptop",
    "trigger": "notepad",
    "params": "MyNote"
}

headers = {
    "Authorization": "Bearer <あなたのトークン>"
}

r = requests.post(url, headers=headers, json=json)
print(r.json())
```

同じリクエストをcurlで送る場合:

```bash
curl -X POST https://www.triggercmd.com/api/run/trigger \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"computer": "laptop", "trigger": "notepad", "params": "MyNote"}'
```

レスポンスは `message`(例: `"Trigger sent."`)を含むJSONです。`params` は省略可能で、コマンドでパラメータが有効になっている場合にのみ使われます。

認証には[手順](https://www.triggercmd.com/user/computer/create)ページのトークンを使用してください。
