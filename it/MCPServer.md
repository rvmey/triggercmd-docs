# Server MCP di TRIGGERcmd — Guida per l'utente

Il server MCP di TRIGGERcmd consente agli assistenti IA — Claude, ChatGPT o
qualsiasi strumento che parli il [Model Context Protocol](https://modelcontextprotocol.io)
— di vedere i tuoi comandi TRIGGERcmd ed eseguirli sui tuoi computer,
semplicemente conversando in linguaggio naturale. Ad esempio, puoi chiedere al
tuo assistente "Cosa puoi eseguire sul mio computer dell'ufficio?" oppure
"Spegni le luci del seminterrato", e lui troverà il comando TRIGGERcmd giusto
e lo attiverà per te.

È già attivo per ogni account TRIGGERcmd — non c'è nulla da installare sul tuo
computer per usarlo.

## Riferimento rapido

| | |
| --- | --- |
| URL del server | `https://www.triggercmd.com/mcp` |
| Transport | Streamable HTTP |
| Autenticazione | OAuth 2.1 (registrazione dinamica dei client e PKCE), oppure `Authorization: Bearer <il tuo token TRIGGERcmd>` |
| Strumenti | `list_commands`, `run_command`, `get_run_result`, più uno strumento `run_<computer>_<comando>` per ogni comando che ha una MCP Tool Description |

---

## Collegare un assistente IA

Ci sono due modi per collegarsi, a seconda di cosa supporta il tuo strumento
IA.

### Opzione 1 — HTTP Streamable (consigliata)

La maggior parte dei prodotti IA moderni che supportano "server MCP remoti" o
"connettori" (Claude.ai, ChatGPT, ecc.) può comunicare direttamente con
TRIGGERcmd via Internet. Quando il tuo strumento IA chiede un URL del server
MCP, fornisci:

```
https://www.triggercmd.com/mcp
```

Il server supporta l'OAuth2 standard, quindi quando lo aggiungi come
connettore, il tuo strumento IA aprirà automaticamente una pagina di
accesso/autorizzazione di TRIGGERcmd. Approvala una volta sola, e l'assistente
potrà quindi vedere ed eseguire i comandi del tuo account TRIGGERcmd.

#### Claude (claude.ai e Claude Desktop)

TRIGGERcmd è disponibile come connettore pronto all'uso — aggiungilo da
**https://claude.ai/directory/triggercmd** e accedi con il tuo account
TRIGGERcmd. Nessun URL o configurazione necessari.

Puoi anche aggiungerlo tu: vai su **Settings → Connectors → Add custom
connector** e inserisci `https://www.triggercmd.com/mcp` come URL.

#### Claude Code

Esegui questo in un terminale:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp
```

Poi avvia Claude Code, digita `/mcp`, scegli **triggercmd** e accedi. Aggiungi
`--scope user` al comando qui sopra per usare TRIGGERcmd in tutti i progetti
invece che solo in quello corrente.

#### ChatGPT

TRIGGERcmd è disponibile come app pronta all'uso — installala da
**https://chatgpt.com/apps/triggercmd/asdk_app_694c84d39cb881918c6d181ae69e33fc**
e accedi con il tuo account TRIGGERcmd. Nessun URL o configurazione necessari.

#### VS Code

Aggiungi questo a `.vscode/mcp.json` nel tuo progetto (oppure esegui **MCP: Add
Server** dalla tavolozza dei comandi), poi avvia il server e accedi quando
richiesto:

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

Aggiungi questo a `~/.cursor/mcp.json` (oppure a `.cursor/mcp.json` nel tuo progetto):

```json
{
  "mcpServers": {
    "triggercmd": {
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Altri strumenti IA

Usa `https://www.triggercmd.com/mcp` come URL del server, con il trasporto
"HTTP" o "Streamable HTTP". I dettagli OAuth sono pubblicati su
`https://www.triggercmd.com/.well-known/oauth-protected-resource/mcp`, quindi
la maggior parte degli strumenti li trova automaticamente.

### Usare il tuo token invece di accedere

Se il tuo strumento IA non può accedere con OAuth — ad esempio uno script, un
job di CI o un agente che gira senza browser — puoi inviare il tuo token
TRIGGERcmd in un'intestazione `Authorization`. Copia il token dalla pagina
[Instructions](https://www.triggercmd.com/user/computer/create).

Per Claude Code:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp \
  --header "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

Per altri strumenti, aggiungi l'intestazione `Authorization: Bearer <il tuo token>`
dove lo strumento permette di impostare intestazioni per un server MCP.

> **Tieni segreto il tuo token.** Dà accesso completo al tuo account TRIGGERcmd,
> compresa l'esecuzione di qualsiasi tuo comando. Non metterlo in file di
> configurazione che condividi o che salvi nel controllo di versione — usa
> invece una variabile d'ambiente. Se viene divulgato, usa **Revoke All Tokens**
> nella pagina [Token Usage](https://www.triggercmd.com/user/tokenusage) per
> invalidarlo (i tuoi agenti avranno poi bisogno del nuovo token). Accedere con
> OAuth è più sicuro quando il tuo strumento lo supporta.

### Opzione 2 — Server stdio locale

Se il tuo strumento IA supporta solo server MCP eseguiti localmente ("stdio"),
usa invece il progetto complementare:

**https://github.com/rvmey/triggercmd-mcp-stdio**

Funziona come un piccolo processo sul tuo computer, accede con il token del
tuo account TRIGGERcmd ed espone esattamente gli stessi strumenti descritti
qui sotto.

---

## Cosa può fare l'assistente una volta collegato

Una volta collegato, l'assistente ottiene l'accesso a strumenti limitati al tuo account TRIGGERcmd — può vedere ogni computer e comando che possiedi, attivarli per tuo conto e leggerne i risultati. Esistono quattro tipi di strumenti:

### `list_commands`

Chiede "quali comandi ho?". Restituisce ogni comando presente sui tuoi
computer, incluso:

- su quale computer si trova
- il suo nome
- la sua frase di attivazione vocale (se presente)
- la sua descrizione dello strumento MCP (se presente — vedi "Strumenti
  dinamici per comando" più sotto)

Il tuo assistente di solito chiama questo strumento per primo quando chiedi
qualcosa come "Quali comandi TRIGGERcmd ho?" oppure "Cosa posso eseguire sul
mio PC dell'ufficio?", così sa cosa è disponibile prima di fare qualsiasi
cosa.

### `run_command`

Lo strumento generico per "eseguire qualsiasi cosa". Funziona per
**qualsiasi** comando su **qualsiasi** dei tuoi computer, indipendentemente
dal fatto che quel comando abbia o meno una descrizione dello strumento MCP
configurata.

L'assistente compila:

- `computer` — il nome del computer a cui appartiene il comando
- `command` — il nome del comando da eseguire
- `parameters` *(facoltativo)* — testo aggiuntivo da passare, per i comandi
  che accettano parametri
- `timeoutSeconds` *(facoltativo)* — quanto attendere l'output del comando (vedi "Ricevere i risultati" più sotto)

In genere lo vedrai usato quando chiedi all'assistente di eseguire qualcosa
per nome, ad esempio "Esegui 'Buonanotte' sul mio PC della camera da letto"
oppure "Attiva Roku Play sul computer del soggiorno".

### Strumenti dinamici per comando

Per qualsiasi comando in cui hai compilato una **MCP Tool Description**,
TRIGGERcmd crea automaticamente uno strumento dedicato solo per quel comando,
chiamato qualcosa come `run_<computer>_<comando>` (in minuscolo, con spazi e
caratteri speciali trasformati in trattini bassi).

Ad esempio, un comando chiamato "Play Music" su un computer chiamato "Office
PC" appare all'assistente come uno strumento chiamato
`run_office_pc_play_music`, descritto usando il testo che hai inserito nella
sua MCP Tool Description — ad esempio, *"Riproduce la mia playlist di lavoro
attraverso le casse dell'ufficio."*

**Perché è utile:** dare a un comando il proprio strumento con una
descrizione chiara e specifica aiuta l'assistente a:

- trovare e scegliere rapidamente il comando *giusto*, invece di indovinare
  da un nome di comando breve o generico
- sapere come formattare eventuali parametri del comando, e quando usarli
- spiegarti, in linguaggio semplice, cosa sta per fare prima di eseguirlo

Se il comando ha anche **Allow Params** attivato, il suo strumento dinamico
accetta un valore opzionale `parameters`, proprio come `run_command`. Se
Allow Params è disattivato, lo strumento dinamico non accetta alcun input —
esegue semplicemente il comando. In entrambi i casi accetta un `timeoutSeconds` facoltativo, come `run_command`.

### `get_run_result`

Ottiene il risultato di un comando che era ancora in esecuzione quando l'assistente lo ha eseguito. L'assistente passa il `runId` ricevuto eseguendo il comando, e può aggiungere `timeoutSeconds` per attendere il risultato fino a 55 secondi. Dice all'assistente se il comando è terminato e, in tal caso, il suo output.

---

## Ricevere i risultati

Quando un comando ha **Return Output** attivo (o usa {{result}} nella sua **Voice/MCP Reply**), eseguirlo attende che il comando termini e dà all'assistente il suo risultato:

- ciò che il comando ha stampato (stdout)
- ciò che ha stampato su stderr, se presente, così l'assistente può vedere avvisi ed errori
- il suo codice di uscita, se non è riuscito

Vedi [Ottenere l'output di un comando](./it/Commands.md) per attivare Return Output. Questo [post del forum](https://www.triggercmd.com/forum/topic/3408/ai-mcp-responses-can-include-your-command-s-stdio-and-stdout) mostra un esempio.

Per impostazione predefinita, l'assistente attende fino a 15 secondi. Può chiedere di attendere di più con `timeoutSeconds`, fino a 55 secondi, o impostarlo a 0 per non attendere. Se il comando non è terminato in tempo, continua a essere eseguito, e l'assistente riceve un `runId` da passare a `get_run_result` per controllare più tardi. Così un comando lungo non blocca la conversazione.

Gli altri comandi non attendono: all'assistente viene detto che il comando è stato inviato, e riceve un `runId` con cui può controllare se il tuo computer lo ha avviato.

---

## Dare a uno dei tuoi comandi il proprio strumento

Per far apparire un comando agli assistenti IA come un proprio strumento con
nome dedicato:

1. Apri il comando nel GUI Command Editor dell'agente TRIGGERcmd (oppure
   modifica direttamente `commands.json` — vedi sotto).
2. Compila **MCP Tool Description** con una frase breve e chiara che descriva
   cosa fa il comando e/o quando dovrebbe essere usato — ad esempio "Spegne
   tutte le luci al piano interrato" oppure "Riavvia il server Plex."
3. *(Facoltativo)* Attiva **Allow Params** se il comando deve accettare del
   testo come parametro proveniente dall'assistente.
4. *(Facoltativo)* Attiva **Return Output** se l'assistente deve vedere ciò che il comando stampa.
5. Salva e lascia che l'agente si sincronizzi. Il tuo elenco di Comandi
   TRIGGERcmd mostrerà un'icona 🔧 accanto a qualsiasi comando che abbia una
   descrizione dello strumento MCP.

La prossima volta che un assistente elencherà i tuoi strumenti, vedrà uno
strumento dedicato per quel comando, descritto nel modo in cui lo hai scritto.

### Consigli per scrivere buone descrizioni

- Spiega *cosa* succede: "Accende le luci del seminterrato, oppure regola la
  luminosità. Il parametro può essere una percentuale di luminosità come 50",
  non semplicemente "Luci."
- Sii breve — una o due frasi sono più che sufficienti. L'assistente la legge
  ogni volta che decide se usare lo strumento.
- Tieni brevi anche i nomi del computer e del comando. Il nome dello strumento
  è formato da entrambi, e alcuni strumenti IA rifiutano nomi di strumenti più
  lunghi di 64 caratteri.

### Modificare direttamente commands.json

I tuoi comandi sono salvati sul tuo computer in `commands.json`, nella cartella
`.TRIGGERcmdData` della tua cartella utente. Un agente IA con accesso ai tuoi
file può aggiungere o modificare comandi lì. Ecco una voce con tutti i campi
relativi a MCP compilati:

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

- `trigger` è il nome del comando, e `mcpToolDescription` è la MCP Tool Description.
- I campi vero/falso sono stringhe: `"true"` o `"false"`.
- Il file è un array JSON di queste voci. Deve restare JSON valido — fanne un backup prima di modificarlo.
- L'agente rileva le modifiche e le sincronizza con il tuo account. Vedi [Comandi](./it/Commands.md) per cosa fa ogni campo.

---

## Note per gli agenti IA

Se sei un agente IA che usa questi strumenti, ecco come si comportano:

- **Inizia con `list_commands`.** Restituisce una riga per comando, ad esempio
  `**Office PC**: Play Music (voice: "music") 🔧 *Plays my work playlist*`.
  La parte 🔧 è la MCP Tool Description, se il comando ne ha una.
- **Passa i nomi esattamente come elencati.** `run_command` accetta i nomi di computer e comando mostrati da `list_commands`.
- **Risultati.** Eseguire un comando restituisce un risultato testuale che include un `runId` di 24 caratteri. Il risultato è segnato come errore (`isError`) quando il comando termina con un codice di uscita diverso da zero.
  - Se il comando restituisce output, ricevi il suo stdout, il suo stderr (se presente) e il suo codice di uscita (se è fallito).
  - Se non restituisce output, ti viene detto che è stato inviato. Usa `get_run_result` per verificare che il computer lo abbia avviato.
- **Comandi lunghi.** Se l'output non arriva entro `timeoutSeconds` (predefinito 15, massimo 55), il comando continua a essere eseguito. Chiama `get_run_result` con il `runId`; il suo `timeoutSeconds` è 0 per impostazione predefinita, quindi impostalo per attendere.
- **Computer offline.** Se `get_run_result` dice che l'agente non ha ancora confermato l'avvio del comando, probabilmente il computer è offline o il suo agente TRIGGERcmd non è in esecuzione.
- **Questi eseguono programmi reali.** I comandi possono spegnere computer, controllare dispositivi o eseguire qualsiasi script scritto dall'utente. Chiedi conferma all'utente prima di eseguire qualcosa di dirompente, a meno che non l'abbia chiesto chiaramente.

---

## Risoluzione dei problemi

- **L'accesso non riesce, o ricevi "401 Unauthorized"** — rimuovi il server dal tuo strumento IA e aggiungilo di nuovo per ripetere l'accesso. Se usi un token, verifica che sia valido e che venga inviato come `Authorization: Bearer <token>`.
- **Compaiono solo tre strumenti** — è normale finché non dai a un comando una MCP Tool Description. `run_command` esegue comunque qualsiasi comando.
- **Il comando non viene mai eseguito** — assicurati che il computer sia acceso e che il suo agente TRIGGERcmd sia in esecuzione e collegato all'account.
- **L'assistente non riceve alcun output** — attiva **Return Output** per il comando (agente versione 1.0.65 o successiva). Vedi [Ottenere l'output di un comando](./it/Commands.md).
- **Un nuovo comando non compare** — attendi che l'agente si sincronizzi, poi ricollegati o aggiorna gli strumenti nel tuo strumento IA. Alcuni strumenti caricano l'elenco degli strumenti solo al collegamento.
