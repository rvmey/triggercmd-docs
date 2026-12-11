# Elenca comandi

Questa API elencherà i tuoi comandi.

```
import requests

url = "https://www.triggercmd.com/api/command/list"

headers = {
    "Authorization": "Bearer <il tuo token>"
}

r = requests.post(url, headers=headers)
print(r.json())
```

La stessa richiesta con curl:

```bash
curl -X POST https://www.triggercmd.com/api/command/list \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

La risposta è JSON con un array `records` (una voce per comando) e un `queryRecordCount`.

Per l'autenticazione, utilizza un token dalla pagina [Istruzioni](https://www.triggercmd.com/user/computer/create).
