# Comando di attivazione

Questa API attiverà un comando su uno dei tuoi computer.

In questo esempio, supponendo che il tuo comando Notepad abbia i parametri abilitati, aprirà Notepad con il parametro MyNote sul computer "portatile".

```
import requests

url = "https://www.triggercmd.com/api/run/trigger"
json = {
    "computer": "portatile",
    "trigger": "notepad",
    "params": "MyNote"
}

headers = {
    "Authorization": "Bearer <il tuo token>"
}

r = requests.post(url, headers=headers, json=json)
print(r.json())
```

La stessa richiesta con curl:

```bash
curl -X POST https://www.triggercmd.com/api/run/trigger \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"computer": "laptop", "trigger": "notepad", "params": "MyNote"}'
```

La risposta è JSON con un `message`, ad esempio `"Trigger sent."`.  `params` è facoltativo, e viene usato solo se il comando ha i parametri abilitati.

Per l'autenticazione, utilizza un token dalla pagina [Istruzioni](https://www.triggercmd.com/user/computer/create).
