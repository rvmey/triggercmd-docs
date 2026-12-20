# Installazione su Linux (Ubuntu/Debian/Red Hat)

## Download

* [DEB per desktop Ubuntu/Debian (x86_64)](https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb): l'agente con interfaccia grafica e icona nell'area di notifica
* [DEB senza interfaccia grafica per server Ubuntu/Debian (qualsiasi architettura)](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb): senza interfaccia grafica, richiede solo Node.js
* [RPM per Red Hat/CentOS/Fedora (x86_64)](https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm)
* Immagine Docker: `rvmey/triggercmdagent` su Docker Hub (amd64 e arm64). Vedi [Docker](#docker).

Questi link scaricano sempre la versione più recente. Per Raspberry Pi, vedi la guida di [installazione su Raspberry Pi](./it/InstallRaspberryPi.md).

## Installazione su un desktop Ubuntu/Debian

Esegui questi comandi in un terminale come **utente normale** (non root):

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb
sudo apt install ./triggercmdagent_1.0.1_amd64.deb
```

Se il tuo sistema usa AppArmor, esegui prima questo:

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

Poi avvia l'agente:

```bash
triggercmdagent
```

Si aprirà una finestra. Accedi a [triggercmd.com](https://www.triggercmd.com), copia il tuo token dalla [pagina delle istruzioni](https://www.triggercmd.com/user/computer/create) e incollalo nel campo del token.

## Installazione su un server Ubuntu/Debian (senza interfaccia grafica)

Usa il pacchetto senza interfaccia grafica invece di quello per desktop. Installa anche il pacchetto Node.js della tua distribuzione, che serve all'agente.

```bash
sudo apt-get -y update
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

L'agente richiede Node.js 12 o successivo. Controlla con `node --version`. Le versioni più vecchie come Ubuntu 20.04 includono Node.js 10; in quel caso, installa una versione più recente da NodeSource:

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Poi avvia l'agente come **utente normale** (non root):

```bash
triggercmdagent
```

Accedi a [triggercmd.com](https://www.triggercmd.com), copia il tuo token dalla [pagina delle istruzioni](https://www.triggercmd.com/user/computer/create) e incollalo quando richiesto.

Per i server protetti, la [guida dell'agente senza interfaccia grafica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md) (in inglese) spiega come leggere il token da un file, partire senza comandi di esempio, disattivare i parametri e oscurare dati nell'output dei comandi.

## Verificare il download (facoltativo) :id=check-the-download-optional

Ogni pacchetto ha un checksum SHA-256, firmato con la chiave di rilascio di TRIGGERcmd. Per verificare un pacchetto scaricato, esegui questi comandi nella stessa cartella:

```bash
wget https://agents.triggercmd.com/SHA256SUMS https://agents.triggercmd.com/SHA256SUMS.asc https://agents.triggercmd.com/triggercmd-release-key.asc
sha256sum -c --ignore-missing SHA256SUMS
gpg --show-keys --with-fingerprint triggercmd-release-key.asc
gpg --import triggercmd-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

L'impronta della chiave deve essere `67CD 4CA4 E09C 6A33 FA7F  5DF1 A835 E22D 43FD C29E`, riportata anche su [GitHub](https://github.com/rvmey/TRIGGERcmd-Agent#linux-release-signing-key). L'ultimo comando deve mostrare `Good signature from "TRIGGERcmd Release Signing Key"`. gpg avvisa anche che la chiave non è certificata con una firma attendibile. È normale, perché hai controllato l'impronta tu stesso.

Per fissare una versione specifica dell'agente senza interfaccia grafica, scarica invece `triggercmdagent-headless_<version>_all.deb` con i relativi file `.sha256` e `.sha256.asc`. Questi file non vengono mai sostituiti. Vedi la [guida dell'agente senza interfaccia grafica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#download-and-verify) (in inglese).

## Installare il servizio in background

Il servizio in background mantiene l'agente in esecuzione dopo la disconnessione. Esegue l'agente come **root**, quindi anche i comandi vengono eseguiti come root. Per eseguire i comandi come utente normale, mantieni invece l'agente in esecuzione con quell'utente, oppure usa l'[immagine Docker](#docker).

### Desktop

Fai clic con il tasto destro sull'icona di TRIGGERcmd nell'area di notifica e seleziona **Servizio in background → Installa il servizio in background**.

### Server (pacchetto senza interfaccia grafica)

Prima ferma l'agente con **CTRL-C**, poi esegui:

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Gestione del servizio

Controlla se il servizio è in esecuzione:

```bash
systemctl status triggercmdagent
```

Rimuovi il servizio in background su un desktop:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/removedaemon.sh
```

Rimuovi il servizio in background su un server con il pacchetto senza interfaccia grafica:

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Installazione su Red Hat/CentOS/Fedora

```bash
sudo yum install wget -y
wget https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm
sudo rpm -i triggercmdagent-1.0.1.x86_64.rpm
```

Su un desktop, segui i passaggi precedenti per il token e il servizio in background sui desktop.

Su un server senza interfaccia grafica, installa Node.js, poi avvia l'agente in modalità console come **utente normale**:

```bash
sudo yum install nodejs -y
node /usr/lib/triggercmdagent/resources/app/src/agent.js --console
```

Incolla il tuo token quando richiesto, ferma l'agente con **CTRL-C**, poi installa il servizio in background:

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/installdaemon.sh
```

## Docker

L'immagine `rvmey/triggercmdagent` esegue l'agente senza interfaccia grafica in un container, su amd64 e arm64. Passa il tuo token dalla [pagina delle istruzioni](https://www.triggercmd.com/user/computer/create), un nome per il computer e i tuoi comandi:

```bash
docker run -d --name tcmd --restart unless-stopped \
  -v tcmd-data:/root/.TRIGGERcmdData \
  -e TOKEN=your-token \
  -e TCMD_COMPUTER_NAME=docker \
  -e COMMANDS='[{"trigger":"Status","command":"uptime","ground":"foreground","allowParams":"false"}]' \
  rvmey/triggercmdagent
```

I comandi vengono eseguiti all'interno del container. Conserva il volume `tcmd-data`, così il container resta lo stesso computer nel tuo account quando viene ricreato.

In produzione, la [guida dell'agente senza interfaccia grafica](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#docker-image) (in inglese) mostra come eseguirlo con un utente senza privilegi di root e un file system di sola lettura, tenere il token fuori da `docker inspect` con un secret montato e fissare l'immagine per versione o per digest.

## Verifica

1. Accedi a [triggercmd.com](https://www.triggercmd.com).
2. Fai clic su **View Triggers**. Dovresti vedere il tuo computer con alcuni comandi integrati.
3. Fai clic su **Trigger** accanto a un comando per provarlo.

## Video dimostrativo

[Installazione su Linux (video)](https://www.youtube.com/embed/Iv6ifjHyWF4 ':include :type=iframe width=100% height=400px')

## Prossimi passi

* [Aggiungi i tuoi comandi](./it/Commands.md)
* [Esegui i comandi da remoto](it/TriggerCommands.md)
