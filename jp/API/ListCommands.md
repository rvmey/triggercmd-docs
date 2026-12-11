# コマンド一覧

このAPIはあなたのコマンドを一覧表示します。

```
import requests

url = "https://www.triggercmd.com/api/command/list"

headers = {
    "Authorization": "Bearer <あなたのトークン>"
}

r = requests.post(url, headers=headers)
print(r.json())
```

同じリクエストをcurlで送る場合:

```bash
curl -X POST https://www.triggercmd.com/api/command/list \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

レスポンスは、`records` 配列(コマンドごとに1エントリ)と `queryRecordCount` を含むJSONです。

認証には[手順](https://www.triggercmd.com/user/computer/create)ページのトークンを使用してください。
