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

## Installare il servizio in background

Il servizio in background mantiene l'agente in esecuzione dopo la disconnessione. Esegue l'agente come **root**, quindi anche i comandi vengono eseguiti come root.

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
