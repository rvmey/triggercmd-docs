# Servidor MCP de TRIGGERcmd — Guía del usuario

El servidor MCP de TRIGGERcmd permite que los asistentes de IA —Claude, ChatGPT
o cualquier herramienta que hable el [Model Context Protocol](https://modelcontextprotocol.io)—
vean tus comandos de TRIGGERcmd y los ejecuten en tus computadoras, simplemente
conversando en lenguaje natural. Por ejemplo, puedes preguntarle a tu asistente
"¿Qué puedo ejecutar en mi computadora de la oficina?" o "Apaga las luces del
sótano", y él buscará el comando de TRIGGERcmd correcto y lo activará por ti.

Ya está funcionando para todas las cuentas de TRIGGERcmd: no hay nada que
instalar en tu computadora para usarlo.

## Referencia rápida

| | |
| --- | --- |
| URL del servidor | `https://www.triggercmd.com/mcp` |
| Transport | Streamable HTTP |
| Autenticación | OAuth 2.1 (registro dinámico de clientes y PKCE), o `Authorization: Bearer <tu token de TRIGGERcmd>` |
| Herramientas | `list_commands`, `run_command`, `get_run_result`, más una herramienta `run_<computadora>_<comando>` por cada comando que tenga una MCP Tool Description |

---

## Conectar un asistente de IA

Hay dos formas de conectarse, según lo que admita tu herramienta de IA.

### Opción 1 — HTTP Streamable (recomendado)

La mayoría de los productos de IA modernos que admiten "servidores MCP remotos"
o "conectores" (Claude.ai, ChatGPT, etc.) pueden comunicarse directamente con
TRIGGERcmd a través de Internet. Cuando tu herramienta de IA te pida una URL de
servidor MCP, proporciónale:

```
https://www.triggercmd.com/mcp
```

El servidor admite OAuth2 estándar, así que cuando lo agregues como conector,
tu herramienta de IA abrirá automáticamente una página de inicio de
sesión/autorización de TRIGGERcmd. Apruébala una vez y el asistente podrá ver
y ejecutar los comandos de tu cuenta de TRIGGERcmd.

#### Claude (claude.ai y Claude Desktop)

TRIGGERcmd está disponible como un conector listo para usar — solo agrégalo desde
**https://claude.ai/directory/triggercmd** e inicia sesión con tu cuenta de
TRIGGERcmd. No necesitas URL ni configuración.

También puedes agregarlo tú mismo: ve a **Settings → Connectors → Add custom
connector** e ingresa `https://www.triggercmd.com/mcp` como URL.

#### Claude Code

Ejecuta esto en una terminal:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp
```

Luego inicia Claude Code, escribe `/mcp`, elige **triggercmd** e inicia sesión.
Agrega `--scope user` al comando anterior para usar TRIGGERcmd en todos tus
proyectos en lugar de solo en el actual.

#### ChatGPT

TRIGGERcmd está disponible como una app lista para usar — solo instálala desde
**https://chatgpt.com/apps/triggercmd/asdk_app_694c84d39cb881918c6d181ae69e33fc**
e inicia sesión con tu cuenta de TRIGGERcmd. No necesitas URL ni configuración.

#### VS Code

Agrega esto a `.vscode/mcp.json` en tu proyecto (o ejecuta **MCP: Add Server**
desde la paleta de comandos), luego inicia el servidor e inicia sesión cuando se
te pida:

```json
{
  "servers": {
    "triggercmd": {
      "type": "http",
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Cursor

Agrega esto a `~/.cursor/mcp.json` (o a `.cursor/mcp.json` en tu proyecto):

```json
{
  "mcpServers": {
    "triggercmd": {
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Otras herramientas de IA

Usa `https://www.triggercmd.com/mcp` como URL del servidor, con el transporte
"HTTP" o "Streamable HTTP". Los detalles de OAuth están publicados en
`https://www.triggercmd.com/.well-known/oauth-protected-resource/mcp`, así que
la mayoría de las herramientas los encuentran automáticamente.

### Usar tu token en lugar de iniciar sesión

Si tu herramienta de IA no puede iniciar sesión con OAuth — por ejemplo, un
script, un trabajo de CI o un agente que se ejecuta sin navegador —, puedes
enviar tu token de TRIGGERcmd en un encabezado `Authorization`. Copia el token
de la página [Instructions](https://www.triggercmd.com/user/computer/create).

Para Claude Code:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp \
  --header "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

Para otras herramientas, agrega el encabezado `Authorization: Bearer <tu token>`
donde la herramienta te permita configurar encabezados para un servidor MCP.

> **Mantén tu token en secreto.** Da acceso completo a tu cuenta de TRIGGERcmd,
> incluida la ejecución de cualquiera de tus comandos. No lo pongas en archivos
> de configuración que compartas o subas a control de versiones — usa una
> variable de entorno en su lugar. Si se filtra, usa **Revoke All Tokens** en la
> página [Token Usage](https://www.triggercmd.com/user/tokenusage) para
> invalidarlo (tus agentes necesitarán entonces tu nuevo token). Iniciar sesión
> con OAuth es más seguro cuando tu herramienta lo admite.

### Opción 2 — Servidor local stdio

Si tu herramienta de IA solo admite servidores MCP que se ejecutan localmente
("stdio"), usa en su lugar el proyecto complementario:

**https://github.com/rvmey/triggercmd-mcp-stdio**

Se ejecuta como un pequeño proceso en tu propia computadora, inicia sesión con
el token de tu cuenta de TRIGGERcmd y expone exactamente las mismas
herramientas descritas a continuación.

---

## Qué puede hacer el asistente una vez conectado

Una vez conectado, el asistente obtiene acceso a herramientas limitadas a tu cuenta de TRIGGERcmd: puede ver todas las computadoras y comandos que tienes, activarlos en tu nombre y leer sus resultados. Hay cuatro tipos de herramientas:

### `list_commands`

Pregunta "¿qué comandos tengo?". Devuelve todos los comandos de tus
computadoras, incluyendo:

- en qué computadora se encuentra
- su nombre
- su frase de activación por voz (si tiene una)
- su descripción de herramienta MCP (si tiene una — consulta "Herramientas
  dinámicas por comando" más abajo)

Tu asistente normalmente llama a esto primero cuando le preguntas algo como
"¿Qué comandos de TRIGGERcmd tengo?" o "¿Qué puedo ejecutar en mi PC de la
oficina?", para saber qué hay disponible antes de hacer cualquier cosa.

### `run_command`

La herramienta de propósito general para "ejecutar cualquier cosa". Funciona
para **cualquier** comando en **cualquiera** de tus computadoras, tenga o no
ese comando una descripción de herramienta MCP configurada.

El asistente completa:

- `computer` — el nombre de la computadora que tiene el comando
- `command` — el nombre del comando a ejecutar
- `parameters` *(opcional)* — texto adicional para pasar, en comandos que
  aceptan parámetros
- `timeoutSeconds` *(opcional)* — cuánto tiempo esperar la salida del comando (consulta "Obtener los resultados" más abajo)

Normalmente verás esto en uso cuando le pidas al asistente que ejecute algo por
su nombre, por ejemplo, "Ejecuta 'Buenas noches' en mi PC del dormitorio" o
"Activa Roku Play en la computadora de la sala."

### Herramientas dinámicas por comando

Para cualquier comando en el que hayas completado una **Descripción de
herramienta MCP**, TRIGGERcmd crea automáticamente una herramienta dedicada
solo para ese comando, con un nombre similar a `run_<computadora>_<comando>`
(en minúsculas, con espacios y caracteres especiales convertidos en guiones
bajos).

Por ejemplo, un comando llamado "Play Music" en una computadora llamada
"Office PC" aparece ante el asistente como una herramienta llamada
`run_office_pc_play_music`, descrita con el texto que hayas puesto en su
Descripción de herramienta MCP — por ejemplo, *"Reproduce mi lista de
reproducción de trabajo por los altavoces de la oficina."*

**Por qué esto es útil:** darle a un comando su propia herramienta con una
descripción clara y específica ayuda al asistente a:

- encontrar y elegir rápidamente el comando *correcto*, en lugar de adivinar a
  partir de un nombre de comando corto o genérico
- saber cómo dar formato a los parámetros del comando, y cuándo usarlos
- explicarte, en lenguaje sencillo, qué está a punto de hacer antes de
  ejecutarlo

Si el comando también tiene activada la opción **Allow Params**, su
herramienta dinámica acepta un valor `parameters` opcional, igual que
`run_command`. Si Allow Params está desactivada, la herramienta dinámica no
recibe ninguna entrada: simplemente ejecuta el comando. En ambos casos, acepta un `timeoutSeconds` opcional, igual que `run_command`.

### `get_run_result`

Obtiene el resultado de un comando que todavía se estaba ejecutando cuando el asistente lo ejecutó. El asistente pasa el `runId` que recibió al ejecutar el comando, y puede añadir `timeoutSeconds` para esperar el resultado hasta 55 segundos. Le dice al asistente si el comando ha terminado y, si es así, su salida.

---

## Obtener los resultados

Cuando un comando tiene **Return Output** activado (o usa {{result}} en su **Voice/MCP Reply**), ejecutarlo espera a que el comando termine y le da al asistente su resultado:

- lo que el comando imprimió (stdout)
- lo que imprimió en stderr, si hay algo, para que el asistente pueda ver advertencias y errores
- su código de salida, si falló

Consulta [Obtener la salida de un comando](./es/Commands.md) para saber cómo activar Return Output. Este [mensaje del foro](https://www.triggercmd.com/forum/topic/3408/ai-mcp-responses-can-include-your-command-s-stdio-and-stdout) muestra un ejemplo.

De forma predeterminada, el asistente espera hasta 15 segundos. Puede pedir esperar más con `timeoutSeconds`, hasta 55 segundos, o ponerlo en 0 para no esperar. Si el comando no ha terminado a tiempo, sigue ejecutándose, y el asistente recibe un `runId` que puede pasar a `get_run_result` para comprobarlo más tarde. Así, un comando largo no detiene la conversación.

Los demás comandos no esperan: se le dice al asistente que el comando se envió, y recibe un `runId` que puede usar para comprobar si tu computadora lo inició.

---

## Darle a uno de tus comandos su propia herramienta

Para hacer que un comando aparezca ante los asistentes de IA como su propia
herramienta con nombre:

1. Abre el comando en el GUI Command Editor del agente de TRIGGERcmd (o edita
   `commands.json` directamente — ver más abajo).
2. Completa **Descripción de herramienta MCP** con una oración breve y clara
   que describa qué hace el comando y/o cuándo debe usarse — por ejemplo,
   "Apaga todas las luces de la planta baja" o "Reinicia el servidor de Plex."
3. *(Opcional)* Activa **Allow Params** si el comando debe aceptar texto como
   parámetro proveniente del asistente.
4. *(Opcional)* Activa **Return Output** si el asistente debe ver lo que imprime el comando.
5. Guarda y deja que el agente se sincronice. Tu lista de Comandos de
   TRIGGERcmd mostrará un ícono 🔧 junto a cualquier comando que tenga una
   descripción de herramienta MCP.

La próxima vez que un asistente liste tus herramientas, verá una herramienta
dedicada para ese comando, descrita tal como la escribiste.

### Consejos para escribir buenas descripciones

- Indica *qué* sucede: "Enciende las luces del sótano, o ajusta el brillo. El
  parámetro puede ser un porcentaje de brillo como 50", no solo "Luces."
- Mantenla breve — una o dos oraciones son suficientes. El asistente la lee
  cada vez que decide si usar la herramienta.
- Mantén cortos también los nombres de la computadora y del comando. El nombre
  de la herramienta se forma con ambos, y algunas herramientas de IA rechazan
  nombres de herramienta de más de 64 caracteres.

### Editar commands.json directamente

Tus comandos se guardan en tu computadora en `commands.json`, dentro de la
carpeta `.TRIGGERcmdData` de tu carpeta de usuario. Un agente de IA con acceso a
tus archivos puede agregar o editar comandos ahí. Esta es una entrada con todos
los campos relacionados con MCP completados:

```json
{
  "trigger": "Basement Lights",
  "command": "python C:\\scripts\\lights.py basement",
  "offCommand": "",
  "ground": "foreground",
  "voice": "basement lights",
  "voiceReply": "",
  "allowParams": "true",
  "quoteParams": "false",
  "returnOutput": "true",
  "mcpToolDescription": "Turns on the basement lights, or sets brightness. The parameter can be a percentage like 50.",
  "icon": "💡"
}
```

- `trigger` es el nombre del comando, y `mcpToolDescription` es la MCP Tool Description.
- Los campos de verdadero/falso son cadenas: `"true"` o `"false"`.
- El archivo es un arreglo JSON de estas entradas. Debe seguir siendo JSON válido — haz una copia de seguridad antes de editarlo.
- El agente detecta los cambios y los sincroniza con tu cuenta. Consulta [Comandos](./es/Commands.md) para ver qué hace cada campo.

---

## Notas para agentes de IA

Si eres un agente de IA que usa estas herramientas, así es como se comportan:

- **Empieza con `list_commands`.** Devuelve una línea por comando, como
  `**Office PC**: Play Music (voice: "music") 🔧 *Plays my work playlist*`.
  La parte 🔧 es la MCP Tool Description, si el comando tiene una.
- **Pasa los nombres exactamente como aparecen.** `run_command` recibe los nombres de computadora y de comando que muestra `list_commands`.
- **Resultados.** Ejecutar un comando devuelve un resultado de texto que incluye un `runId` de 24 caracteres. El resultado se marca como error (`isError`) cuando el comando termina con un código de salida distinto de cero.
  - Si el comando devuelve salida, recibes su stdout, su stderr (si lo hay) y su código de salida (si falló).
  - Si no devuelve salida, se te informa que fue enviado. Usa `get_run_result` para comprobar que la computadora lo inició.
- **Comandos de larga duración.** Si la salida no llega dentro de `timeoutSeconds` (15 por defecto, máximo 55), el comando sigue ejecutándose. Llama a `get_run_result` con el `runId`; su `timeoutSeconds` es 0 por defecto, así que configúralo para esperar.
- **Computadoras sin conexión.** Si `get_run_result` dice que el agente aún no ha confirmado que inició el comando, probablemente la computadora está sin conexión o su agente de TRIGGERcmd no se está ejecutando.
- **Estos ejecutan programas reales.** Los comandos pueden apagar computadoras, controlar dispositivos o ejecutar cualquier script que haya escrito el usuario. Consulta con el usuario antes de ejecutar algo disruptivo, a menos que lo haya pedido claramente.

---

## Solución de problemas

- **El inicio de sesión falla, o recibes "401 Unauthorized"** — quita el servidor de tu herramienta de IA y agrégalo de nuevo para repetir el inicio de sesión. Si usas un token, comprueba que esté vigente y que se envíe como `Authorization: Bearer <token>`.
- **Solo aparecen tres herramientas** — es normal hasta que le des a un comando una MCP Tool Description. `run_command` igual ejecuta cualquier comando.
- **El comando nunca se ejecuta** — asegúrate de que la computadora esté encendida y de que su agente de TRIGGERcmd esté en ejecución y con la sesión iniciada.
- **El asistente no recibe ninguna salida** — activa **Return Output** para el comando (versión del agente 1.0.65 o posterior). Consulta [Obtener la salida de un comando](./es/Commands.md).
- **Un comando nuevo no aparece** — espera a que el agente sincronice y luego vuelve a conectar o actualiza las herramientas en tu herramienta de IA. Algunas herramientas solo cargan la lista de herramientas al conectarse.
