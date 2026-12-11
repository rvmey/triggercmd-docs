## Criando comandos

A maneira mais fácil de adicionar ou editar comandos é com o Editor de Comandos GUI mostrado abaixo.

![Editor GUI](images/windows-command.png)

| Campo | commands.json | Descrição |
| --- | --- | ----------- |
| Trigger | `trigger` | O nome do seu trigger |
| Command | `command` | O comando que será executado ao ser acionado |
| Off Command | `offCommand` | O comando que será executado ao ser acionado com "desligar" como parâmetro (requer que Permitir Parâmetros esteja ativado) |
| Ground | `ground` | Agente em primeiro plano ou segundo plano |
| Voice | `voice` | O que você dirá para a Alexa ou o Google Assistant |
| Voice/MCP Reply | `voiceReply` | As antigas skills conversacionais da Alexa dizem isto de volta, e o MCP recebe o resultado se tiver {{result}} neste campo ou ativar Return Output |
| Return Output | `returnOutput` | Se ativado, o agente envia a saída do comando quando ele termina, para que assistentes de IA possam lê-la — veja **Obter a saída de um comando** abaixo |
| MCP Tool Description | `mcpToolDescription` | Informa ao assistente de IA o que este comando faz e como usar seus parâmetros — veja [Servidor MCP](./pt/MCPServer.md) |
| Permitir Parâmetros | `allowParams` | Se permite parâmetros |
| Quote Parameters | `quoteParams` | Se verdadeiro, os parâmetros são envolvidos entre aspas para que sejam passados como uma única string em vez de múltiplos parâmetros |
| Icon | `icon` | Um ícone para o comando — escolha um da lista ou cole o seu próprio |

No commands.json, campos de verdadeiro/falso são strings: `"true"` ou `"false"`.  Veja [Editando o commands.json diretamente](./pt/MCPServer.md) para uma entrada de exemplo.

## Detalhes

O campo **Trigger** é basicamente um nome para o seu comando, mas a Alexa e o Google Assistant não usam esse nome. Eles usam o campo **Voice** para encontrar o trigger.

O campo **Off Command** só está disponível quando **Permitir Parâmetros** está ativado, pois ele só será executado se o parâmetro for "desligar". 

Defina **Ground** como segundo plano apenas se você tiver instalado o agente em segundo plano. Você pode instalar o agente em segundo plano no Windows e Linux (incluindo o Raspberry Pi), mas não no Mac. O agente em segundo plano é iniciado quando o seu computador é ligado, em vez de iniciar quando você faz login, então você pode usá-lo para reiniciar mesmo que não esteja logado.

O campo **Voice/MCP Reply** é utilizado pelas antigas skills "conversacionais" da Alexa e pelo [MCP](./pt/MCPServer.md). As skills conversacionais da Alexa são:
* [TRIGGERcmd](https://www.amazon.com/gp/product/B06XFN2TZN)
* [Comando TRIGGER](https://www.amazon.com/gp/product/B074TV61DK) 
* [TC](https://www.amazon.com/gp/product/B0BMGG4SHS).  

A skill "[TRIGGERcmd Smart Home](https://www.amazon.com/gp/product/B07P1MMFRP)" **não** utiliza o campo **Voice/MCP Reply**.

O campo **Voice/MCP Reply** pode incluir os marcadores {{trigger}}, {{computer}} e [{{result}}](https://www.triggercmd.com/forum/topic/422/have-alexa-or-google-assistant-say-the-result-of-a-command). O marcador {{result}} é onde a Alexa diz o resultado do seu comando, e onde o MCP recebe o resultado do seu comando.  O resultado vem de **Return Output** ou do script SendResult, ambos descritos abaixo.

Para maior segurança, os seus comandos **não** são armazenados na nuvem. Eles são armazenados apenas no seu computador em um arquivo chamado commands.json. Você pode encontrá-lo na sua pasta .TRIGGERcmdData na pasta do seu usuário. Talvez você queira fazer backup dele caso o seu disco rígido falhe.  

## Obter a saída de um comando

Há duas formas de enviar o resultado de um comando de volta ao TRIGGERcmd, para que um assistente de IA que use [MCP](./pt/MCPServer.md) possa lê-lo, ou a Alexa possa dizê-lo com {{result}}.

### Return Output

Defina **Return Output** como true, e o agente envia de volta o que o comando imprime quando termina.  Não é preciso alterar o seu script.  Isto requer a versão 1.0.65 do agente ou mais recente.

* O que o comando imprime na saída padrão (stdout) é o resultado.  Se imprimir mais de 16 KB, são enviados os últimos 16 KB.
* O que imprime na saída de erro padrão (stderr) é enviado separadamente, para que o assistente de IA possa ver avisos e erros.  São enviados os últimos 8 KB.  O {{result}} da Alexa só usa stdout.
* O código de saída do comando também é enviado.

No commands.json, este é o campo `"returnOutput": "true"`.

### O script SendResult

Para enviar um valor específico como resultado, chame o script SendResult no fim do seu script.  O agente coloca-o na sua pasta .TRIGGERcmdData.

Windows:
```
%USERPROFILE%\.TRIGGERcmdData\SendResult.bat "Este é o resultado do meu comando."
```

Mac e Linux:
```
sh ~/.TRIGGERcmdData/sendresult.sh "Este é o resultado do meu comando."
```

O agente só copia o script SendResult para a sua pasta .TRIGGERcmdData se ele ainda não estiver lá.  Se a sua cópia veio com um agente mais antigo, ela continua a funcionar, mas não envia o ID de execução, por isso, se o mesmo comando for executado mais de uma vez ao mesmo tempo, um resultado pode ir para a execução errada.  Para obter o script novo, apague a sua cópia e reinicie o agente.

### Variáveis de ambiente

O agente define estas variáveis de ambiente para cada comando que executa:

| Variável | Valor |
| --- | ----------- |
| TCMD_COMPUTER_ID | O ID do seu computador |
| TCMD_COMMAND_ID | O ID do comando |
| TCMD_RUN_ID | O ID desta execução do comando, para que o seu resultado volte ao pedido que o executou |