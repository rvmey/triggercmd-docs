## Création de commandes

La façon la plus simple d'ajouter ou de modifier des commandes est d'utiliser l'éditeur de commandes GUI illustré ci-dessous.

![Éditeur GUI](./images/windows-command.png)

| Champ | commands.json | Description |
| --- | --- | ----------- |
| Trigger | `trigger` | Le nom de votre déclencheur |
| Command | `command` | La commande qui sera exécutée lors du déclenchement |
| Off Command | `offCommand` | La commande qui sera exécutée lorsque le paramètre est "off" (nécessite que Allow Parameters soit activé) |
| Ground | `ground` | Agent en premier plan ou en arrière-plan |
| Voice | `voice` | Ce que vous direz à Alexa ou Google Assistant |
| Voice/MCP Reply | `voiceReply` | Les anciennes skills Alexa conversationnelles vous répondent avec ce texte, et MCP reçoit le résultat si vous mettez {{result}} dans ce champ ou activez Return Output |
| Return Output | `returnOutput` | Si activé, l'agent renvoie la sortie de la commande quand elle se termine, pour que les assistants IA puissent la lire — voir **Obtenir la sortie d'une commande** ci-dessous |
| MCP Tool Description | `mcpToolDescription` | Indique à l'assistant IA ce que fait cette commande et comment utiliser ses paramètres — voir [Serveur MCP](./fr/MCPServer.md) |
| Allow Parameters | `allowParams` | Autoriser ou non les paramètres |
| Quote Parameters | `quoteParams` | Si activé, les paramètres sont entourés de guillemets pour être transmis comme une seule chaîne au lieu de plusieurs paramètres |
| Icon | `icon` | Une icône pour la commande — choisissez-en une dans la liste ou collez la vôtre |

Dans commands.json, les champs vrai/faux sont des chaînes : `"true"` ou `"false"`.  Voir [Modifier commands.json directement](./fr/MCPServer.md) pour un exemple d'entrée.

## Détails

Le champ **Trigger** est essentiellement un nom pour votre commande, mais Alexa et Google Assistant n'utilisent pas ce nom. Ils utilisent le champ **Voice** pour trouver votre déclencheur.

Le champ **Off Command** n'est disponible que lorsque **Allow Parameters** est activé, car il ne s'exécute que si le paramètre est "off".

Ne définissez **Ground** sur arrière-plan que si vous avez installé l'agent en arrière-plan. Vous pouvez installer l'agent en arrière-plan sur Windows et Linux (y compris Raspberry Pi), mais pas sur Mac. L'agent en arrière-plan démarre au démarrage de votre ordinateur plutôt qu'à la connexion, vous pouvez donc l'utiliser pour redémarrer même si vous n'êtes pas connecté.

Le champ **Voice/MCP Reply** est utilisé par les anciennes skills "conversationnelles" d'Alexa et par [MCP](./fr/MCPServer.md). Les skills conversationnelles d'Alexa sont :
* [TRIGGERcmd](https://www.amazon.com/gp/product/B06XFN2TZN)
* [TRIGGER command](https://www.amazon.com/gp/product/B074TV61DK) 
* [TC](https://www.amazon.com/gp/product/B0BMGG4SHS).  

La skill/action "[TRIGGERcmd Smart Home](https://www.amazon.com/gp/product/B07P1MMFRP)" n'utilise **pas** le champ **Voice/MCP Reply**.

Le champ **Voice/MCP Reply** peut inclure les marqueurs {{trigger}}, {{computer}} et [{{result}}](https://www.triggercmd.com/forum/topic/422/have-alexa-or-google-assistant-say-the-result-of-a-command). Le marqueur {{result}} est l'endroit où Alexa dit le résultat de votre commande, et où MCP reçoit le résultat de votre commande.  Le résultat provient de **Return Output** ou du script SendResult, tous deux décrits ci-dessous.

Pour plus de sécurité, vos commandes ne sont **pas** stockées dans le cloud. Elles sont uniquement stockées sur votre ordinateur dans un fichier appelé commands.json. Vous le trouverez dans votre dossier .TRIGGERcmdData dans le dossier personnel de votre utilisateur. Vous devriez en faire une sauvegarde au cas où votre disque dur tomberait en panne.

## Obtenir la sortie d'une commande

Il y a deux façons de renvoyer le résultat d'une commande à TRIGGERcmd, pour qu'un assistant IA utilisant [MCP](./fr/MCPServer.md) puisse le lire, ou qu'Alexa puisse le dire avec {{result}}.

### Return Output

Mettez **Return Output** à true, et l'agent renvoie ce que la commande affiche quand elle se termine.  Vous n'avez pas besoin de modifier votre script.  Cela nécessite la version 1.0.65 de l'agent ou une version plus récente.

* Ce que la commande écrit sur la sortie standard (stdout) est le résultat.  Si elle écrit plus de 16 Ko, les 16 derniers Ko sont envoyés.
* Ce qu'elle écrit sur la sortie d'erreur (stderr) est envoyé séparément, pour que l'assistant IA puisse voir les avertissements et les erreurs.  Les 8 derniers Ko sont envoyés.  Le {{result}} d'Alexa n'utilise que stdout.
* Le code de sortie de la commande est aussi envoyé.

Dans commands.json, c'est le champ `"returnOutput": "true"`.

### Le script SendResult

Pour envoyer plutôt une valeur précise comme résultat, appelez le script SendResult à la fin de votre script.  L'agent le place dans votre dossier .TRIGGERcmdData.

Windows :
```
%USERPROFILE%\.TRIGGERcmdData\SendResult.bat "Voici le résultat de ma commande."
```

Mac et Linux :
```
sh ~/.TRIGGERcmdData/sendresult.sh "Voici le résultat de ma commande."
```

L'agent ne copie le script SendResult dans votre dossier .TRIGGERcmdData que s'il n'y est pas encore.  Si votre copie vient d'un ancien agent, elle fonctionne toujours, mais elle n'envoie pas l'identifiant d'exécution : si la même commande s'exécute plusieurs fois en même temps, un résultat peut aller à la mauvaise exécution.  Pour obtenir le nouveau script, supprimez votre copie et redémarrez l'agent.

### Variables d'environnement

L'agent définit ces variables d'environnement pour chaque commande qu'il exécute :

| Variable | Valeur |
| --- | ----------- |
| TCMD_COMPUTER_ID | L'identifiant de votre ordinateur |
| TCMD_COMMAND_ID | L'identifiant de la commande |
| TCMD_RUN_ID | L'identifiant de cette exécution de la commande, pour que son résultat revienne à la demande qui l'a lancée |
