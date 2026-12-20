# Installation sur Raspberry Pi

## Téléchargement

* [DEB pour Raspberry Pi](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb)

Ce paquet fonctionne sur tous les modèles de Raspberry Pi. C'est un agent sans interface graphique, et ce lien télécharge toujours la dernière version.

## Installation

Exécutez ces commandes dans un terminal ou par SSH :

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

Cela installe aussi le paquet Node.js de Raspberry Pi OS, dont l'agent a besoin.

L'agent nécessite Node.js 12 ou plus récent. Vérifiez avec `node --version`. Raspberry Pi OS Buster et les versions plus anciennes fournissent Node.js 10 ; dans ce cas, installez une version plus récente depuis NodeSource :

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Pour vérifier le téléchargement au préalable, consultez [Vérifier le téléchargement](./fr/InstallLinux.md#check-the-download-optional) sur la page Linux.

## Configurer le jeton

Lancez l'agent en tant qu'**utilisateur normal** (pas root) :

```bash
triggercmdagent
```

1. Connectez-vous à [triggercmd.com](https://www.triggercmd.com).
2. Copiez votre jeton depuis la [page d'instructions](https://www.triggercmd.com/user/computer/create).
3. Collez-le dans le terminal quand il vous est demandé.

## Démarrer l'agent à l'ouverture de session (facultatif) :id=start-the-agent-when-you-log-in-optional

Au lieu du service d'arrière-plan ci-dessous, vous pouvez démarrer l'agent sous votre propre utilisateur à chaque ouverture de session. Les commandes s'exécutent alors en votre nom, et non en tant que root.

Arrêtez l'agent avec **CTRL-C**, puis créez un service utilisateur systemd avec le même **utilisateur normal** :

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

L'agent démarre maintenant à l'ouverture de session et s'arrête à la déconnexion. Pour qu'il continue de tourner après la déconnexion et démarre avec le Pi même si personne ne se connecte, exécutez :

```bash
sudo loginctl enable-linger $USER
```

Vérifiez-le avec `systemctl --user status triggercmdagent` et consultez son journal avec `journalctl --user -u triggercmdagent`. Pour le désactiver, exécutez `systemctl --user disable --now triggercmdagent`.

## Installer le service d'arrière-plan

Le service d'arrière-plan maintient l'agent en marche après votre déconnexion. Il exécute l'agent en tant que **root**, donc les commandes s'exécutent aussi en tant que root. Pour que les commandes s'exécutent sous votre propre utilisateur, [démarrez plutôt l'agent à l'ouverture de session](#start-the-agent-when-you-log-in-optional).

Arrêtez l'agent avec **CTRL-C**, puis installez le service :

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Gestion du service

Vérifier si le service est en marche :

```bash
systemctl status triggercmdagent
```

Supprimer le service d'arrière-plan :

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Docker

Sur un Raspberry Pi OS 64 bits, vous pouvez aussi exécuter l'agent dans un conteneur avec l'image `rvmey/triggercmdagent`. Voir [Docker](./fr/InstallLinux.md#docker) sur la page Linux.

## Tester

1. Connectez-vous à [triggercmd.com](https://www.triggercmd.com).
2. Cliquez sur **View Triggers**. Votre Raspberry Pi doit apparaître avec quelques commandes intégrées.
3. Cliquez sur **Trigger** à côté d'une commande pour la tester.

## Étapes suivantes

* [Ajoutez vos propres commandes](./fr/Commands.md)
* [Déclenchez des commandes à distance](./fr/TriggerCommands.md)
