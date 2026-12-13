# Servidor MCP do TRIGGERcmd — Guia do usuário

O servidor MCP do TRIGGERcmd permite que assistentes de IA — Claude, ChatGPT
ou qualquer ferramenta que fale o [Model Context Protocol](https://modelcontextprotocol.io) —
vejam seus comandos do TRIGGERcmd e os executem em seus computadores, apenas
conversando em linguagem natural. Por exemplo, você pode perguntar ao seu
assistente "O que você pode executar no meu computador do escritório?" ou
"Desligue as luzes do porão", e ele encontrará o comando certo do TRIGGERcmd e
o acionará para você.

Ele já está em execução para todas as contas do TRIGGERcmd — não há nada para
instalar no seu computador para usá-lo.

## Referência rápida

| | |
| --- | --- |
| URL do servidor | `https://www.triggercmd.com/mcp` |
| Transport | Streamable HTTP |
| Autenticação | OAuth 2.1 (registro dinâmico de clientes e PKCE), ou `Authorization: Bearer <seu token do TRIGGERcmd>` |
| Ferramentas | `list_commands`, `run_command`, `get_run_result`, e mais uma ferramenta `run_<computador>_<comando>` para cada comando que tenha uma MCP Tool Description |

---

## Conectando um assistente de IA

Existem duas maneiras de se conectar, dependendo do que sua ferramenta de IA
suporta.

### Opção 1 — HTTP Streamable (recomendado)

A maioria dos produtos de IA modernos que suportam "servidores MCP remotos" ou
"conectores" (Claude.ai, ChatGPT, etc.) consegue se comunicar diretamente com o
TRIGGERcmd pela internet. Quando sua ferramenta de IA pedir uma URL de servidor
MCP, forneça:

```
https://www.triggercmd.com/mcp
```

O servidor suporta OAuth2 padrão, então, ao adicioná-lo como conector, sua
ferramenta de IA abrirá automaticamente uma página de login/autorização do
TRIGGERcmd. Aprove uma vez e o assistente poderá então ver e executar os
comandos da sua conta do TRIGGERcmd.

#### Claude (claude.ai e Claude Desktop)

O TRIGGERcmd está disponível como um conector pronto — basta adicioná-lo em
**https://claude.ai/directory/triggercmd** e entrar com sua conta do
TRIGGERcmd. Nenhuma URL ou configuração necessária.

Você também pode adicioná-lo manualmente: vá em **Settings → Connectors → Add
custom connector** e informe `https://www.triggercmd.com/mcp` como URL.

#### Claude Code

Execute isto em um terminal:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp
```

Depois inicie o Claude Code, digite `/mcp`, escolha **triggercmd** e entre na
sua conta. Adicione `--scope user` ao comando acima para usar o TRIGGERcmd em
todos os projetos, e não só no atual.

#### ChatGPT

O TRIGGERcmd está disponível como um app pronto — basta instalá-lo em
**https://chatgpt.com/apps/triggercmd/asdk_app_694c84d39cb881918c6d181ae69e33fc**
e entrar com sua conta do TRIGGERcmd. Nenhuma URL ou configuração necessária.

#### VS Code

Adicione isto ao `.vscode/mcp.json` do seu projeto (ou execute **MCP: Add
Server** na paleta de comandos), depois inicie o servidor e entre na sua conta
quando for solicitado:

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

Adicione isto ao `~/.cursor/mcp.json` (ou ao `.cursor/mcp.json` do seu projeto):

```json
{
  "mcpServers": {
    "triggercmd": {
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Outras ferramentas de IA

Use `https://www.triggercmd.com/mcp` como URL do servidor, com o transporte
"HTTP" ou "Streamable HTTP". Os detalhes de OAuth estão publicados em
`https://www.triggercmd.com/.well-known/oauth-protected-resource/mcp`, então a
maioria das ferramentas os encontra automaticamente.

### Usando seu token em vez de entrar na conta

Se a sua ferramenta de IA não consegue entrar com OAuth — por exemplo, um
script, um job de CI ou um agente rodando sem navegador —, você pode enviar seu
token do TRIGGERcmd em um cabeçalho `Authorization`. Copie o token na página
[Instructions](https://www.triggercmd.com/user/computer/create).

Para o Claude Code:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp \
  --header "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

Para outras ferramentas, adicione o cabeçalho `Authorization: Bearer <seu token>`
onde a ferramenta permitir definir cabeçalhos para um servidor MCP.

> **Mantenha seu token em segredo.** Ele dá acesso total à sua conta do
> TRIGGERcmd, incluindo executar qualquer um dos seus comandos. Não o coloque em
> arquivos de configuração que você compartilha ou envia para o controle de
> versão — use uma variável de ambiente. Se ele vazar, use **Revoke All Tokens**
> na página [Token Usage](https://www.triggercmd.com/user/tokenusage) para
> invalidá-lo (seus agentes vão precisar do novo token). Entrar com OAuth é mais
> seguro quando a sua ferramenta oferece suporte.

### Opção 2 — Servidor local stdio

Se a sua ferramenta de IA só suporta servidores MCP executados localmente
("stdio"), use o projeto complementar:

**https://github.com/rvmey/triggercmd-mcp-stdio**

Ele roda como um pequeno processo no seu próprio computador, faz login com o
token da sua conta do TRIGGERcmd e expõe exatamente as mesmas ferramentas
descritas abaixo.

---

## O que o assistente pode fazer depois de conectado

Depois de conectado, o assistente obtém acesso a ferramentas restritas à sua conta do TRIGGERcmd — ele pode ver todos os computadores e comandos que você tem, acioná-los em seu nome e ler seus resultados. Existem quatro tipos de ferramentas:

### `list_commands`

Pergunta "quais comandos eu tenho?". Ela retorna todos os comandos de todos os
seus computadores, incluindo:

- em qual computador ele está
- seu nome
- sua frase de ativação por voz (se houver)
- sua descrição de ferramenta MCP (se houver — veja "Ferramentas dinâmicas por
  comando" abaixo)

Seu assistente normalmente chama isso primeiro quando você pergunta algo como
"Quais comandos do TRIGGERcmd eu tenho?" ou "O que posso executar no meu PC do
escritório?", para saber o que está disponível antes de fazer qualquer coisa.

### `run_command`

A ferramenta de uso geral para "executar qualquer coisa". Ela funciona para
**qualquer** comando em **qualquer** um dos seus computadores, tendo ou não
esse comando uma descrição de ferramenta MCP configurada.

O assistente preenche:

- `computer` — o nome do computador que possui o comando
- `command` — o nome do comando a executar
- `parameters` *(opcional)* — texto extra a passar, para comandos que aceitam
  parâmetros
- `timeoutSeconds` *(opcional)* — quanto tempo esperar pela saída do comando (veja "Receber os resultados" abaixo)

Você normalmente verá isso sendo usado quando pedir ao assistente para
executar algo pelo nome, por exemplo, "Execute 'Boa noite' no meu PC do
quarto" ou "Acione o Roku Play no computador da sala."

### Ferramentas dinâmicas por comando

Para qualquer comando em que você tenha preenchido uma **MCP Tool
Description**, o TRIGGERcmd cria automaticamente uma ferramenta dedicada só
para esse comando, com um nome parecido com `run_<computador>_<comando>`
(em minúsculas, com espaços e caracteres especiais transformados em
sublinhados).

Por exemplo, um comando chamado "Play Music" em um computador chamado "Office
PC" aparece para o assistente como uma ferramenta chamada
`run_office_pc_play_music`, descrita usando o texto que você colocou na sua
MCP Tool Description — por exemplo, *"Toca minha playlist de trabalho pelas
caixas de som do escritório."*

**Por que isso é útil:** dar a um comando sua própria ferramenta com uma
descrição clara e específica ajuda o assistente a:

- encontrar e escolher rapidamente o comando *certo*, em vez de adivinhar a
  partir de um nome de comando curto ou genérico
- saber como formatar quaisquer parâmetros do comando, e quando usá-los
- explicar para você, em linguagem simples, o que ele está prestes a fazer
  antes de executar

Se o comando também tiver **Allow Params** ativado, sua ferramenta dinâmica
aceita um valor `parameters` opcional, assim como o `run_command`. Se Allow
Params estiver desativado, a ferramenta dinâmica não recebe nenhuma entrada —
ela simplesmente executa o comando. Em ambos os casos, ela aceita um `timeoutSeconds` opcional, assim como o `run_command`.

### `get_run_result`

Obtém o resultado de um comando que ainda estava em execução quando o assistente o executou. O assistente passa o `runId` que recebeu ao executar o comando, e pode adicionar `timeoutSeconds` para esperar o resultado por até 55 segundos. Ela informa ao assistente se o comando terminou e, se sim, a sua saída.

---

## Receber os resultados

Quando um comando tem **Return Output** ativado (ou usa {{result}} na sua **Voice/MCP Reply**), executá-lo espera o comando terminar e entrega o resultado ao assistente:

- o que o comando imprimiu (stdout)
- o que imprimiu em stderr, se houver, para que o assistente possa ver avisos e erros
- o seu código de saída, se falhou

Veja [Obter a saída de um comando](./pt/Commands.md) para saber como ativar o Return Output. Este [post do fórum](https://www.triggercmd.com/forum/topic/3408/ai-mcp-responses-can-include-your-command-s-stdio-and-stdout) mostra um exemplo.

Por padrão, o assistente espera até 15 segundos. Ele pode pedir para esperar mais com `timeoutSeconds`, até 55 segundos, ou defini-lo como 0 para não esperar. Se o comando não terminar a tempo, ele continua em execução, e o assistente recebe um `runId` que pode passar para `get_run_result` para verificar depois. Assim, um comando demorado não trava a conversa.

Os outros comandos não esperam: o assistente é informado de que o comando foi enviado, e recebe um `runId` que pode usar para verificar se o seu computador o iniciou.

---

## Dando a um dos seus comandos sua própria ferramenta

Para fazer um comando aparecer para os assistentes de IA como sua própria
ferramenta nomeada:

1. Abra o comando no GUI Command Editor do agente do TRIGGERcmd (ou edite o
   `commands.json` diretamente — veja abaixo).
2. Preencha **MCP Tool Description** com uma frase curta e clara descrevendo o
   que o comando faz e/ou quando ele deve ser usado — por exemplo, "Desliga
   todas as luzes do porão" ou "Reinicia o servidor Plex."
3. *(Opcional)* Ative **Allow Params** se o comando deve aceitar texto como
   parâmetro vindo do assistente.
4. *(Opcional)* Ative **Return Output** se o assistente deve ver o que o comando imprime.
5. Salve e deixe o agente sincronizar. Sua lista de Comandos do TRIGGERcmd
   mostrará um ícone 🔧 ao lado de qualquer comando que tenha uma descrição de
   ferramenta MCP.

Da próxima vez que um assistente listar suas ferramentas, ele verá uma
ferramenta dedicada para esse comando, descrita do jeito que você escreveu.

### Dicas para escrever boas descrições

- Diga *o que* acontece: "Liga as luzes do porão, ou ajusta o brilho. O
  parâmetro pode ser uma porcentagem de brilho como 50", e não apenas "Luzes."
- Mantenha curto — uma ou duas frases já bastam. O assistente a lê toda vez
  que decide se vai usar a ferramenta.
- Mantenha curtos também os nomes do computador e do comando. O nome da
  ferramenta é formado pelos dois, e algumas ferramentas de IA recusam nomes de
  ferramenta com mais de 64 caracteres.

### Editando o commands.json diretamente

Seus comandos ficam armazenados no seu computador em `commands.json`, na pasta
`.TRIGGERcmdData` da sua pasta de usuário. Um agente de IA com acesso aos seus
arquivos pode adicionar ou editar comandos ali. Veja uma entrada com todos os
campos relacionados ao MCP preenchidos:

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

- `trigger` é o nome do comando, e `mcpToolDescription` é a MCP Tool Description.
- Campos de verdadeiro/falso são strings: `"true"` ou `"false"`.
- O arquivo é um array JSON dessas entradas. Ele precisa continuar sendo um JSON válido — faça um backup antes de editar.
- O agente detecta as alterações e as sincroniza com a sua conta. Veja [Comandos](./pt/Commands.md) para saber o que cada campo faz.

---

## Notas para agentes de IA

Se você é um agente de IA usando estas ferramentas, é assim que elas se comportam:

- **Comece com `list_commands`.** Ele retorna uma linha por comando, como
  `**Office PC**: Play Music (voice: "music") 🔧 *Plays my work playlist*`.
  A parte 🔧 é a MCP Tool Description, se o comando tiver uma.
- **Passe os nomes exatamente como listados.** `run_command` recebe os nomes de computador e de comando mostrados por `list_commands`.
- **Resultados.** Executar um comando retorna um resultado em texto que inclui um `runId` de 24 caracteres. O resultado é marcado como erro (`isError`) quando o comando termina com um código de saída diferente de zero.
  - Se o comando retorna saída, você recebe o stdout, o stderr (se houver) e o código de saída (se ele falhou).
  - Se ele não retorna saída, você é informado de que foi enviado. Use `get_run_result` para confirmar que o computador o iniciou.
- **Comandos demorados.** Se a saída não chegar dentro de `timeoutSeconds` (padrão 15, máximo 55), o comando continua rodando. Chame `get_run_result` com o `runId`; o `timeoutSeconds` dele é 0 por padrão, então defina-o para esperar.
- **Computadores offline.** Se `get_run_result` disser que o agente ainda não confirmou que iniciou o comando, o computador provavelmente está offline ou o agente do TRIGGERcmd não está rodando.
- **Estes executam programas reais.** Os comandos podem desligar computadores, controlar dispositivos ou rodar qualquer script que o usuário escreveu. Confirme com o usuário antes de executar algo disruptivo, a menos que ele tenha pedido claramente.

---

## Solução de problemas

- **A entrada na conta falha, ou você recebe "401 Unauthorized"** — remova o servidor da sua ferramenta de IA e adicione-o novamente para refazer a entrada. Se estiver usando um token, verifique se ele é válido e se está sendo enviado como `Authorization: Bearer <token>`.
- **Só aparecem três ferramentas** — isso é normal até você dar a um comando uma MCP Tool Description. `run_command` continua executando qualquer comando.
- **O comando nunca é executado** — confirme que o computador está ligado e que o agente do TRIGGERcmd dele está rodando e conectado à sua conta.
- **O assistente não recebe nenhuma saída** — ative **Return Output** no comando (versão do agente 1.0.65 ou mais recente). Veja [Obter a saída de um comando](./pt/Commands.md).
- **Um comando novo não aparece** — espere o agente sincronizar e depois reconecte ou atualize as ferramentas na sua ferramenta de IA. Algumas ferramentas só carregam a lista de ferramentas ao conectar.
