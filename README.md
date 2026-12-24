# Nadia pour Claude Code

Le plugin Claude Code de **[Nadia](https://usenadia.com/?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)**,
l'outil qui programme tes posts sur Instagram, TikTok, LinkedIn, X, Threads, Facebook et YouTube,
et qui répond à ta place à ceux qui commentent un mot. Tu dis à Claude ce que tu veux publier, il
passe par Nadia pour le faire.

Une seule skill, `nadia`, qui sait tout faire. Dans Claude Code : `/nadia:nadia`, ou dis simplement
ce que tu veux (« programme ce post demain à 9 h », « qui a commenté ? »). Elle lit le chapitre qui
correspond à ta demande, pas plus.

| Chapitre | Ce qu'il fait |
|---|---|
| Programmer un post | programme un post sur tes comptes. Il relit dans Nadia tes workspaces et leurs comptes, et te propose d'office les comptes de ton dernier post : tu n'as presque jamais à choisir. Il suit le fuseau horaire et le ton de ton workspace, lit les règles de chaque réseau, trouve le prochain créneau libre, écrit le texte de chaque plateforme. Sur Instagram, il te liste tes automatisations « commente un mot → DM » et te demande laquelle poser. Après ton « oui », le post et son automatisation partent d'un coup. |
| Commente un mot → DM | pose l'automatisation « commente un mot → reçois le lien en DM » sur un post Instagram programmé ou déjà en ligne, vérifie qu'elle a pris, et te dit qui a reçu le DM. |
| Commentaires, DM et avis | te montre ce qui attend une réponse, rédige les réponses dans le ton de ton workspace, et les envoie une fois que tu as dit oui à chaque texte. |
| Le calendrier | te dit ce qui est programmé, déplace un post, le remet en brouillon, le supprime si tu le demandes. |
| Les chiffres | te dit comment marche une vidéo ou un compte, les vues par jour, le bilan de l'année. Lecture seule. |

Rien ne part sans ton « oui » sur le plan.

## Installer

Dans Claude Code :

```text
/plugin marketplace add vincentventalon/nadia-skills
/plugin install nadia@nadia
```

Pour les mises à jour : `/plugin marketplace update nadia`.

## Dans les autres outils

Le dépôt porte aussi la fiche du même plugin pour d'autres outils. Chacun apporte la skill et
le serveur MCP de Nadia, et te demande de te connecter à ton compte Nadia dans le navigateur la
première fois qu'il s'en sert. Aucune clé à copier.

| Outil | Fiche dans ce dépôt | Comment l'ajouter |
|---|---|---|
| Gemini CLI | `gemini-extension.json` | l'extension s'installe depuis l'adresse de ce dépôt (galerie d'extensions de Gemini CLI) |
| Cursor | `.cursor-plugin/plugin.json` | depuis le marketplace de Cursor, ou comme plugin local |
| Antigravity | `.antigravity-plugin/plugin.json`, `mcp_config.json` | depuis **Plugins**, avec l'adresse de ce dépôt |
| Cline | aucune (pas de plugin) | **MCP Servers** → **Remote Servers**, nom `nadia`, l'adresse du serveur ci-dessous, transport **Streamable HTTP** |

Le pas à pas de chaque outil est dans [la doc de Nadia](https://usenadia.com/docs/mcp/setup?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills).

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
avec tes réseaux connectés.

La skill passe seulement par le serveur MCP de Nadia, que le plugin déclare lui-même
(`https://app.usenadia.com/api/mcp-oauth`, connexion OAuth avec ton compte Nadia, aucune clé à
copier) : installé depuis l'annuaire de Claude, il n'y a rien d'autre à brancher. Dans Claude Code,
`/mcp` lance la connexion ; dans les apps Claude, c'est dans Réglages → Connecteurs.
[Le brancher](https://usenadia.com/docs/mcp/setup?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills).

C'est la seule adresse que le plugin contacte. Il ne contient ni script ni hook, et sa skill ne
lance aucune commande et n'écrit aucun fichier sur ta machine.
[Politique de confidentialité](https://usenadia.com/privacy) · [Privacy policy](https://usenadia.com/en/privacy).

## Ce que le serveur de Nadia peut faire

Le plugin déclare le serveur MCP de Nadia (`https://app.usenadia.com/api/mcp-oauth`). Ses outils
agissent sur tes vrais comptes, avec les droits de ton compte Nadia. La skill n'en utilise
qu'une partie, mais une fois le plugin installé Claude Code les a tous ; les apps Claude (claude.ai,
Desktop, mobile) en ont une partie, nommée dans
[la référence](https://usenadia.com/docs/mcp/tools?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills).
Les voici tous, en clair.

**Lire** (ne change rien) : tes workspaces, tes comptes connectés et leurs règles, tes posts et ton
calendrier, tes créneaux, ta médiathèque, tes idées, tes statistiques, tes commentaires, tes DM,
tes avis Google, tes notifications, ton offre et ta facturation, le code pub et les sous-titres
d'un post, ton Wrapped de l'année, tes étiquettes et tes signatures, la page Publications, les
auto-actions de tes comptes, les réponses par défaut et l'aperçu du mail de tes automatisations,
ton équipe, les relecteurs de tes clients, l'audience d'un compte, la rétention d'une vidéo, tes
liens de connexion et tes liens de partage (`workspaceList`, `integrationList`,
`integrationSchema`, `integrationTriggerTool`, `integrationPlugListTool`, `postsListTool`,
`postEvergreenListTool`, `postAdCodeGetTool`, `postLabelListTool`, `signatureListTool`,
`publicationsListTool`, `findSlotTool`, `scheduleSlotsGetTool`, `mediaList`,
`mediaSubtitleListTool`, `contentListTool`, `videoPerformance`, `channelAnalyticsTool`,
`analyticsHistoryTool`, `viewsPerDayTool`, `wrappedTool`, `inboxItemsTool`, `inboxListTool`,
`inboxReadTool`, `commentsListTool`, `automationList`, `automationRunsTool`,
`automationDefaultRepliesTool`, `automationEmailPreviewTool`, `webhooksListTool`,
`notificationsListTool`, `subscriptionTool`, `hooksFormsTool`, `hooksSearchTool`, `teamListTool`,
`clientReviewersListTool`, `channelAudienceTool`, `videoRetentionTool`,
`integrationConnectLinksListTool`, `shareLinksListTool`). `apiKeysListTool` liste tes clés d'API
limitées à certains workspaces, jamais leur valeur, et seulement avec une connexion par clé d'API de
l'organisation : pas avec celle de ce plugin.

**Publier et envoyer** (visible par d'autres que toi) :

- publier ou programmer un post sur tes réseaux, tout de suite ou à une date, le modifier, le
  déplacer, le republier à intervalle régulier, approuver ou refuser le post d'un membre
  (`integrationSchedulePostTool`, `postUpdateTool`, `postMoveTool`, `postEvergreenTool`,
  `postApprovalTool`) ;
- envoyer un DM sur Instagram ou Messenger, dans une conversation qui existe déjà : il est lu tout
  de suite et ne se reprend pas (`inboxSendTool`) ;
- commenter une publication, répondre en public à un commentaire, le masquer ou le réafficher
  (`commentSendTool`, `commentModerateTool`) ; répondre à un avis Google (`reviewReplySendTool`) ;
- poser, modifier, activer, mettre en pause ou relancer une automatisation « commente un mot →
  DM » : une fois posée, elle répond et envoie des DM toute seule à ceux qui commentent le mot
  (`automationPoseTool`, `automationTemplateTool`, `automationStatusTool`, `automationCatchUpTool`) ;
- relire tout de suite la boîte de réception d'un compte Instagram ou d'une Page Facebook : les
  automatisations qui attendaient ces messages repartent et envoient leur DM suivant
  (`inboxPollTool`) ;
- créer ou modifier un lien de partage, une page que toute personne qui a l'adresse peut ouvrir et
  qui montre tes posts ou tes chiffres (`shareLinkSetTool`) ;
- envoyer un mail d'essai d'une automatisation à l'adresse que tu donnes, toujours après ton
  « oui » (`automationEmailTestTool`) ;
- régler ou activer une auto-action d'un compte : une fois active, elle répond ou republie toute
  seule sous tes posts qui passent un nombre de likes (`integrationPlugSetTool`) ;
- enregistrer, modifier, tester ou renvoyer un webhook : Nadia envoie alors tes événements à
  l'adresse que tu donnes (`webhookSetTool`, `webhookSendTool`) ;
- créer ou retirer sur Instagram le code de partenariat publicitaire d'un post (`postAdCodeCreateTool`, `postAdCodeDeleteTool`).

**Supprimer** :

- un post : programmé, il est annulé ; déjà publié, il est retiré de Nadia et reste en ligne, sauf
  si tu demandes aussi sa suppression sur le réseau, qui est définitive (`postDeleteTool`) ;
- un commentaire sur le réseau (`commentDeleteTool`), ta réponse à un avis Google (`reviewReplyDeleteTool`) ;
- une carte d'idée (`contentDeleteTool`), un modèle d'automatisation ou sa pose sur un post
  (`automationDeleteTool`), un webhook (`webhookDeleteTool`) ;
- un fichier de ta médiathèque (`mediaDeleteTool`), une étiquette des posts
  (`postLabelDeleteTool`), une signature (`signatureDeleteTool`), les posts disparus de leur réseau
  de la page Publications (`publicationGoneDeleteTool`) ;
- un lien de partage (`shareLinkDeleteTool`) ou un lien de connexion
  (`integrationConnectLinkDeleteTool`) : il ne marche plus, pour de bon ;
- un compte connecté : il est déconnecté de Nadia avec ses posts, ses automatisations, sa boîte de
  réception et ses statistiques ; le compte lui-même n'est pas touché sur le réseau et se reconnecte
  (`integrationDeleteTool`) ;
- un workspace : ses comptes et leurs posts passent dans un autre workspace, rien n'est déconnecté
  (`workspaceDeleteTool`).

**Écrire dans Nadia seulement** (rien ne sort sur un réseau) : envoyer un fichier dans ta
médiathèque depuis une adresse ou ton ordinateur, le taguer, lui poser des sous-titres, changer son
texte alternatif et sa couverture (`uploadFromUrlTool`, `createUploadUrl`, `confirmUpload`,
`mediaTagTool`, `mediaSubtitleSetTool`, `mediaSubtitleDeleteTool`, `mediaUpdateTool`), créer ou
modifier une carte d'idée (`contentCreateTool`, `contentFromLinkTool`, `contentUpdateTool`,
`contentTagTool`), une étiquette des posts ou une signature (`postLabelSetTool`,
`signatureSetTool`), mettre un compte en pause ou le reprendre (`integrationStatusTool`), changer
tes créneaux (`scheduleSlotsSetTool`), marquer une ligne de la boîte de réception comme traitée
(`inboxStateTool`), créer ou modifier un workspace (`workspaceCreateTool`, `workspaceUpdateTool`).

**Payer** : aucun outil ne paie, n'achète ni ne change ton offre ; `subscriptionTool` lit
seulement. Une seule dépense possible : sur X, un post, une réponse ou un commentaire avec un lien
au-delà des dix inclus par mois consomme tes crédits X déjà achetés (0,20 $ chacun), et il est
refusé si le solde ne suffit pas.

**Changer les accès**, toujours après ton « oui » : inviter un membre (un mail peut partir), changer
son rôle ou ses workspaces, le retirer (`teamInviteTool`, `teamMemberRoleTool`,
`teamMemberWorkspacesTool`, `teamMemberDeleteTool`) ; ajouter ou retirer un relecteur côté client
(`clientReviewerAddTool`, `clientReviewerDeleteTool`) ; déconnecter un compte
(`integrationDeleteTool`, plus haut). Aucun outil ne crée de clé d'API.
`integrationConnectLinkTool` fabrique un lien valable une heure
qui t'amène sur la page d'autorisation du réseau : il ne connecte rien tant que tu n'as pas
autorisé toi-même.

**Ce qui attend ton « oui »** : par défaut, supprimer un post, une carte d'idée, un webhook ou un
workspace se fait en deux appels, le premier ne fait rien et rend un aperçu de ce qui serait
supprimé, le second agit après ton accord. Attendent ton « oui » quel que soit le réglage :
déconnecter un compte, supprimer un fichier, une étiquette, une signature, les posts disparus ou un
lien de connexion, répondre à un avis Google ou retirer ta réponse, un DM plus de 24 h après le
dernier message de la personne, le mail d'essai, créer ou modifier un lien de partage, et tout ce
qui touche l'équipe et les relecteurs. Le reste se fait dès que tu le demandes, y compris supprimer
un commentaire, une automatisation, des sous-titres, un code de partenariat ou un lien de partage. Tu règles ça action par action dans Nadia → Settings → AI
agents → Agent permissions
([la doc](https://usenadia.com/docs/general/settings/agent-autonomy?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)).
Le détail de chaque outil : [la référence](https://usenadia.com/docs/mcp/tools?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills).

## Où tu postes

Rien n'est rangé sur ta machine : tout est relu dans Nadia à chaque post. La skill prend ton
workspace (un seul : c'est lui ; plusieurs : celui que tu nommes, « sur le compte du client », ou
elle te demande), et te propose les comptes de ton dernier post dans ce workspace. Tu dis
« seulement LinkedIn » ou « ajoute TikTok » quand c'est autre chose. L'heure que tu donnes se lit
dans le fuseau horaire de ton workspace ; s'il n'en a pas, elle te le demande et le règle dans Nadia
après ton « oui ». Un post part programmé, sauf si tu dis « en brouillon ».

Ta vidéo ou tes images : celles de ta médiathèque Nadia (envoyées depuis l'app ou ton téléphone),
ou une adresse HTTPS publique que Nadia télécharge elle-même. Un fichier qui n'est que sur ton
ordinateur passe d'abord par ta médiathèque Nadia.

## Pour aller plus loin

- [Les automatisations commentaire → DM](https://usenadia.com/docs/general/automations/comment-dm?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)
- [Les créneaux de publication](https://usenadia.com/docs/general/channels/time-slots?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)
- [Nadia avec un agent](https://usenadia.com/docs/general/agents?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)
- [L'API publique](https://usenadia.com/docs/public-api/introduction?utm_source=github&utm_medium=readme&utm_campaign=nadia-skills)

Fait par [Vincent Ventalon](https://vincentventalon.com), qui s'en sert tous les jours pour ses
propres vidéos. MIT.
