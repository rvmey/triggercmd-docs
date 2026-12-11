# Lister les commandes

Cette API permet de lister vos commandes.

```
import requests

url = "https://www.triggercmd.com/api/command/list"

headers = {
    "Authorization": "Bearer <votre token>"
}

r = requests.post(url, headers=headers)
print(r.json())
```

La même requête avec curl :

```bash
curl -X POST https://www.triggercmd.com/api/command/list \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

La réponse est du JSON avec un tableau `records` (une entrée par commande) et un `queryRecordCount`.

Pour l’authentification, utilisez un token de la page [Instructions](https://www.triggercmd.com/user/computer/create).
