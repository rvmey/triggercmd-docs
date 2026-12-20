# Installation sous Linux (Ubuntu/Debian/Red Hat)

## Téléchargement

* [DEB pour les postes de travail Ubuntu/Debian (x86_64)](https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb) : l'agent avec interface graphique et icône dans la barre d'état
* [DEB sans interface graphique pour les serveurs Ubuntu/Debian (toutes architectures)](https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb) : sans interface graphique, nécessite seulement Node.js
* [RPM pour Red Hat/CentOS/Fedora (x86_64)](https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm)
* Image Docker : `rvmey/triggercmdagent` sur Docker Hub (amd64 et arm64). Voir [Docker](#docker).

Ces liens téléchargent toujours la dernière version. Pour le Raspberry Pi, consultez le guide d'[installation sur Raspberry Pi](./fr/InstallRaspberryPi.md).

## Installation sur un poste de travail Ubuntu/Debian

Exécutez ces commandes dans un terminal en tant qu'**utilisateur normal** (pas root) :

```bash
sudo apt-get -y update
sudo apt-get -y upgrade
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_amd64.deb
sudo apt install ./triggercmdagent_1.0.1_amd64.deb
```

Si votre système utilise AppArmor, exécutez d'abord ceci :

```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
```

Puis lancez l'agent :

```bash
triggercmdagent
```

Une fenêtre s'ouvre. Connectez-vous à [triggercmd.com](https://www.triggercmd.com), copiez votre jeton depuis la [page d'instructions](https://www.triggercmd.com/user/computer/create) et collez-le dans le champ du jeton.

## Installation sur un serveur Ubuntu/Debian (sans interface graphique)

Utilisez le paquet sans interface graphique au lieu du paquet pour poste de travail. Il installe aussi le paquet Node.js de votre distribution, dont l'agent a besoin.

```bash
sudo apt-get -y update
wget https://agents.triggercmd.com/triggercmdagent_1.0.1_all.deb
sudo apt install ./triggercmdagent_1.0.1_all.deb
```

L'agent nécessite Node.js 12 ou plus récent. Vérifiez avec `node --version`. Les anciennes versions comme Ubuntu 20.04 fournissent Node.js 10 ; dans ce cas, installez une version plus récente depuis NodeSource :

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs -y
```

Puis lancez l'agent en tant qu'**utilisateur normal** (pas root) :

```bash
triggercmdagent
```

Connectez-vous à [triggercmd.com](https://www.triggercmd.com), copiez votre jeton depuis la [page d'instructions](https://www.triggercmd.com/user/computer/create) et collez-le quand il vous est demandé.

Pour les serveurs sécurisés, le [guide de l'agent sans interface graphique](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md) (en anglais) explique comment lire le jeton depuis un fichier, démarrer sans commandes d'exemple, désactiver les paramètres et masquer des données dans la sortie des commandes.

## Vérifier le téléchargement (facultatif) :id=check-the-download-optional

Chaque paquet a une somme de contrôle SHA-256, signée avec la clé de publication de TRIGGERcmd. Pour vérifier un paquet téléchargé, exécutez ces commandes dans le même dossier :

```bash
wget https://agents.triggercmd.com/SHA256SUMS https://agents.triggercmd.com/SHA256SUMS.asc https://agents.triggercmd.com/triggercmd-release-key.asc
sha256sum -c --ignore-missing SHA256SUMS
gpg --show-keys --with-fingerprint triggercmd-release-key.asc
gpg --import triggercmd-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

L'empreinte de la clé doit être `67CD 4CA4 E09C 6A33 FA7F  5DF1 A835 E22D 43FD C29E`, également indiquée sur [GitHub](https://github.com/rvmey/TRIGGERcmd-Agent#linux-release-signing-key). La dernière commande doit afficher `Good signature from "TRIGGERcmd Release Signing Key"`. gpg avertit aussi que la clé n'est pas certifiée par une signature de confiance. C'est normal, puisque vous avez vérifié l'empreinte vous-même.

Pour fixer une version précise de l'agent sans interface graphique, téléchargez plutôt `triggercmdagent-headless_<version>_all.deb` avec ses fichiers `.sha256` et `.sha256.asc`. Ces fichiers ne sont jamais remplacés. Voir le [guide de l'agent sans interface graphique](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#download-and-verify) (en anglais).

## Installer le service d'arrière-plan

Le service d'arrière-plan maintient l'agent en marche après votre déconnexion. Il exécute l'agent en tant que **root**, donc les commandes s'exécutent aussi en tant que root. Pour que les commandes s'exécutent en tant qu'utilisateur normal, laissez plutôt l'agent tourner sous cet utilisateur, ou utilisez l'[image Docker](#docker).

### Poste de travail

Faites un clic droit sur l'icône TRIGGERcmd dans la barre d'état et sélectionnez **Service d'arrière-plan → Installer le service d'arrière-plan**.

### Serveur (paquet sans interface graphique)

Arrêtez d'abord l'agent avec **CTRL-C**, puis exécutez :

```bash
sudo sh /usr/share/triggercmdagent/app/src/installdaemon.sh
```

### Gestion du service

Vérifier si le service est en marche :

```bash
systemctl status triggercmdagent
```

Supprimer le service d'arrière-plan sur un poste de travail :

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/removedaemon.sh
```

Supprimer le service d'arrière-plan sur un serveur avec le paquet sans interface graphique :

```bash
sudo sh /usr/share/triggercmdagent/app/src/removedaemon.sh
```

## Installation sous Red Hat/CentOS/Fedora

```bash
sudo yum install wget -y
wget https://agents.triggercmd.com/triggercmdagent-1.0.1.x86_64.rpm
sudo rpm -i triggercmdagent-1.0.1.x86_64.rpm
```

Sur un poste de travail, suivez les étapes ci-dessus pour le jeton et le service d'arrière-plan sur poste de travail.

Sur un serveur sans interface graphique, installez Node.js, puis lancez l'agent en mode console en tant qu'**utilisateur normal** :

```bash
sudo yum install nodejs -y
node /usr/lib/triggercmdagent/resources/app/src/agent.js --console
```

Collez votre jeton quand il vous est demandé, arrêtez l'agent avec **CTRL-C**, puis installez le service d'arrière-plan :

```bash
sudo sh /usr/lib/triggercmdagent/resources/app/src/installdaemon.sh
```

## Docker

L'image `rvmey/triggercmdagent` exécute l'agent sans interface graphique dans un conteneur, sur amd64 et arm64. Indiquez votre jeton depuis la [page d'instructions](https://www.triggercmd.com/user/computer/create), un nom pour l'ordinateur et vos commandes :

```bash
docker run -d --name tcmd --restart unless-stopped \
  -v tcmd-data:/root/.TRIGGERcmdData \
  -e TOKEN=your-token \
  -e TCMD_COMPUTER_NAME=docker \
  -e COMMANDS='[{"trigger":"Status","command":"uptime","ground":"foreground","allowParams":"false"}]' \
  rvmey/triggercmdagent
```

Les commandes s'exécutent dans le conteneur. Conservez le volume `tcmd-data` pour que le conteneur reste le même ordinateur dans votre compte lorsqu'il est recréé.

En production, le [guide de l'agent sans interface graphique](https://github.com/rvmey/TRIGGERcmd-Agent/blob/master/HEADLESS.md#docker-image) (en anglais) montre comment l'exécuter avec un utilisateur sans droits root et un système de fichiers en lecture seule, garder le jeton hors de `docker inspect` avec un secret monté, et fixer l'image par version ou par digest.

## Tester

1. Connectez-vous à [triggercmd.com](https://www.triggercmd.com).
2. Cliquez sur **View Triggers**. Votre ordinateur doit apparaître avec quelques commandes intégrées.
3. Cliquez sur **Trigger** à côté d'une commande pour la tester.

## Vidéo explicative

[Installation sous Linux (vidéo)](https://www.youtube.com/embed/Iv6ifjHyWF4 ':include :type=iframe width=100% height=400px')

## Étapes suivantes

* [Ajoutez vos propres commandes](./fr/Commands.md)
* [Déclenchez des commandes à distance](./fr/TriggerCommands.md)
