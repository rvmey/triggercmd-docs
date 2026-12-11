# List Commands

This API will list your commands.

```
import requests

url = "https://www.triggercmd.com/api/command/list"

headers = {
    "Authorization": "Bearer <your token>"
}

r = requests.post(url, headers=headers)
print(r.json())
```

The same request with curl:

```bash
curl -X POST https://www.triggercmd.com/api/command/list   -H "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

The response is JSON with a `records` array (one entry per command) and a `queryRecordCount`.

For authentication, use a token from the [Instructions](https://www.triggercmd.com/user/computer/create) page.