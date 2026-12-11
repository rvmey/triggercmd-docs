## Creazione comandi

Il modo più semplice per aggiungere o modificare comandi è con l'editor GUI dei comandi mostrato di seguito.

![Editor GUI](./images/windows-command.png)

| Campo | commands.json | Descrizione |
| --- | --- | ----------- |
| Trigger | `trigger` | Il nome del tuo trigger |
| Command | `command` | Il comando che verrà eseguito quando attivato |
| Off Command | `offCommand` | Il comando che verrà eseguito quando il parametro è "off" (richiede che Allow Parameters sia attivo) |
| Ground | `ground` | Agente in primo piano o in background |
| Voice | `voice` | Cosa dirai ad Alexa o Google Assistant |
| Voice/MCP Reply | `voiceReply` | Le vecchie skill conversazionali di Alexa te lo ripetono, e MCP riceve il risultato se hai {{result}} in questo campo o attivi Return Output |
| Return Output | `returnOutput` | Se attivo, l'agente invia l'output del comando quando termina, così gli assistenti IA possono leggerlo — vedi **Ottenere l'output di un comando** più sotto |
| MCP Tool Description | `mcpToolDescription` | Indica all'assistente IA cosa fa questo comando e come utilizzare i suoi parametri — vedi [Server MCP](./it/MCPServer.md) |
| Allow Parameters | `allowParams` | Se consentire i parametri |
| Quote Parameters | `quoteParams` | Se attivo, i parametri vengono racchiusi tra virgolette in modo da essere passati come un'unica stringa anziché come parametri multipli |
| Icon | `icon` | Un'icona per il comando — scegline una dalla lista o incolla la tua |

In commands.json, i campi vero/falso sono stringhe: `"true"` o `"false"`.  Vedi [Modificare direttamente commands.json](./it/MCPServer.md) per una voce di esempio.

## Dettagli

Il campo **Trigger** è essenzialmente un nome per il tuo comando, ma Alexa e Google Assistant non usano questo nome. Usano il campo **Voice** per trovare il tuo trigger.

Il campo **Off Command** è disponibile solo quando **Allow Parameters** è attivo, poiché verrà eseguito solo se il parametro è "off".

Imposta **Ground** su background solo se hai installato l'agente in background. Puoi installare l'agente in background su Windows e Linux (incluso Raspberry Pi), ma non su Mac. L'agente in background si avvia all'accensione del computer anziché al login, quindi puoi usarlo per riavviare anche se non sei connesso.

Il campo **Voice/MCP Reply** è utilizzato dalle vecchie skill "conversazionali" di Alexa e da [MCP](./it/MCPServer.md). Le skill conversazionali di Alexa sono:
* [TRIGGERcmd](https://www.amazon.com/gp/product/B06XFN2TZN)
* [TRIGGER command](https://www.amazon.com/gp/product/B074TV61DK) 
* [TC](https://www.amazon.com/gp/product/B0BMGG4SHS).  

La skill/azione "[TRIGGERcmd Smart Home](https://www.amazon.com/gp/product/B07P1MMFRP)" **non** utilizza il campo **Voice/MCP Reply**.

Il campo **Voice/MCP Reply** può includere i segnaposto {{trigger}}, {{computer}} e [{{result}}](https://www.triggercmd.com/forum/topic/422/have-alexa-or-google-assistant-say-the-result-of-a-command). Il segnaposto {{result}} è dove Alexa dice il risultato del tuo comando, e dove MCP riceve il risultato del tuo comando.  Il risultato arriva da **Return Output** o dallo script SendResult, entrambi descritti più sotto.

Per maggiore sicurezza, i tuoi comandi **non** sono archiviati nel cloud. Sono archiviati solo sul tuo computer in un file chiamato commands.json. Puoi trovarlo nella cartella .TRIGGERcmdData nella cartella home del tuo utente. Potresti voler fare un backup nel caso in cui il tuo disco rigido si guasti.

## Ottenere l'output di un comando

Ci sono due modi per inviare il risultato di un comando a TRIGGERcmd, così un assistente IA che usa [MCP](./it/MCPServer.md) può leggerlo, o Alexa può dirlo con {{result}}.

### Return Output

Imposta **Return Output** su true, e l'agente invia ciò che il comando stampa quando termina.  Non devi modificare il tuo script.  Serve la versione 1.0.65 dell'agente o successiva.

* Ciò che il comando stampa sull'output standard (stdout) è il risultato.  Se stampa più di 16 KB, vengono inviati gli ultimi 16 KB.
* Ciò che stampa sullo standard error (stderr) viene inviato separatamente, così l'assistente IA può vedere avvisi ed errori.  Vengono inviati gli ultimi 8 KB.  Il {{result}} di Alexa usa solo stdout.
* Viene inviato anche il codice di uscita del comando.

In commands.json, è il campo `"returnOutput": "true"`.

### Lo script SendResult

Per inviare invece un valore specifico come risultato, chiama lo script SendResult alla fine del tuo script.  L'agente lo mette nella tua cartella .TRIGGERcmdData.

Windows:
```
%USERPROFILE%\.TRIGGERcmdData\SendResult.bat "Questo è il risultato del mio comando."
```

Mac e Linux:
```
sh ~/.TRIGGERcmdData/sendresult.sh "Questo è il risultato del mio comando."
```

L'agente copia lo script SendResult nella tua cartella .TRIGGERcmdData solo se non c'è già.  Se la tua copia proviene da un agente più vecchio, funziona ancora, ma non invia l'ID di esecuzione, quindi se lo stesso comando viene eseguito più volte contemporaneamente, un risultato può finire all'esecuzione sbagliata.  Per avere il nuovo script, elimina la tua copia e riavvia l'agente.

### Variabili d'ambiente

L'agente imposta queste variabili d'ambiente per ogni comando che esegue:

| Variabile | Valore |
| --- | ----------- |
| TCMD_COMPUTER_ID | L'ID del tuo computer |
| TCMD_COMMAND_ID | L'ID del comando |
| TCMD_RUN_ID | L'ID di questa esecuzione del comando, così il suo risultato torna alla richiesta che l'ha eseguito |
