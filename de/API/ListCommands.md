# Befehle auflisten

Diese API listet Ihre Befehle auf.

```
import requests

url = "https://www.triggercmd.com/api/command/list"

headers = {
    "Authorization": "Bearer <Ihr Token>"
}

r = requests.post(url, headers=headers)
print(r.json())
```

Dieselbe Anfrage mit curl:

```bash
curl -X POST https://www.triggercmd.com/api/command/list \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

Die Antwort ist JSON mit einem `records`-Array (ein Eintrag pro Befehl) und einem `queryRecordCount`.

Für die Authentifizierung verwenden Sie ein Token von der Seite [Anleitung](https://www.triggercmd.com/user/computer/create).
