# Trigger Command

This API will trigger a command on one of your computers.

In this example, assuming your Notepad command has parameters enabled, it will launch Notepad with parameter MyNote on your "laptop" computer.

```
import requests

url = "https://www.triggercmd.com/api/run/trigger"
json = {
    "computer": "laptop",
    "trigger": "notepad",
    "params": "MyNote"
}

headers = {
    "Authorization": "Bearer <your token>"
}

r = requests.post(url, headers=headers, json=json)
print(r.json())
```

The same request with curl:

```bash
curl -X POST https://www.triggercmd.com/api/run/trigger   -H "Authorization: Bearer $TRIGGERCMD_TOKEN"   -H "Content-Type: application/json"   -d '{"computer": "laptop", "trigger": "notepad", "params": "MyNote"}'
```

The response is JSON with a `message`, such as `"Trigger sent."`.  `params` is optional, and only used if the command has parameters enabled.

For authentication, use a token from the [Instructions](https://www.triggercmd.com/user/computer/create) page.