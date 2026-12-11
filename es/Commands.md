## Creando Comandos

La forma más sencilla de agregar o editar comandos es con el Editor de comandos GUI que se muestra a continuación.

![GUI Editor](./images/windows-command.png)

| Campo | commands.json | Descripción |
| --- | --- | ----------- |
| Trigger | `trigger` | El nombre de tu Trigger |
| Command | `command` | El comando que se ejecutará cuando se active |
| Off Command | `offCommand` | El comando que se ejecutará cuando se active con "off" como parámetro (requiere que Permitir parámetros sea verdadero) |
| Ground | `ground` | agente de primer plano o de fondo |
| Voice | `voice` | Lo que le dirás a Alexa o al Asistente de Google |
| Voice/MCP Reply | `voiceReply` | Las antiguas skills conversacionales de Alexa dicen esto de vuelta, y MCP recibe el resultado si tienes {{result}} en este campo o activas Return Output |
| Return Output | `returnOutput` | Si es true, el agente devuelve la salida del comando cuando termina, para que los asistentes de IA puedan leerla — ver **Obtener la salida de un comando** más abajo |
| MCP Tool Description | `mcpToolDescription` | Le dice al asistente de IA qué hace este comando y cómo usar sus parámetros — ver [Servidor MCP](./es/MCPServer.md) |
| Permitir parámetros | `allowParams` | Ya sea para permitir parámetros |
| Quote Parameters | `quoteParams` | Si es verdadero, los parámetros se envuelven entre comillas para que se pasen como una sola cadena en lugar de múltiples parámetros |
| Icon | `icon` | Un icono para el comando — elige uno de la lista o pega el tuyo propio |

En commands.json, los campos de verdadero/falso son cadenas: `"true"` o `"false"`.  Consulta [Editar commands.json directamente](./es/MCPServer.md) para ver una entrada de ejemplo.

## Detalles

El campo **Trigger** es básicamente un nombre para su comando, pero Alexa y el Asistente de Google no usan ese nombre. Usan el campo **Voice** para encontrar el factor desencadenante.

El campo **Off Command** solo está disponible cuando **Allow Parameters** es verdadero porque solo se ejecutará si el parámetro está "off".

Solo configura **Ground** en segundo plano si has instalado el agente en segundo plano. Puede instalar el agente en segundo plano en Windows y Linux (incluida Raspberry Pi), pero no en Mac. El agente en segundo plano se inicia cuando su computadora arranca en lugar de iniciarse cuando inicia sesión, por lo que puede usarlo para reiniciar incluso si no ha iniciado sesión.

El campo **Voice/MCP Reply** es utilizado por las antiguas skills "conversacionales" de Alexa y por [MCP](./es/MCPServer.md). Las skills conversacionales de Alexa son:
* [TRIGGERcmd](https://www.amazon.com/gp/product/B06XFN2TZN)
* [TRIGGER command](https://www.amazon.com/gp/product/B074TV61DK) 
* [TC](https://www.amazon.com/gp/product/B0BMGG4SHS).  

La skill/action "[TRIGGERcmd Smart Home](https://www.amazon.com/gp/product/B07P1MMFRP)" **no** utiliza el campo **Voice/MCP Reply**.

El campo **Voice/MCP Reply** puede incluir los marcadores de posición {{trigger}}, {{computer}} y [{{result}}](https://www.triggercmd.com/forum/topic/422/have-alexa-or-google-assistant-say-the-result-of-a-command). El marcador de posición {{result}} es donde Alexa dice el resultado de tu comando, y donde MCP recibe el resultado de tu comando.  El resultado proviene de **Return Output** o del script SendResult, ambos descritos más abajo.

Para mayor seguridad, sus comandos **no** se almacenan en la nube. Solo se almacenan en su computadora en un archivo llamado commands.json. Puede encontrarlo en su carpeta .TRIGGERcmdData en la carpeta de inicio de su usuario. Es posible que desee hacer una copia de seguridad en caso de que su disco duro falle.

## Obtener la salida de un comando

Hay dos formas de enviar el resultado de un comando de vuelta a TRIGGERcmd, para que un asistente de IA que use [MCP](./es/MCPServer.md) pueda leerlo, o Alexa pueda decirlo con {{result}}.

### Return Output

Establezca **Return Output** en true, y el agente devuelve lo que el comando imprime cuando termina.  No necesita cambiar su script.  Esto requiere la versión 1.0.65 del agente o posterior.

* Lo que el comando imprime en la salida estándar (stdout) es el resultado.  Si imprime más de 16 KB, se envían los últimos 16 KB.
* Lo que imprime en la salida de error estándar (stderr) se envía por separado, para que el asistente de IA pueda ver advertencias y errores.  Se envían los últimos 8 KB.  El {{result}} de Alexa solo usa stdout.
* También se envía el código de salida del comando.

En commands.json, este es el campo `"returnOutput": "true"`.

### El script SendResult

Para enviar un valor específico como resultado, llame al script SendResult al final de su script.  El agente lo coloca en su carpeta .TRIGGERcmdData.

Windows:
```
%USERPROFILE%\.TRIGGERcmdData\SendResult.bat "Este es el resultado de mi comando."
```

Mac y Linux:
```
sh ~/.TRIGGERcmdData/sendresult.sh "Este es el resultado de mi comando."
```

El agente solo copia el script SendResult en su carpeta .TRIGGERcmdData si todavía no está allí.  Si su copia vino con un agente anterior, sigue funcionando, pero no envía el ID de ejecución, así que si el mismo comando se ejecuta más de una vez al mismo tiempo, un resultado puede ir a la ejecución equivocada.  Para obtener el script nuevo, borre su copia y reinicie el agente.

### Variables de entorno

El agente establece estas variables de entorno para cada comando que ejecuta:

| Variable | Valor |
| --- | ----------- |
| TCMD_COMPUTER_ID | El ID de su computadora |
| TCMD_COMMAND_ID | El ID del comando |
| TCMD_RUN_ID | El ID de esta ejecución del comando, para que su resultado vuelva a la solicitud que lo ejecutó |