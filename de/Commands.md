## Befehle erstellen

Der einfachste Weg, Befehle hinzuzufügen oder zu bearbeiten, ist mit dem GUI-Befehlseditor, der unten gezeigt wird.

![GUI-Editor](./images/windows-command.png)

| Feld | commands.json | Beschreibung |
| --- | --- | ----------- |
| Trigger | `trigger` | Der Name Ihres Triggers |
| Command | `command` | Der Befehl, der beim Auslösen ausgeführt wird |
| Off Command | `offCommand` | Der Befehl, der ausgeführt wird, wenn "off" als Parameter übergeben wird (erfordert, dass Allow Parameters aktiviert ist) |
| Ground | `ground` | Vordergrund- oder Hintergrund-Agent |
| Voice | `voice` | Was Sie zu Alexa oder Google Assistant sagen |
| Voice/MCP Reply | `voiceReply` | Die alten konversationellen Alexa-Skills sagen dies zurück, und MCP empfängt das Ergebnis, wenn Sie {{result}} in diesem Feld haben oder Return Output aktivieren |
| Return Output | `returnOutput` | Wenn aktiviert, sendet der Agent die Ausgabe des Befehls zurück, wenn er fertig ist, damit KI-Assistenten sie lesen können — siehe **Die Ausgabe eines Befehls erhalten** unten |
| MCP Tool Description | `mcpToolDescription` | Teilt dem KI-Assistenten mit, was dieser Befehl tut und wie seine Parameter verwendet werden — siehe [MCP-Server](./de/MCPServer.md) |
| Allow Parameters | `allowParams` | Ob Parameter erlaubt sind |
| Quote Parameters | `quoteParams` | Wenn aktiviert, werden Parameter in Anführungszeichen gesetzt, sodass sie als eine einzelne Zeichenkette statt als mehrere Parameter übergeben werden |
| Icon | `icon` | Ein Symbol für den Befehl — wählen Sie eines aus der Liste oder fügen Sie Ihr eigenes ein |

In commands.json sind Ja/Nein-Felder Zeichenketten: `"true"` oder `"false"`.  Ein Beispieleintrag steht unter [commands.json direkt bearbeiten](./de/MCPServer.md).

## Details

Das Feld **Trigger** ist im Grunde ein Name für Ihren Befehl, aber Alexa und Google Assistant verwenden diesen Namen nicht. Sie verwenden das Feld **Voice**, um Ihren Trigger zu finden.

Das Feld **Off Command** ist nur verfügbar, wenn **Allow Parameters** aktiviert ist, da es nur ausgeführt wird, wenn der Parameter "off" ist.

Setzen Sie **Ground** nur auf Hintergrund, wenn Sie den Hintergrund-Agenten installiert haben. Sie können den Hintergrund-Agenten unter Windows und Linux (einschließlich Raspberry Pi) installieren, aber nicht auf dem Mac. Der Hintergrund-Agent startet beim Hochfahren des Computers, anstatt beim Anmelden, sodass Sie ihn zum Neustarten verwenden können, auch wenn Sie nicht angemeldet sind.

Das Feld **Voice/MCP Reply** wird von den alten "konversationellen" Alexa-Skills und von [MCP](./de/MCPServer.md) verwendet. Die konversationellen Alexa-Skills sind:
* [TRIGGERcmd](https://www.amazon.com/gp/product/B06XFN2TZN)
* [TRIGGER command](https://www.amazon.com/gp/product/B074TV61DK) 
* [TC](https://www.amazon.com/gp/product/B0BMGG4SHS).  

Der "[TRIGGERcmd Smart Home](https://www.amazon.com/gp/product/B07P1MMFRP)" Skill/Aktion verwendet das Feld **Voice/MCP Reply** **nicht**.

Das Feld **Voice/MCP Reply** kann die Platzhalter {{trigger}}, {{computer}} und [{{result}}](https://www.triggercmd.com/forum/topic/422/have-alexa-or-google-assistant-say-the-result-of-a-command) enthalten. Der Platzhalter {{result}} ist der Ort, an dem Alexa das Ergebnis Ihres Befehls sagt, und wo MCP das Ergebnis Ihres Befehls empfängt.  Das Ergebnis stammt von **Return Output** oder vom SendResult-Skript, die beide unten beschrieben sind.

Aus Sicherheitsgründen werden Ihre Befehle **nicht** in der Cloud gespeichert. Sie werden nur auf Ihrem Computer in einer Datei namens commands.json gespeichert. Sie finden sie in Ihrem .TRIGGERcmdData-Ordner in Ihrem Benutzer-Home-Ordner. Sie sollten eine Sicherungskopie erstellen, falls Ihre Festplatte ausfällt.

## Die Ausgabe eines Befehls erhalten

Es gibt zwei Möglichkeiten, das Ergebnis eines Befehls an TRIGGERcmd zurückzusenden, damit ein KI-Assistent es über [MCP](./de/MCPServer.md) lesen oder Alexa es mit {{result}} sagen kann.

### Return Output

Setzen Sie **Return Output** auf true, und der Agent sendet zurück, was der Befehl ausgibt, wenn er fertig ist.  Sie müssen Ihr Skript nicht ändern.  Dafür ist die Agent-Version 1.0.65 oder neuer erforderlich.

* Was der Befehl auf die Standardausgabe (stdout) schreibt, ist das Ergebnis.  Bei mehr als 16 KB werden die letzten 16 KB gesendet.
* Was er auf die Standardfehlerausgabe (stderr) schreibt, wird separat gesendet, damit der KI-Assistent Warnungen und Fehler sehen kann.  Die letzten 8 KB werden gesendet.  Alexas {{result}} verwendet nur stdout.
* Der Exit-Code des Befehls wird ebenfalls gesendet.

In commands.json ist das das Feld `"returnOutput": "true"`.

### Das SendResult-Skript

Um stattdessen einen bestimmten Wert als Ergebnis zu senden, rufen Sie am Ende Ihres Skripts das SendResult-Skript auf.  Der Agent legt es in Ihrem .TRIGGERcmdData-Ordner ab.

Windows:
```
%USERPROFILE%\.TRIGGERcmdData\SendResult.bat "Dies ist das Ergebnis meines Befehls."
```

Mac und Linux:
```
sh ~/.TRIGGERcmdData/sendresult.sh "Dies ist das Ergebnis meines Befehls."
```

Der Agent kopiert das SendResult-Skript nur dann in Ihren .TRIGGERcmdData-Ordner, wenn es dort noch nicht vorhanden ist.  Wenn Ihre Kopie von einem älteren Agenten stammt, funktioniert sie weiterhin, sendet aber keine Run-ID.  Wenn derselbe Befehl mehrmals gleichzeitig läuft, kann ein Ergebnis deshalb beim falschen Lauf landen.  Um das neue Skript zu erhalten, löschen Sie Ihre Kopie und starten Sie den Agenten neu.

### Umgebungsvariablen

Der Agent setzt diese Umgebungsvariablen für jeden Befehl, den er ausführt:

| Variable | Wert |
| --- | ----------- |
| TCMD_COMPUTER_ID | Die ID Ihres Computers |
| TCMD_COMMAND_ID | Die ID des Befehls |
| TCMD_RUN_ID | Die ID dieses Laufs des Befehls, damit sein Ergebnis an die Anfrage zurückgeht, die ihn ausgeführt hat |
