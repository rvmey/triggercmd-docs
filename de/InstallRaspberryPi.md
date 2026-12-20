# Raspberry-Pi-Installation

## Download

* [DEB für Raspberry Pi](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb)

Dieses Paket funktioniert auf allen Raspberry-Pi-Modellen. Es ist ein Headless-Agent (ohne GUI), und dieser Link lädt immer die neueste Version herunter.

## Installation

Führen Sie diese Befehle in einem Terminal oder über SSH aus:

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

Dabei wird auch das Node.js-Paket von Raspberry Pi OS installiert, das der Agent benötigt.

Der Agent benötigt Node.js 12 oder neuer. Prüfen Sie die Version mit `node --version`. Raspberry Pi OS Buster und älter enthalten Node.js 10. Installieren Sie in diesem Fall eine neuere Version von NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Wie Sie den Download vorher prüfen, steht unter [Download verifizieren](./de/InstallLinux.md#check-the-download-optional) auf der Linux-Seite.

## Token einrichten

Starten Sie den Agent als **normaler Benutzer** (nicht root):

```bash
triggercmdagent
```

1. Melden Sie sich bei [triggercmd.com](https://www.triggercmd.com) an.
2. Kopieren Sie Ihr Token von der [Anleitungsseite](https://www.triggercmd.com/user/computer/create).
3. Fügen Sie es im Terminal ein, wenn Sie dazu aufgefordert werden.

## Agent bei der Anmeldung starten (optional) :id=start-the-agent-when-you-log-in-optional

Statt den Hintergrunddienst unten zu verwenden, können Sie den Agent bei jeder Anmeldung unter Ihrem eigenen Benutzer starten. Die Befehle laufen dann als Sie, nicht als root.

Beenden Sie den Agent mit **STRG+C** und erstellen Sie dann als derselbe **normale Benutzer** einen systemd-Benutzerdienst:

```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/triggercmdagent.service <<'EOF'
[Unit]
Description=TRIGGERcmd agent

[Service]
ExecStart=/usr/bin/triggercmdagent
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now triggercmdagent
```

Der Agent startet jetzt bei der Anmeldung und stoppt bei der Abmeldung. Damit er nach der Abmeldung weiterläuft und beim Hochfahren des Pi startet, auch wenn sich niemand anmeldet, führen Sie Folgendes aus:

```bash
sudo loginctl enable-linger $USER
```

Prüfen Sie ihn mit `systemctl --user status triggercmdagent` und sehen Sie sein Protokoll mit `journalctl --user -u triggercmdagent`. Zum Abschalten führen Sie `systemctl --user disable --now triggercmdagent` aus.

## Hintergrunddienst installieren

Der Hintergrunddienst hält den Agent nach dem Abmelden am Laufen. Er führt den Agent als **root** aus, daher laufen auch die Befehle als root. Damit Befehle als Ihr eigener Benutzer laufen, [starten Sie den Agent stattdessen bei der Anmeldung](#start-the-agent-when-you-log-in-optional).

Beenden Sie den Agent mit **STRG+C** und installieren Sie dann den Dienst:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Dienstverwaltung

Prüfen, ob der Dienst läuft:

```bash
systemctl status triggercmdagent
```

Hintergrunddienst entfernen:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Docker

Unter einem 64-Bit-Raspberry-Pi-OS können Sie den Agent stattdessen in einem Container mit dem Image `rvmey/triggercmdagent` ausführen. Siehe [Docker](./de/InstallLinux.md#docker) auf der Linux-Seite.

## Testen

1. Melden Sie sich bei [triggercmd.com](https://www.triggercmd.com) an.
2. Klicken Sie auf **View Triggers**. Ihr Raspberry Pi sollte mit einigen integrierten Befehlen aufgelistet sein.
3. Klicken Sie neben einem Befehl auf **Trigger**, um ihn zu testen.

## Nächste Schritte

* [Eigene Befehle hinzufügen](./de/Commands.md)
* [Befehle aus der Ferne auslösen](./de/TriggerCommands.md)
