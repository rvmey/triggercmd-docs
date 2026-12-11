# Comando de Disparo

Esta API activará un comando en una de sus computadoras.

En este ejemplo, suponiendo que su comando Bloc de notas tenga parámetros habilitados, iniciará el Bloc de notas con el parámetro MyNote en su computadora "laptop".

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

La misma solicitud con curl:

```bash
curl -X POST https://www.triggercmd.com/api/run/trigger \
  -H "Authorization: Bearer $TRIGGERCMD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"computer": "laptop", "trigger": "notepad", "params": "MyNote"}'
```

La respuesta es JSON con un `message`, como `"Trigger sent."`.  `params` es opcional, y solo se usa si el comando tiene los parámetros habilitados.

Para la autenticación, use un token de la página de [Instrucciones](https://www.triggercmd.com/user/computer/create).