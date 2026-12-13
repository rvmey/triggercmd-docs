# Serveur MCP TRIGGERcmd — Guide de l'utilisateur

Le serveur MCP de TRIGGERcmd permet aux assistants IA — Claude, ChatGPT, ou
tout outil qui parle le [Model Context Protocol](https://modelcontextprotocol.io) —
de voir vos commandes TRIGGERcmd et de les exécuter sur vos ordinateurs,
simplement en discutant en langage courant. Par exemple, vous pouvez demander
à votre assistant « Que peux-tu exécuter sur mon ordinateur de bureau ? » ou
« Éteins les lumières du sous-sol », et il trouvera la bonne commande
TRIGGERcmd et la déclenchera pour vous.

Il fonctionne déjà pour chaque compte TRIGGERcmd — il n'y a rien à installer
sur votre ordinateur pour l'utiliser.

## Référence rapide

| | |
| --- | --- |
| URL du serveur | `https://www.triggercmd.com/mcp` |
| Transport | Streamable HTTP |
| Authentification | OAuth 2.1 (enregistrement dynamique des clients et PKCE), ou `Authorization: Bearer <votre token TRIGGERcmd>` |
| Outils | `list_commands`, `run_command`, `get_run_result`, plus un outil `run_<ordinateur>_<commande>` pour chaque commande qui a une MCP Tool Description |

---

## Connecter un assistant IA

Il existe deux façons de se connecter, selon ce que prend en charge votre
outil IA.

### Option 1 — HTTP Streamable (recommandée)

La plupart des produits IA modernes qui prennent en charge les « serveurs MCP
distants » ou les « connecteurs » (Claude.ai, ChatGPT, etc.) peuvent
communiquer directement avec TRIGGERcmd via Internet. Lorsque votre outil IA
vous demande une URL de serveur MCP, indiquez :

```
https://www.triggercmd.com/mcp
```

Le serveur prend en charge OAuth2 standard, donc lorsque vous l'ajoutez comme
connecteur, votre outil IA ouvrira automatiquement une page de
connexion/autorisation TRIGGERcmd. Approuvez-la une fois, et l'assistant
pourra alors voir et exécuter les commandes de votre compte TRIGGERcmd.

#### Claude (claude.ai et Claude Desktop)

TRIGGERcmd est disponible sous forme de connecteur prêt à l'emploi — ajoutez-le
simplement depuis **https://claude.ai/directory/triggercmd** et connectez-vous
avec votre compte TRIGGERcmd. Aucune URL ni configuration nécessaire.

Vous pouvez aussi l'ajouter vous-même : allez dans **Settings → Connectors → Add
custom connector** et saisissez `https://www.triggercmd.com/mcp` comme URL.

#### Claude Code

Exécutez ceci dans un terminal :

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp
```

Lancez ensuite Claude Code, tapez `/mcp`, choisissez **triggercmd** et
connectez-vous. Ajoutez `--scope user` à la commande ci-dessus pour utiliser
TRIGGERcmd dans tous vos projets plutôt que seulement dans le projet actuel.

#### ChatGPT

TRIGGERcmd est disponible sous forme d'application prête à l'emploi —
installez-la simplement depuis
**https://chatgpt.com/apps/triggercmd/asdk_app_694c84d39cb881918c6d181ae69e33fc**
et connectez-vous avec votre compte TRIGGERcmd. Aucune URL ni configuration nécessaire.

#### VS Code

Ajoutez ceci à `.vscode/mcp.json` dans votre projet (ou lancez **MCP: Add
Server** depuis la palette de commandes), puis démarrez le serveur et
connectez-vous lorsque c'est demandé :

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

Ajoutez ceci à `~/.cursor/mcp.json` (ou à `.cursor/mcp.json` dans votre projet) :

```json
{
  "mcpServers": {
    "triggercmd": {
      "url": "https://www.triggercmd.com/mcp"
    }
  }
}
```

#### Autres outils IA

Utilisez `https://www.triggercmd.com/mcp` comme URL du serveur, avec le
transport « HTTP » ou « Streamable HTTP ». Les informations OAuth sont publiées
à `https://www.triggercmd.com/.well-known/oauth-protected-resource/mcp`, donc
la plupart des outils les trouvent automatiquement.

### Utiliser votre token au lieu de vous connecter

Si votre outil IA ne peut pas se connecter avec OAuth — par exemple un script,
une tâche de CI ou un agent qui fonctionne sans navigateur —, vous pouvez
envoyer votre token TRIGGERcmd dans un en-tête `Authorization`. Copiez le token
depuis la page [Instructions](https://www.triggercmd.com/user/computer/create).

Pour Claude Code :

```bash
claude mcp add --transport http triggercmd https://www.triggercmd.com/mcp \
  --header "Authorization: Bearer $TRIGGERCMD_TOKEN"
```

Pour les autres outils, ajoutez l'en-tête `Authorization: Bearer <votre token>`
là où l'outil permet de définir des en-têtes pour un serveur MCP.

> **Gardez votre token secret.** Il donne un accès complet à votre compte
> TRIGGERcmd, y compris l'exécution de n'importe laquelle de vos commandes. Ne le
> mettez pas dans des fichiers de configuration que vous partagez ou que vous
> versionnez — utilisez plutôt une variable d'environnement. S'il fuite,
> utilisez **Revoke All Tokens** sur la page
> [Token Usage](https://www.triggercmd.com/user/tokenusage) pour l'invalider
> (vos agents auront alors besoin de votre nouveau token). La connexion avec
> OAuth est plus sûre quand votre outil la prend en charge.

### Option 2 — Serveur stdio local

Si votre outil IA ne prend en charge que les serveurs MCP exécutés localement
(« stdio »), utilisez plutôt le projet compagnon :

**https://github.com/rvmey/triggercmd-mcp-stdio**

Il s'exécute comme un petit processus sur votre propre ordinateur, se connecte
avec le jeton de votre compte TRIGGERcmd, et expose exactement les mêmes
outils décrits ci-dessous.

---

## Ce que l'assistant peut faire une fois connecté

Une fois connecté, l'assistant obtient l'accès à des outils limités à votre compte TRIGGERcmd — il peut voir tous les ordinateurs et toutes les commandes que vous avez, les déclencher en votre nom et lire leurs résultats. Il existe quatre types d'outils :

### `list_commands`

Demande « quelles commandes ai-je ? ». Il renvoie chaque commande de tous vos
ordinateurs, y compris :

- sur quel ordinateur elle se trouve
- son nom
- sa phrase de déclenchement vocal (le cas échéant)
- sa description d'outil MCP (le cas échéant — voir « Outils dynamiques par
  commande » ci-dessous)

Votre assistant l'appelle généralement en premier lorsque vous demandez
quelque chose comme « Quelles commandes TRIGGERcmd ai-je ? » ou « Que puis-je
exécuter sur mon PC de bureau ? », afin de savoir ce qui est disponible avant
de faire quoi que ce soit.

### `run_command`

L'outil polyvalent « tout exécuter ». Il fonctionne pour **n'importe quelle**
commande sur **n'importe lequel** de vos ordinateurs, que cette commande ait
ou non une description d'outil MCP configurée.

L'assistant renseigne :

- `computer` — le nom de l'ordinateur qui possède la commande
- `command` — le nom de la commande à exécuter
- `parameters` *(facultatif)* — du texte supplémentaire à transmettre, pour
  les commandes qui acceptent des paramètres
- `timeoutSeconds` *(facultatif)* — combien de temps attendre la sortie de la commande (voir « Récupérer les résultats » ci-dessous)

Vous verrez généralement cela utilisé lorsque vous demandez à l'assistant
d'exécuter quelque chose par son nom, par exemple « Exécute 'Bonne nuit' sur
mon PC de chambre » ou « Déclenche Roku Play sur l'ordinateur du salon ».

### Outils dynamiques par commande

Pour toute commande où vous avez renseigné une **MCP Tool Description**,
TRIGGERcmd crée automatiquement un outil dédié rien que pour cette commande,
nommé quelque chose comme `run_<ordinateur>_<commande>` (en minuscules, avec
les espaces et les caractères spéciaux transformés en tirets bas).

Par exemple, une commande nommée « Play Music » sur un ordinateur nommé
« Office PC » apparaît à l'assistant comme un outil nommé
`run_office_pc_play_music`, décrit avec le texte que vous avez saisi dans sa
MCP Tool Description — par exemple, *« Joue ma playlist de travail sur les
enceintes du bureau. »*

**Pourquoi c'est utile :** donner à une commande son propre outil avec une
description claire et précise aide l'assistant à :

- trouver et choisir rapidement la *bonne* commande, au lieu de deviner à
  partir d'un nom de commande court ou générique
- savoir comment formater les paramètres de la commande, et quand les utiliser
- vous expliquer, en langage simple, ce qu'il s'apprête à faire avant de
  l'exécuter

Si la commande a également l'option **Allow Params** activée, son outil
dynamique accepte une valeur `parameters` facultative, tout comme
`run_command`. Si Allow Params est désactivée, l'outil dynamique ne prend
aucune entrée — il exécute simplement la commande. Dans les deux cas, il accepte un `timeoutSeconds` facultatif, comme `run_command`.

### `get_run_result`

Récupère le résultat d'une commande qui était encore en cours d'exécution quand l'assistant l'a lancée. L'assistant transmet le `runId` reçu en lançant la commande, et peut ajouter `timeoutSeconds` pour attendre le résultat jusqu'à 55 secondes. Il indique à l'assistant si la commande est terminée et, si oui, sa sortie.

---

## Récupérer les résultats

Quand une commande a **Return Output** activé (ou utilise {{result}} dans sa **Voice/MCP Reply**), la lancer attend la fin de la commande et donne son résultat à l'assistant :

- ce que la commande a affiché (stdout)
- ce qu'elle a écrit sur stderr, le cas échéant, pour que l'assistant puisse voir les avertissements et les erreurs
- son code de sortie, si elle a échoué

Voir [Obtenir la sortie d'une commande](./fr/Commands.md) pour activer Return Output. Ce [message du forum](https://www.triggercmd.com/forum/topic/3408/ai-mcp-responses-can-include-your-command-s-stdio-and-stdout) montre un exemple.

Par défaut, l'assistant attend jusqu'à 15 secondes. Il peut demander à attendre plus longtemps avec `timeoutSeconds`, jusqu'à 55 secondes, ou le mettre à 0 pour ne pas attendre. Si la commande n'est pas terminée à temps, elle continue de s'exécuter, et l'assistant reçoit un `runId` qu'il peut transmettre à `get_run_result` pour vérifier plus tard. Ainsi, une commande longue ne bloque pas la conversation.

Les autres commandes n'attendent pas : l'assistant est informé que la commande a été envoyée, et reçoit un `runId` qui lui permet de vérifier si votre ordinateur l'a lancée.

---

## Donner à l'une de vos commandes son propre outil

Pour faire apparaître une commande aux assistants IA comme son propre outil
nommé :

1. Ouvrez la commande dans le GUI Command Editor de l'agent TRIGGERcmd (ou
   modifiez `commands.json` directement — voir ci-dessous).
2. Renseignez **MCP Tool Description** avec une phrase courte et claire
   décrivant ce que fait la commande et/ou quand elle doit être utilisée —
   par exemple « Éteint toutes les lumières du sous-sol » ou « Redémarre le
   serveur Plex ».
3. *(Facultatif)* Activez **Allow Params** si la commande doit accepter du
   texte comme paramètre venant de l'assistant.
4. *(Facultatif)* Activez **Return Output** si l'assistant doit voir ce que la commande affiche.
5. Enregistrez et laissez l'agent se synchroniser. Votre liste de commandes
   TRIGGERcmd affichera une icône 🔧 à côté de toute commande possédant une
   description d'outil MCP.

La prochaine fois qu'un assistant listera vos outils, il verra un outil dédié
pour cette commande, décrit comme vous l'avez écrit.

### Conseils pour rédiger de bonnes descriptions

- Indiquez *ce qui* se passe : « Allume les lumières du sous-sol, ou ajuste
  la luminosité. Le paramètre peut être un pourcentage de luminosité comme
  50 », et non simplement « Lumières ».
- Restez concis — une ou deux phrases suffisent largement. L'assistant la lit
  chaque fois qu'il décide d'utiliser ou non l'outil.
- Gardez aussi des noms d'ordinateur et de commande courts. Le nom de l'outil
  est construit à partir des deux, et certains outils IA refusent les noms
  d'outil de plus de 64 caractères.

### Modifier commands.json directement

Vos commandes sont stockées sur votre ordinateur dans `commands.json`, dans le
dossier `.TRIGGERcmdData` de votre dossier personnel. Un agent IA ayant accès à
vos fichiers peut y ajouter ou modifier des commandes. Voici une entrée avec
tous les champs liés à MCP remplis :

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

- `trigger` est le nom de la commande, et `mcpToolDescription` est la MCP Tool Description.
- Les champs vrai/faux sont des chaînes : `"true"` ou `"false"`.
- Le fichier est un tableau JSON de ces entrées. Il doit rester du JSON valide — sauvegardez-le avant de le modifier.
- L'agent détecte les modifications et les synchronise avec votre compte. Voir [Commandes](./fr/Commands.md) pour le rôle de chaque champ.

---

## Notes pour les agents IA

Si vous êtes un agent IA qui utilise ces outils, voici comment ils se comportent :

- **Commencez par `list_commands`.** Il renvoie une ligne par commande, par exemple
  `**Office PC**: Play Music (voice: "music") 🔧 *Plays my work playlist*`.
  La partie 🔧 est la MCP Tool Description, si la commande en a une.
- **Passez les noms exactement comme ils sont listés.** `run_command` prend les noms d'ordinateur et de commande affichés par `list_commands`.
- **Résultats.** L'exécution d'une commande renvoie un résultat texte qui contient un `runId` de 24 caractères. Le résultat est marqué comme erreur (`isError`) quand la commande se termine avec un code de sortie non nul.
  - Si la commande renvoie une sortie, vous recevez son stdout, son stderr (le cas échéant) et son code de sortie (si elle a échoué).
  - Si elle ne renvoie pas de sortie, on vous indique qu'elle a été envoyée. Utilisez `get_run_result` pour vérifier que l'ordinateur l'a démarrée.
- **Commandes longues.** Si la sortie n'arrive pas dans le délai `timeoutSeconds` (15 par défaut, 55 maximum), la commande continue de s'exécuter. Appelez `get_run_result` avec le `runId` ; son `timeoutSeconds` vaut 0 par défaut, donc définissez-le pour attendre.
- **Ordinateurs hors ligne.** Si `get_run_result` indique que l'agent n'a pas encore confirmé le démarrage de la commande, l'ordinateur est probablement hors ligne ou son agent TRIGGERcmd ne fonctionne pas.
- **Ce sont de vrais programmes.** Les commandes peuvent éteindre des ordinateurs, contrôler des appareils ou exécuter n'importe quel script écrit par l'utilisateur. Demandez confirmation à l'utilisateur avant d'exécuter quoi que ce soit de perturbant, sauf s'il l'a clairement demandé.

---

## Dépannage

- **La connexion échoue, ou vous obtenez « 401 Unauthorized »** — retirez le serveur de votre outil IA puis ajoutez-le à nouveau pour refaire la connexion. Si vous utilisez un token, vérifiez qu'il est toujours valide et qu'il est envoyé sous la forme `Authorization: Bearer <token>`.
- **Seuls trois outils apparaissent** — c'est normal tant qu'aucune commande n'a de MCP Tool Description. `run_command` exécute quand même n'importe quelle commande.
- **La commande ne s'exécute jamais** — vérifiez que l'ordinateur est allumé et que son agent TRIGGERcmd fonctionne et est connecté.
- **L'assistant ne reçoit aucune sortie** — activez **Return Output** pour la commande (agent version 1.0.65 ou plus récente). Voir [Obtenir la sortie d'une commande](./fr/Commands.md).
- **Une nouvelle commande n'apparaît pas** — attendez que l'agent se synchronise, puis reconnectez-vous ou actualisez les outils dans votre outil IA. Certains outils ne chargent la liste des outils qu'à la connexion.
