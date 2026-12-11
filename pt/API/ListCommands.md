# Listar Comandos

Essa API irá listar os seus comandos.

```
import requests

url = "https://www.triggercmd.com/api/command/list"

headers = {
    "Authorization": "Bearer <your token>"
}

r = requests.post(url, headers=headers)
print(r.json())
```

A mesma requisição com curl:

```bash
curl -X POST https://www.triggercmd.com/api/command/list \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

A resposta é um JSON com um array `records` (uma entrada por comando) e um `queryRecordCount`.

Para autenticação, use um token da página de 
 [Instruções](https://www.triggercmd.com/user/computer/create).