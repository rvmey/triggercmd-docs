# Linux-Installation (Ubuntu/Debian/Red Hat)

## Download

* [DEB für Ubuntu/Debian-Desktops (x86_64)](https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb): der Agent mit GUI und Tray-Symbol
* [Headless-DEB für Ubuntu/Debian-Server (alle Architekturen)](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb): ohne GUI, benötigt nur Node.js
* [RPM für Red Hat/CentOS/Fedora (x86_64)](https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm)
* Docker-Image: `rvmey/triggercmdagent` auf Docker Hub (amd64 und arm64). Siehe [Docker](#docker).

Diese Links laden immer die neueste Version herunter. Für den Raspberry Pi siehe die Anleitung [Raspberry-Pi-Installation](./de/InstallRaspberryPi.md).

## Installation auf einem Ubuntu/Debian-Desktop

Führen Sie diese Befehle in einem Terminal als **normaler Benutzer** (nicht root) aus:

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb
sudo apt install ./triggercmdagent_1.0.1_amd64.deb
```

Wenn Ihr System AppArmor verwendet, führen Sie zuerst Folgendes aus:

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

Starten Sie dann den Agent:

```bash
triggercmdagent
```

Ein GUI-Fenster erscheint. Melden Sie sich bei [triggercmd.com](https://www.triggercmd.com) an, kopieren Sie Ihr Token von der [Anleitungsseite](https://www.triggercmd.com/user/computer/create) und fügen Sie es in die Token-Eingabeaufforderung ein.

## Installation auf einem Ubuntu/Debian-Server (ohne GUI)

Verwenden Sie das Headless-Paket statt des Desktop-Pakets. Es installiert auch das Node.js-Paket Ihrer Distribution, das der Agent benötigt.

```bash
sudo apt-get -y update
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

Der Agent benötigt Node.js 12 oder neuer. Prüfen Sie die Version mit `node --version`. Ältere Versionen wie Ubuntu 20.04 enthalten Node.js 10. Installieren Sie in diesem Fall eine neuere Version von NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Starten Sie dann den Agent als **normaler Benutzer** (nicht root):

```bash
triggercmdagent
```

Melden Sie sich bei [triggercmd.com](https://www.triggercmd.com) an, kopieren Sie Ihr Token von der [Anleitungsseite](https://www.triggercmd.com/user/computer/create) und fügen Sie es ein, wenn Sie dazu aufgefordert werden.

Für abgesicherte Server erklärt die [Headless-Agent-Anleitung](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md) (auf Englisch), wie Sie das Token aus einer Datei lesen, ohne Beispielbefehle starten, Parameter abschalten und Befehlsausgaben schwärzen.

## Download verifizieren (optional) :id=check-the-download-optional

Jedes Paket hat eine SHA-256-Prüfsumme, die mit dem TRIGGERcmd-Release-Schlüssel signiert ist. Um ein heruntergeladenes Paket zu prüfen, führen Sie diese Befehle im selben Ordner aus:

```bash
wget https://agents.triggercmd.com/SHA256SUMS https://agents.triggercmd.com/SHA256SUMS.asc https://agents.triggercmd.com/triggercmd-release-key.asc
sha256sum -c --ignore-missing SHA256SUMS
gpg --show-keys --with-fingerprint triggercmd-release-key.asc
gpg --import triggercmd-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

Der Fingerabdruck des Schlüssels muss `67CD 4CA4 E09C 6A33 FA7F  5DF1 A835 E22D 43FD C29E` lauten. Er ist auch auf [GitHub](https://github.com/rvmey/TRIGGERcmd-Agent#linux-release-signing-key) angegeben. Der letzte Befehl muss `Good signature from "TRIGGERcmd Release Signing Key"` ausgeben. gpg warnt außerdem, dass der Schlüssel nicht mit einer vertrauenswürdigen Signatur zertifiziert ist. Das ist zu erwarten, weil Sie den Fingerabdruck selbst geprüft haben.

Um eine bestimmte Version des Headless-Agents festzulegen, laden Sie stattdessen `triggercmdagent-headless_<version>_all.deb` mit den zugehörigen Dateien `.sha256` und `.sha256.asc` herunter. Diese Dateien werden nie ersetzt. Siehe die [Headless-Agent-Anleitung](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#download-and-verify) (auf Englisch).

## Hintergrunddienst installieren

Der Hintergrunddienst hält den Agent nach dem Abmelden am Laufen. Er führt den Agent als **root** aus, daher laufen auch die Befehle als root. Damit Befehle als normaler Benutzer laufen, lassen Sie den Agent stattdessen als dieser Benutzer laufen oder verwenden Sie das [Docker-Image](#docker).

### Desktop

Klicken Sie mit der rechten Maustaste auf das TRIGGERcmd-Tray-Symbol und wählen Sie **Hintergrunddienst → Installieren Sie den Hintergrunddienst**.

### Server (Headless-Paket)

Beenden Sie zuerst den Agent mit **STRG+C** und führen Sie dann Folgendes aus:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Dienstverwaltung

Prüfen, ob der Dienst läuft:

```bash
systemctl status triggercmdagent
```

Hintergrunddienst auf einem Desktop entfernen:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/removedaemon.sh
```

Hintergrunddienst auf einem Server mit dem Headless-Paket entfernen:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Installation unter Red Hat/CentOS/Fedora

```bash
sudo yum install wget -y
wget https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm
sudo rpm -i triggercmdagent-1.0.1.x86_64.rpm
```

Folgen Sie auf einem Desktop den obigen Schritten für Token und Hintergrunddienst auf Desktops.

Auf einem Server ohne GUI installieren Sie Node.js und starten dann den Agent im Konsolenmodus als **normaler Benutzer**:

```bash
sudo yum install nodejs -y
node /usr/lib/triggercmdagent/resources/app/src/agent.js --console
```

Fügen Sie Ihr Token ein, wenn Sie dazu aufgefordert werden, beenden Sie den Agent mit **STRG+C** und installieren Sie dann den Hintergrunddienst:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/installdaemon.sh
```

## Docker

Das Image `rvmey/triggercmdagent` führt den Headless-Agent in einem Container aus, auf amd64 und arm64. Übergeben Sie Ihr Token von der [Anleitungsseite](https://www.triggercmd.com/user/computer/create), einen Namen für den Computer und Ihre Befehle:

```bash
docker run -d --name tcmd --restart unless-stopped \
  -v tcmd-data:/root/.TRIGGERcmdData \
  -e TOKEN=your-token \
  -e TCMD_COMPUTER_NAME=docker \
  -e COMMANDS='[{"trigger":"Status","command":"uptime","ground":"foreground","allowParams":"false"}]' \
  rvmey/triggercmdagent
```

Die Befehle laufen im Container. Behalten Sie das Volume `tcmd-data`, damit der Container in Ihrem Konto derselbe Computer bleibt, wenn er neu erstellt wird.

Für den Produktivbetrieb zeigt die [Headless-Agent-Anleitung](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#docker-image) (auf Englisch), wie Sie den Container als Benutzer ohne root-Rechte mit schreibgeschütztem Dateisystem ausführen, das Token mit einem eingebundenen Secret aus `docker inspect` heraushalten und das Image per Version oder Digest festlegen.

## Testen

1. Melden Sie sich bei [triggercmd.com](https://www.triggercmd.com) an.
2. Klicken Sie auf **View Triggers**. Ihr Computer sollte mit einigen integrierten Befehlen aufgelistet sein.
3. Klicken Sie neben einem Befehl auf **Trigger**, um ihn zu testen.

## Video-Anleitung

[Linux-Installation (Video)](https://www.youtube.com/embed/Iv6ifjHyWF4 ':include :type=iframe width=100% height=400px')

## Nächste Schritte

* [Eigene Befehle hinzufügen](./de/Commands.md)
* [Befehle aus der Ferne auslösen](./de/TriggerCommands.md)
