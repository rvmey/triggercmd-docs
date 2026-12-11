# Comandos de Lista

Esta API enumerará sus comandos.

```
import requests

url = "https://www.triggercmd.com/api/command/list"

headers = {
    "Authorization": "Bearer <your token>"
}

r = requests.post(url, headers=headers)
print(r.json())
```

La misma solicitud con curl:

```bash
curl -X POST https://www.triggercmd.com/api/command/list \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

La respuesta es JSON con un arreglo `records` (una entrada por comando) y un `queryRecordCount`.

Para la autenticación, use un token de la página de [Instrucciones](https://www.triggercmd.com/user/computer/create).