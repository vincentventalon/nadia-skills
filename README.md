# Nadia pour Claude Code

Le plugin Claude Code de **[Nadia](https://usenadia.com/?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)**,
l'outil qui programme tes posts sur Instagram, TikTok, LinkedIn, X, Threads, Facebook et YouTube,
et qui répond à ta place à ceux qui commentent un mot. Tu dis à Claude ce que tu veux publier, il
passe par Nadia pour le faire.

Dans Claude Code, elles s'appellent `/nadia:schedule-post` et `/nadia:comment-to-dm` : tape `/nadia` et tu les as toutes.

| Skill | Ce qu'elle fait |
|---|---|
| `schedule-post` | programme un post sur tes comptes habituels. La première fois, elle te montre tes workspaces et leurs comptes et tu choisis où tu postes d'habitude : c'est ton profil, elle ne redemande plus. Elle lit les règles de chaque réseau, trouve le prochain créneau libre, écrit le texte de chaque plateforme. Sur Instagram, elle te liste tes automatisations « commente un mot → DM » (la même qu'un post récent, un de tes templates, ou aucune) et te demande laquelle poser. Après ton « oui », le post et son automatisation partent d'un coup. |
| `comment-to-dm` | pose l'automatisation « commente un mot → reçois le lien en DM » sur un post Instagram déjà en ligne, vérifie qu'elle a pris, et te dit qui a reçu le DM. |

Rien ne part sans ton « oui » sur le plan.

## Installer

Dans Claude Code :

```text
/plugin marketplace add vincentventalon/nadia-skills
/plugin install nadia@nadia
```

Pour les mises à jour : `/plugin marketplace update nadia`.

## Installer dans Gemini CLI

```sh
gemini extensions install https://github.com/vincentventalon/nadia-skills
```

L'extension apporte les deux skills et le serveur MCP de Nadia (`gemini-extension.json`, rien
d'autre : ni fichier de contexte, ni commande, ni hook). À la première connexion, Gemini CLI ouvre
ton navigateur pour que tu te connectes à ton compte Nadia ; `/mcp auth nadia` relance la
connexion. Pour les mises à jour : `gemini extensions update nadia`.

## Installer dans Cursor

Clone le dépôt dans le dossier des plugins locaux de Cursor (un lien symbolique vers un autre
dossier n'est pas lu), puis recharge la fenêtre (**Developer: Reload Window**) :

```sh
git clone https://github.com/vincentventalon/nadia-skills ~/.cursor/plugins/local/nadia
```

Dans **Customize**, le plugin `nadia` (`.cursor-plugin/plugin.json`) montre les deux skills et le
serveur MCP de Nadia ; Cursor te demande de te connecter à ton compte Nadia la première fois qu'il
s'en sert. Pour les mises à jour : `git -C ~/.cursor/plugins/local/nadia pull`.

## Installer dans Antigravity

```sh
agy plugin install https://github.com/vincentventalon/nadia-skills
```

Le plugin `nadia` (`.antigravity-plugin/plugin.json`, le serveur dans `mcp_config.json`) apporte
les deux skills et le serveur MCP de Nadia ; Antigravity te demande de te connecter à ton compte
Nadia la première fois qu'il s'en sert. Dans l'app, tu le retrouves sous **Plugins > Installed**.

## Brancher le serveur dans Cline

Cline n'a pas de plugin : tu branches seulement le serveur MCP de Nadia, sans les deux skills.

```sh
cline mcp add nadia https://app.usenadia.com/api/mcp-oauth --transport http
```

Dans l'extension : icône **MCP Servers**, onglet **Remote Servers**, nom `nadia`, l'adresse
ci-dessus, transport **Streamable HTTP**. Cline ouvre la page de connexion à ton compte Nadia ; avec
la CLI, `cline mcp` puis **Authorize OAuth** la relance. Aucune clé à copier. Le pas à pas pour un
agent est dans [`llms-install.md`](llms-install.md).

## Brancher le serveur dans un autre client MCP (LobeHub…)

Tout client qui parle MCP en Streamable HTTP avec OAuth branche le serveur de Nadia par son
adresse, sans clé : dans LobeHub, un serveur MCP personnalisé de type HTTP avec cette adresse.
Pour un client qui lit un fichier de configuration :

```json
{
  "mcpServers": {
    "nadia": {
      "type": "http",
      "url": "https://app.usenadia.com/api/mcp-oauth"
    }
  }
}
```

La connexion à ton compte Nadia se fait dans le navigateur au premier appel.

## Brancher Nadia

Il te faut un compte Nadia ([les offres](https://usenadia.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills))
avec tes réseaux connectés. Ensuite, une des deux portes :

- **La CLI** (recommandée) :

  ```sh
  npm install -g @usenadia/cli
  nadia auth login
  ```

  Ta clé se prend dans Nadia → Settings → Developers
  ([la doc](https://usenadia.com/docs/general/settings/developers?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)).
  `nadia auth login` la range dans `~/.config/nadia/credentials.json`, lisible par toi seul. Elle
  ne passe jamais par Claude, ni dans un fichier de ton projet.
  [Doc de la CLI](https://usenadia.com/docs/cli/introduction?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills).
- **Le serveur MCP de Nadia**, si tu l'as déjà branché dans Claude : les skills s'en servent
  directement. [Le brancher](https://usenadia.com/docs/mcp/setup?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills).
  Le plugin déclare lui-même ce serveur (`https://app.usenadia.com/api/mcp-oauth`, connexion
  OAuth avec ton compte Nadia) : installé depuis l'annuaire de Claude, il n'y a rien d'autre à
  brancher. C'est la seule adresse que le plugin contacte, et il ne contient ni script ni hook.
  [Politique de confidentialité](https://usenadia.com/privacy) · [Privacy policy](https://usenadia.com/en/privacy).

## Ce que le serveur de Nadia peut faire

Le plugin déclare le serveur MCP de Nadia (`https://app.usenadia.com/api/mcp-oauth`). Ses outils
agissent sur tes vrais comptes, avec les droits de ton compte Nadia. Les deux skills n'en utilisent
qu'une partie, mais une fois le plugin installé Claude les a tous. Les voici, en clair.

**Lire** (ne change rien) : tes workspaces, tes comptes connectés et leurs règles, tes posts et ton
calendrier, tes créneaux, ta médiathèque, tes idées, tes statistiques, tes commentaires, tes DM,
tes avis Google, tes notifications, ton offre et ta facturation (`workspaceList`, `integrationList`,
`integrationSchema`, `integrationTriggerTool`, `postsListTool`, `postEvergreenListTool`,
`findSlotTool`, `scheduleSlotsGetTool`, `mediaList`, `contentListTool`, `videoPerformance`,
`channelAnalyticsTool`, `analyticsHistoryTool`, `viewsPerDayTool`, `inboxItemsTool`,
`inboxListTool`, `inboxReadTool`, `inboxPollTool`, `commentsListTool`, `automationList`,
`automationRunsTool`, `webhooksListTool`, `notificationsListTool`, `subscriptionTool`,
`hooksFormsTool`, `hooksSearchTool`).

**Publier et envoyer** (visible par d'autres que toi) :

- publier ou programmer un post sur tes réseaux, tout de suite ou à une date, le modifier, le
  déplacer, le republier à intervalle régulier, approuver ou refuser le post d'un membre
  (`integrationSchedulePostTool`, `postUpdateTool`, `postMoveTool`, `postEvergreenTool`,
  `postApprovalTool`) ;
- envoyer un DM sur Instagram ou Messenger, dans une conversation qui existe déjà : il est lu tout
  de suite et ne se reprend pas (`inboxSendTool`) ;
- commenter une publication, répondre en public à un commentaire, le masquer ou le réafficher
  (`commentActTool`) ; répondre à un avis Google (`reviewReplyTool`) ;
- poser, modifier, activer, mettre en pause ou relancer une automatisation « commente un mot →
  DM » : une fois posée, elle répond et envoie des DM toute seule à ceux qui commentent le mot
  (`automationManageTool`) ;
- enregistrer, modifier, tester ou renvoyer un webhook : Nadia envoie alors tes événements à
  l'adresse que tu donnes (`webhookManageTool`) ;
- créer ou retirer sur Instagram le code de partenariat publicitaire d'un post (`postAdCodeTool`).

**Supprimer** :

- un post : programmé, il est annulé ; déjà publié, il est retiré de Nadia et reste en ligne, sauf
  si tu demandes aussi sa suppression sur le réseau, qui est définitive (`postDeleteTool`) ;
- un commentaire sur le réseau (`commentActTool`), ta réponse à un avis Google (`reviewReplyTool`) ;
- une carte d'idée (`contentDeleteTool`), un modèle d'automatisation ou sa pose sur un post
  (`automationManageTool`), un webhook (`webhookManageTool`) ;
- un workspace : ses comptes et leurs posts passent dans un autre workspace, rien n'est déconnecté
  (`workspaceDeleteTool`).

**Écrire dans Nadia seulement** (rien ne sort sur un réseau) : envoyer un fichier dans ta
médiathèque depuis une adresse ou ton ordinateur, le taguer, lui poser des sous-titres
(`uploadFromUrlTool`, `createUploadUrl`, `confirmUpload`, `mediaTagTool`, `mediaSubtitleTool`),
créer ou modifier une carte d'idée (`contentCreateTool`, `contentFromLinkTool`, `contentUpdateTool`,
`contentTagTool`), changer tes créneaux (`scheduleSlotsSetTool`), marquer une ligne de la boîte de
réception comme traitée (`inboxStateTool`), créer ou modifier un workspace (`workspaceCreateTool`,
`workspaceUpdateTool`).

**Payer** : aucun outil ne paie, n'achète ni ne change ton offre ; `subscriptionTool` lit
seulement. Une seule dépense possible : sur X, un post avec un lien au-delà des dix inclus par mois
consomme tes crédits X déjà achetés (0,20 $ le post), et il est refusé si le solde ne suffit pas.

**Changer les accès** : aucun outil n'invite ni ne retire un membre, ne change un rôle, ne crée de
clé d'API, ne déconnecte un compte. `integrationConnectLinkTool` fabrique un lien valable une heure
qui t'amène sur la page d'autorisation du réseau : il ne connecte rien tant que tu n'as pas
autorisé toi-même.

**Ce qui attend ton « oui »** : par défaut, toute suppression se fait en deux appels, le premier ne
fait rien et rend un aperçu de ce qui serait supprimé, le second agit après ton accord. Les autres
écritures se font quand tu les demandes. Tu règles ça action par action dans Nadia → Settings → AI
agents → Agent permissions
([la doc](https://usenadia.com/docs/general/settings/agent-autonomy?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)).
Le détail de chaque outil : [la référence](https://usenadia.com/docs/mcp/tools?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills).

## Ton profil de publication

La première fois que tu programmes un post, `schedule-post` te demande où tu postes
d'habitude (un workspace entier, ou seulement certains de ses comptes), ton fuseau horaire, et si
tes posts partent programmés ou en brouillon. C'est rangé dans `~/.config/nadia/profiles.json`, ou
dans `.nadia/profiles.json` d'un projet qui poste sur ses propres comptes. Ce fichier ne contient que
des noms et des identifiants, aucune clé. Tu as plusieurs marques ? Un profil par workspace, et tu
dis « sur le compte du client » quand ce n'est pas celui par défaut. Pour le changer : « change mes comptes
par défaut ».

## Pour aller plus loin

- [Les automatisations commentaire → DM](https://usenadia.com/docs/general/automations/comment-dm?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)
- [Les créneaux de publication](https://usenadia.com/docs/general/channels/time-slots?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)
- [Nadia avec un agent](https://usenadia.com/docs/general/agents?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)
- [L'API publique](https://usenadia.com/docs/public-api/introduction?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)

Fait par [Vincent Ventalon](https://vincentventalon.com), qui s'en sert tous les jours pour ses
propres vidéos. MIT.
