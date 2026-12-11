# Déclencher une Commande

Cette API permet de déclencher une commande sur l'un de vos ordinateurs.

Dans cet exemple, en supposant que votre commande notepad ait les paramètres activés, elle ouvrira le notepad avec le paramètre MyNote sur votre ordinateur "portable".

```
import requests

url = "https://www.triggercmd.com/api/run/trigger"
json = {
    "computer": "portable",
    "trigger": "notepad",
    "params": "MyNote"
}

headers = {
    "Authorization": "Bearer <votre token>"
}

r = requests.post(url, headers=headers, json=json)
print(r.json())
```

La même requête avec curl :

```bash
curl -X POST https://www.triggercmd.com/api/run/trigger \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"computer": "laptop", "trigger": "notepad", "params": "MyNote"}'
```

La réponse est du JSON avec un `message`, par exemple `"Trigger sent."`.  `params` est facultatif, et n'est utilisé que si la commande accepte des paramètres.

Pour l'authentification, utilisez un token de la page [Instructions](https://www.triggercmd.com/user/computer/create).
