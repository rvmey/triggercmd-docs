# Installazione su Raspberry Pi

## Download

* [DEB per Raspberry Pi](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb)

Questo pacchetto funziona su tutti i modelli di Raspberry Pi. È un agente senza interfaccia grafica, e questo link scarica sempre la versione più recente.

## Installazione

Esegui questi comandi in un terminale o tramite SSH:

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

Questo installa anche il pacchetto Node.js di Raspberry Pi OS, che serve all'agente.

L'agente richiede Node.js 12 o successivo. Controlla con `node --version`. Raspberry Pi OS Buster e le versioni precedenti includono Node.js 10; in quel caso, installa una versione più recente da NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Per verificare prima il download, vedi [Verificare il download](./it/InstallLinux.md#check-the-download-optional) nella pagina di Linux.

## Configurare il token

Avvia l'agente come **utente normale** (non root):

```bash
triggercmdagent
```

1. Accedi a [triggercmd.com](https://www.triggercmd.com).
2. Copia il tuo token dalla [pagina delle istruzioni](https://www.triggercmd.com/user/computer/create).
3. Incollalo nel terminale quando richiesto.

## Avviare l'agente all'accesso (facoltativo) :id=start-the-agent-when-you-log-in-optional

Invece del servizio in background qui sotto, puoi avviare l'agente con il tuo utente a ogni accesso. I comandi vengono così eseguiti come te, non come root.

Ferma l'agente con **CTRL-C**, poi crea un servizio utente di systemd con lo stesso **utente normale**:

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

Ora l'agente si avvia all'accesso e si ferma alla disconnessione. Per tenerlo in esecuzione dopo la disconnessione e avviarlo all'accensione del Pi anche se nessuno accede, esegui:

```bash
sudo loginctl enable-linger $USER
```

Controllalo con `systemctl --user status triggercmdagent` e guarda il suo log con `journalctl --user -u triggercmdagent`. Per disattivarlo, esegui `systemctl --user disable --now triggercmdagent`.

## Installare il servizio in background

Il servizio in background mantiene l'agente in esecuzione dopo la disconnessione. Esegue l'agente come **root**, quindi anche i comandi vengono eseguiti come root. Per eseguire i comandi con il tuo utente, [avvia invece l'agente all'accesso](#start-the-agent-when-you-log-in-optional).

Ferma l'agente con **CTRL-C**, poi installa il servizio:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Gestione del servizio

Controlla se il servizio è in esecuzione:

```bash
systemctl status triggercmdagent
```

Rimuovi il servizio in background:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Docker

Su un Raspberry Pi OS a 64 bit, puoi anche eseguire l'agente in un container con l'immagine `rvmey/triggercmdagent`. Vedi [Docker](./it/InstallLinux.md#docker) nella pagina di Linux.

## Verifica

1. Accedi a [triggercmd.com](https://www.triggercmd.com).
2. Fai clic su **View Triggers**. Dovresti vedere il tuo Raspberry Pi con alcuni comandi integrati.
3. Fai clic su **Trigger** accanto a un comando per provarlo.

## Prossimi passi

* [Aggiungi i tuoi comandi](./it/Commands.md)
* [Esegui i comandi da remoto](it/TriggerCommands.md)
