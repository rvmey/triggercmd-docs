# TRIGGERcmd MCP-Server — Benutzerhandbuch

Der TRIGGERcmd-MCP-Server ermöglicht es KI-Assistenten — Claude, ChatGPT oder
jedem Tool, das das [Model Context Protocol](https://modelcontextprotocol.io)
spricht — Ihre TRIGGERcmd-Befehle zu sehen und sie auf Ihren Computern
auszuführen, einfach durch ein Gespräch in normaler Sprache. Sie können Ihren
Assistenten zum Beispiel fragen „Was kannst du auf meinem Büro-Computer
ausführen?" oder „Schalte die Lichter im Keller aus", und er sucht den
passenden TRIGGERcmd-Befehl heraus und löst ihn für Sie aus.

Er läuft bereits für jedes TRIGGERcmd-Konto — es gibt nichts, was Sie auf
Ihrem Computer installieren müssten, um ihn zu nutzen.

## Kurzübersicht

| | |
| --- | --- |
| Server-URL | `https://www.triggercmd.com/mcp` |
| Transport | Streamable HTTP |
| Authentifizierung | OAuth 2.1 (dynamische Client-Registrierung und PKCE) oder `Authorization: Bearer <Ihr TRIGGERcmd-Token>` |
| Tools | `list_commands`, `run_command`, `get_run_result` sowie ein `run_<computer>_<befehl>`-Tool für jeden Befehl mit einer MCP Tool Description |

---

## Einen KI-Assistenten verbinden

Es gibt zwei Möglichkeiten, sich zu verbinden, je nachdem, was Ihr KI-Tool
unterstützt.

### Option 1 — Streamable HTTP (empfohlen)

Die meisten modernen KI-Produkte, die „remote MCP-Server" oder „Connectors"
unterstützen (Claude.ai, ChatGPT usw.), können direkt über das Internet mit
TRIGGERcmd kommunizieren. Wenn Ihr KI-Tool nach einer MCP-Server-URL fragt,
geben Sie Folgendes ein:

```
https://www.triggercmd.com/mcp
```

Der Server unterstützt Standard-OAuth2. Wenn Sie ihn als Connector hinzufügen,
öffnet Ihr KI-Tool daher automatisch eine TRIGGERcmd-Anmelde-/
Autorisierungsseite. Bestätigen Sie diese einmal, und der Assistent kann
danach die Befehle Ihres TRIGGERcmd-Kontos sehen und ausführen.

#### Claude (claude.ai und Claude Desktop)

TRIGGERcmd ist als fertiger Connector verfügbar — fügen Sie ihn einfach unter
**https://claude.ai/directory/triggercmd** hinzu und melden Sie sich mit Ihrem
TRIGGERcmd-Konto an. Keine URL oder Einrichtung nötig.

Sie können ihn auch selbst hinzufügen: Gehen Sie zu **Settings → Connectors →
Add custom connector** und geben Sie `https://www.triggercmd.com/mcp` als URL ein.

#### Claude Code

Führen Sie dies in einem Terminal aus:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp
```

Starten Sie dann Claude Code, geben Sie `/mcp` ein, wählen Sie **triggercmd** und
melden Sie sich an. Fügen Sie dem Befehl oben `--scope user` hinzu, um TRIGGERcmd
in jedem Projekt statt nur im aktuellen zu verwenden.

#### ChatGPT

TRIGGERcmd ist als fertige App verfügbar — installieren Sie sie einfach unter
**https://chatgpt.com/apps/triggercmd/asdk_app_694c84d39cb881918c6d181ae69e33fc**
und melden Sie sich mit Ihrem TRIGGERcmd-Konto an. Keine URL oder Einrichtung nötig.

#### VS Code

Fügen Sie dies in `.vscode/mcp.json` in Ihrem Projekt ein (oder führen Sie
**MCP: Add Server** in der Befehlspalette aus), starten Sie dann den Server und
melden Sie sich an, wenn Sie dazu aufgefordert werden:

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

Fügen Sie dies in `~/.cursor/mcp.json` (oder `.cursor/mcp.json` in Ihrem Projekt) ein:

```json
{
  "mcpServers": {
    "triggercmd": {
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Andere KI-Tools

Verwenden Sie `https://www.triggercmd.com/mcp` als Server-URL mit dem Transport
„HTTP" oder „Streamable HTTP". Die OAuth-Details werden unter
`https://www.triggercmd.com/.well-known/oauth-protected-resource/mcp`
veröffentlicht, sodass die meisten Tools sie automatisch finden.

### Ihr Token statt einer Anmeldung verwenden

Wenn sich Ihr KI-Tool nicht per OAuth anmelden kann — zum Beispiel ein Skript,
ein CI-Job oder ein Agent ohne Browser —, können Sie stattdessen Ihr
TRIGGERcmd-Token in einem `Authorization`-Header senden. Kopieren Sie das Token
von der Seite [Instructions](https://www.triggercmd.com/user/computer/create).

Für Claude Code:

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp \
  --header "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

Für andere Tools fügen Sie den Header `Authorization: Bearer <Ihr Token>` dort
hinzu, wo das Tool Header für einen MCP-Server erlaubt.

> **Halten Sie Ihr Token geheim.** Es gewährt vollen Zugriff auf Ihr
> TRIGGERcmd-Konto, einschließlich der Ausführung all Ihrer Befehle. Legen Sie es
> nicht in Konfigurationsdateien ab, die Sie teilen oder in die
> Versionskontrolle einchecken — verwenden Sie stattdessen eine
> Umgebungsvariable. Falls es in falsche Hände gerät, machen Sie es mit
> **Revoke All Tokens** auf der Seite
> [Token Usage](https://www.triggercmd.com/user/tokenusage) ungültig (Ihre
> Agenten brauchen danach Ihr neues Token). Die Anmeldung per OAuth ist
> sicherer, wenn Ihr Tool sie unterstützt.

### Option 2 — Lokaler stdio-Server

Wenn Ihr KI-Tool nur lokal laufende („stdio")-MCP-Server unterstützt, verwenden
Sie stattdessen das Begleitprojekt:

**https://github.com/rvmey/triggercmd-mcp-stdio**

Es läuft als kleiner Prozess auf Ihrem eigenen Computer, meldet sich mit dem
Token Ihres TRIGGERcmd-Kontos an und stellt genau dieselben unten
beschriebenen Tools bereit.

---

## Was der Assistent nach der Verbindung tun kann

Sobald die Verbindung steht, erhält der Assistent Zugriff auf Tools, die auf Ihr TRIGGERcmd-Konto beschränkt sind — er kann jeden Computer und jeden Befehl sehen, den Sie haben, sie in Ihrem Namen auslösen und ihre Ergebnisse lesen. Es gibt vier Arten von Tools:

### `list_commands`

Fragt „Welche Befehle habe ich?". Es gibt jeden Befehl auf all Ihren Computern
zurück, einschließlich:

- auf welchem Computer er sich befindet
- seinen Namen
- seine Sprachauslösungsphrase (sofern vorhanden)
- seine MCP-Tool-Beschreibung (sofern vorhanden — siehe „Dynamische
  Befehls-Tools" unten)

Ihr Assistent ruft dies normalerweise zuerst auf, wenn Sie etwas fragen wie
„Welche TRIGGERcmd-Befehle habe ich?" oder „Was kann ich auf meinem Büro-PC
ausführen?", damit er weiß, was verfügbar ist, bevor er irgendetwas tut.

### `run_command`

Das Allzweck-Tool zum „Ausführen von allem". Es funktioniert für **jeden**
Befehl auf **jedem** Ihrer Computer, unabhängig davon, ob für diesen Befehl
eine MCP-Tool-Beschreibung eingerichtet ist.

Der Assistent füllt aus:

- `computer` — der Name des Computers, dem der Befehl gehört
- `command` — der Name des auszuführenden Befehls
- `parameters` *(optional)* — zusätzlicher Text, der mitgegeben wird, für
  Befehle, die Parameter akzeptieren
- `timeoutSeconds` *(optional)* — wie lange auf die Ausgabe des Befehls gewartet wird (siehe „Ergebnisse zurückerhalten“ unten)

Sie werden dies typischerweise verwendet sehen, wenn Sie den Assistenten
bitten, etwas namentlich auszuführen, z. B. „Führe 'Gute Nacht' auf meinem
Schlafzimmer-PC aus" oder „Löse Roku Play auf dem Wohnzimmer-Computer aus".

### Dynamische Tools pro Befehl

Für jeden Befehl, bei dem Sie eine **MCP Tool Description** ausgefüllt haben,
erstellt TRIGGERcmd automatisch ein eigenes Tool nur für diesen Befehl, das
etwa `run_<computer>_<befehl>` heißt (in Kleinbuchstaben, wobei Leerzeichen
und Sonderzeichen in Unterstriche umgewandelt werden).

Zum Beispiel erscheint ein Befehl namens „Play Music" auf einem Computer
namens „Office PC" dem Assistenten als Tool mit dem Namen
`run_office_pc_play_music`, beschrieben mit dem Text, den Sie in seine
MCP Tool Description eingegeben haben — zum Beispiel *„Spielt meine
Arbeits-Playlist über die Lautsprecher im Büro ab."*

**Warum das nützlich ist:** Wenn ein Befehl ein eigenes Tool mit einer
klaren, spezifischen Beschreibung erhält, hilft das dem Assistenten:

- den *richtigen* Befehl schnell zu finden und auszuwählen, statt anhand eines
  kurzen oder generischen Befehlsnamens zu raten
- zu wissen, wie Befehlsparameter formatiert werden sollen und wann sie zu
  verwenden sind
- Ihnen in einfacher Sprache zu erklären, was er gleich tun wird, bevor er es
  ausführt

Wenn der Befehl außerdem **Allow Params** aktiviert hat, akzeptiert sein
dynamisches Tool einen optionalen `parameters`-Wert, genau wie `run_command`.
Ist Allow Params deaktiviert, nimmt das dynamische Tool keine Eingabe entgegen
— es führt den Befehl einfach aus. In beiden Fällen akzeptiert es ein optionales `timeoutSeconds`, wie `run_command`.

### `get_run_result`

Ruft das Ergebnis eines Befehls ab, der noch lief, als der Assistent ihn ausgeführt hat. Der Assistent übergibt die `runId`, die er beim Ausführen des Befehls zurückbekommen hat, und kann mit `timeoutSeconds` bis zu 55 Sekunden auf das Ergebnis warten. Es teilt dem Assistenten mit, ob der Befehl fertig ist, und wenn ja, seine Ausgabe.

---

## Ergebnisse zurückerhalten

Wenn bei einem Befehl **Return Output** aktiviert ist (oder er {{result}} in seiner **Voice/MCP Reply** verwendet), wartet das Ausführen, bis der Befehl fertig ist, und gibt dem Assistenten sein Ergebnis:

- was der Befehl ausgegeben hat (stdout)
- was er auf stderr ausgegeben hat, falls etwas, damit der Assistent Warnungen und Fehler sehen kann
- seinen Exit-Code, falls er fehlgeschlagen ist

Unter [Die Ausgabe eines Befehls erhalten](./de/Commands.md) steht, wie Sie Return Output aktivieren. Ein Beispiel zeigt dieser [Forumsbeitrag](https://www.triggercmd.com/forum/topic/3408/ai-mcp-responses-can-include-your-command-s-stdio-and-stdout).

Standardmäßig wartet der Assistent bis zu 15 Sekunden. Mit `timeoutSeconds` kann er länger warten, bis zu 55 Sekunden, oder 0 angeben, um gar nicht zu warten. Ist der Befehl nicht rechtzeitig fertig, läuft er weiter, und der Assistent erhält eine `runId`, die er später an `get_run_result` übergeben kann. So hält ein lang laufender Befehl das Gespräch nicht auf.

Andere Befehle warten nicht: Der Assistent erfährt, dass der Befehl gesendet wurde, und erhält eine `runId`, mit der er prüfen kann, ob Ihr Computer ihn gestartet hat.

---

## Einem Ihrer Befehle ein eigenes Tool geben

So lassen Sie einen Befehl für KI-Assistenten als eigenes benanntes Tool
erscheinen:

1. Öffnen Sie den Befehl im GUI Command Editor des TRIGGERcmd-Agenten (oder
   bearbeiten Sie `commands.json` direkt — siehe unten).
2. Tragen Sie unter **MCP Tool Description** einen kurzen, klaren Satz ein,
   der beschreibt, was der Befehl tut und/oder wann er verwendet werden
   sollte — z. B. „Schaltet alle Lichter im Untergeschoss aus" oder „Startet
   den Plex-Server neu".
3. *(Optional)* Aktivieren Sie **Allow Params**, wenn der Befehl Text als
   Befehlsparameter vom Assistenten entgegennehmen soll.
4. *(Optional)* Aktivieren Sie **Return Output**, wenn der Assistent sehen soll, was der Befehl ausgibt.
5. Speichern Sie und lassen Sie den Agenten synchronisieren. Ihre
   TRIGGERcmd-Befehlsliste zeigt ein 🔧-Symbol neben jedem Befehl an, der eine
   MCP-Tool-Beschreibung hat.

Wenn ein Assistent das nächste Mal Ihre Tools auflistet, sieht er ein eigenes
Tool für diesen Befehl, beschrieben so, wie Sie es geschrieben haben.

### Tipps für gute Beschreibungen

- Sagen Sie, *was* passiert: „Schaltet die Lichter im Keller ein oder passt
  die Helligkeit an. Der Parameter kann ein Helligkeitsprozentsatz wie 50
  sein", nicht nur „Lichter".
- Halten Sie es kurz — ein oder zwei Sätze reichen völlig aus. Der Assistent
  liest sie jedes Mal, wenn er entscheidet, ob er das Tool verwenden soll.
- Halten Sie auch Computer- und Befehlsnamen kurz. Der Tool-Name wird aus
  beiden gebildet, und manche KI-Tools lehnen Tool-Namen mit mehr als 64
  Zeichen ab.

### commands.json direkt bearbeiten

Ihre Befehle werden auf Ihrem Computer in `commands.json` im Ordner
`.TRIGGERcmdData` in Ihrem Benutzerordner gespeichert. Ein KI-Agent mit Zugriff
auf Ihre Dateien kann dort Befehle hinzufügen oder bearbeiten. Hier ist ein
Eintrag, in dem alle MCP-relevanten Felder ausgefüllt sind:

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

- `trigger` ist der Name des Befehls, und `mcpToolDescription` ist die MCP Tool Description.
- Ja/Nein-Felder sind Zeichenketten: `"true"` oder `"false"`.
- Die Datei ist ein JSON-Array solcher Einträge. Sie muss gültiges JSON bleiben — sichern Sie sie vor dem Bearbeiten.
- Der Agent übernimmt Änderungen und synchronisiert sie mit Ihrem Konto. Unter [Befehle](./de/Commands.md) steht, was jedes Feld bewirkt.

---

## Hinweise für KI-Agenten

Wenn Sie ein KI-Agent sind, der diese Tools verwendet, verhalten sie sich so:

- **Beginnen Sie mit `list_commands`.** Es gibt eine Zeile pro Befehl zurück, etwa
  `**Office PC**: Play Music (voice: "music") 🔧 *Plays my work playlist*`.
  Der 🔧-Teil ist die MCP Tool Description, sofern der Befehl eine hat.
- **Übergeben Sie Namen genau wie aufgelistet.** `run_command` erwartet die Computer- und Befehlsnamen, die `list_commands` anzeigt.
- **Ergebnisse.** Das Ausführen eines Befehls liefert ein Textergebnis mit einer 24-stelligen `runId`. Das Ergebnis ist als Fehler markiert (`isError`), wenn der Befehl mit einem Exit-Code ungleich null endet.
  - Gibt der Befehl Ausgabe zurück, erhalten Sie sein stdout, sein stderr (falls vorhanden) und seinen Exit-Code (falls er fehlgeschlagen ist).
  - Gibt er keine Ausgabe zurück, erfahren Sie, dass er gesendet wurde. Prüfen Sie mit `get_run_result`, ob der Computer ihn gestartet hat.
- **Lang laufende Befehle.** Kommt die Ausgabe nicht innerhalb von `timeoutSeconds` (Standard 15, max. 55), läuft der Befehl weiter. Rufen Sie `get_run_result` mit der `runId` auf; dessen `timeoutSeconds` ist standardmäßig 0, setzen Sie es also, um zu warten.
- **Offline-Computer.** Meldet `get_run_result`, dass der Agent den Start des Befehls noch nicht bestätigt hat, ist der Computer wahrscheinlich offline oder sein TRIGGERcmd-Agent läuft nicht.
- **Hier laufen echte Programme.** Befehle können Computer herunterfahren, Geräte steuern oder beliebige Skripte des Benutzers ausführen. Fragen Sie beim Benutzer nach, bevor Sie etwas Störendes ausführen, sofern er nicht ausdrücklich darum gebeten hat.

---

## Fehlerbehebung

- **Die Anmeldung schlägt fehl oder Sie erhalten „401 Unauthorized"** — entfernen Sie den Server aus Ihrem KI-Tool und fügen Sie ihn erneut hinzu, um die Anmeldung zu wiederholen. Wenn Sie ein Token verwenden, prüfen Sie, ob es aktuell ist und als `Authorization: Bearer <Token>` gesendet wird.
- **Nur drei Tools werden angezeigt** — das ist normal, bis Sie einem Befehl eine MCP Tool Description geben. `run_command` führt trotzdem jeden Befehl aus.
- **Der Befehl wird nie ausgeführt** — stellen Sie sicher, dass der Computer eingeschaltet ist und sein TRIGGERcmd-Agent läuft und angemeldet ist.
- **Der Assistent erhält keine Ausgabe** — aktivieren Sie **Return Output** für den Befehl (Agent-Version 1.0.65 oder neuer). Siehe [Die Ausgabe eines Befehls erhalten](./de/Commands.md).
- **Ein neuer Befehl erscheint nicht** — warten Sie, bis der Agent synchronisiert hat, und verbinden Sie sich dann neu oder aktualisieren Sie die Tools in Ihrem KI-Tool. Manche Tools laden die Tool-Liste nur beim Verbinden.
