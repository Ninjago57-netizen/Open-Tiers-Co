# Open Tiers Co

**Open Tiers · © 2026 Ninjago57, belyxzor, Open Tiers Co.** Le projet est distribué sous [licence MIT](LICENSE). Tu peux utiliser, modifier et redistribuer le projet en conservant l’avis de copyright et le texte de la licence. Les notices des composants tiers accompagnent leurs fichiers. [Crédits et notices](NOTICE)

## Vérification des versions sur GitHub

Le [workflow de vérification](.github/workflows/verification.yml) lance les tests du bot et construit Paper, le datapack et le mod Fabric. Lorsqu’un tag `v*` est poussé sur GitHub, il prépare les ZIP et JAR, contrôle leurs empreintes SHA-256 et demande à GitHub une attestation de provenance. Les archives se téléchargent dans l’exécution du workflow. L’attestation permet de vérifier qu’un fichier précis provient du dépôt et du workflow de la version.

```sh
gh attestation verify MC-ESPORT-Free-Node.zip --repo COMPTE/DEPOT
```

Le badge d’état se récupère dans **Actions → Vérification Open Tiers → Create status badge** après le premier passage sur GitHub. Les fichiers générés localement contiennent la licence et leurs empreintes dans `SHA256SUMS.txt`. GitHub émet l’attestation pour les fichiers produits par son workflow de version.

## Liaison Minecraft et Discord

Le formulaire de liaison utilise **Paper 1.21.11** et **Java 21**. Le JAR garde la saisie par commande lorsqu’il fonctionne sans le formulaire Paper.

## Bot Node.js sur Free Node

Arrête le bot, puis extrais `MC-ESPORT-Free-Node.zip` à la racine du serveur. Dans **Startup**, sélectionne `index.js` ou utilise `node index.js`. Le site HTML est rangé dans `site/`. Choisis Node.js 24 pour activer l’API Open Tiers. Le bot seul fonctionne à partir de Node.js 18.17.

Pour une mise à jour, sauvegarde `config.json` et `data/` avant l’extraction, puis reprends ton fichier de configuration. À la première installation, ouvre le `config.json` fourni à la racine du ZIP et colle le token Discord entre les guillemets du champ `token`. Le token défini dans le panel garde la priorité. Les anciennes installations peuvent encore utiliser `token.txt` lorsque le champ JSON est vide. Avec un seul serveur Discord, le bot sélectionne automatiquement ce serveur. La console affiche **Prêt sur …** après l’enregistrement des commandes.

`/config` permet de configurer la vérification, la modération, le HoneyPot et les tickets. La vérification envoie un code individuel en DM à l’arrivée avec **Server Members Intent** activé.

Le HoneyPot bannit les bots qui y écrivent et exclut temporairement les joueurs pendant sept jours. Le nettoyage efface leurs messages déjà envoyés dans les salons et fils où le bot a **Voir le salon**, **Voir les anciens messages** et **Gérer les messages**. Le résultat apparaît dans le journal staff. [Invitation avec les permissions du HoneyPot](https://discord.com/oauth2/authorize?client_id=1575999260737015869&scope=bot%20applications.commands&permissions=1099780156436&integration_type=0)

Dans **Tickets**, choisis le rôle des modérateurs. Le bot le mentionne à l’ouverture de chaque ticket. Si le rôle est configuré pour ne pas être mentionnable, autorise le bot à le mentionner dans les catégories de tickets.

Dans **Tickets e-sport**, sélectionne **esport create** et enregistre. Tu peux aussi enregistrer sans sélection pour réutiliser ou créer ce rôle. Le bot prépare la catégorie privée **Create team e-sport** et son panneau. Attribue le rôle aux joueurs qui doivent y accéder. Chaque ticket reste privé entre son auteur et les modérateurs.

Pour migrer depuis le bot Java, arrête-le et copie son fichier `community.json` dans `data/` sur Free Node. Le bot Node.js conserve les réglages, liens, avertissements et tickets de ce fichier.

### Liaison automatique du bot Free Node

Installe le ZIP et le JAR les plus récents. Dans `plugins/MC-ESPORT/config.yml`, ajoute sous `minecraft:` la ligne `free-node-token: "TON_TOKEN_BOT"` avec le même token Bot que sur Free Node. Tu peux aussi fournir ce token via `MCESPORT_FREE_NODE_TOKEN`.

Redémarre les deux serveurs. Avec la permission **Gérer les salons**, le bot prépare `#mcesport-liaison` et affiche **Liaison automatique prête**. Si le bot est présent dans plusieurs serveurs Discord, renseigne aussi `discord.guild-id` dans la configuration Minecraft.

Au démarrage, le bot peut rétablir les permissions de son salon de liaison existant. Si Discord refuse la réparation, donne au bot **Gérer les salons** et **Gérer les rôles**, puis vérifie que le bot peut voir le salon. Il doit aussi pouvoir y envoyer des messages et lire l’historique.

Les membres du serveur Discord peuvent demander un code de liaison avec `/link`. Le code expire au bout de dix minutes et ne peut servir qu’une fois.

### Relais Discord avec un salon choisi manuellement

Utilise un salon texte privé réservé à la liaison. Donne au bot les droits de voir le salon, d’y envoyer des messages et de lire l’historique.

| Free Node (`config.json`) | Minecraft (`plugins/MC-ESPORT/config.yml`) | Valeur |
| --- | --- | --- |
| `bridge.channelId` | `minecraft.relay-channel-id` | Même ID du salon de liaison |
| `bridge.secret` | `minecraft.remote-bot-secret` | Même secret partagé |
| `token` ou `BOT_TOKEN` | `discord.token` ou `MCESPORT_DISCORD_TOKEN` | Même token Bot |

Laisse `bridge.port` et `minecraft.remote-bot-url` vides pour cette configuration. Redémarre le bot et Minecraft. Le bot affiche **Relais Discord prêt pour la liaison Minecraft** après avoir vérifié le salon. Les requêtes sont chiffrées et le plugin retire ses messages de liaison après traitement.

## Démarrage sur Minecraft

1. Arrête le serveur Paper 1.21.11 sous Java 21. Remplace l’ancien JAR dans `plugins/` par `MC-ESPORT-1.3.3.jar`. Une première exécution génère `plugins/MC-ESPORT/config.yml`.
2. Pour lancer le bot avec Minecraft, indique le token du bot via `MCESPORT_DISCORD_TOKEN` ou `discord.token`, et l’ID du **serveur Discord** via `MCESPORT_DISCORD_GUILD_ID` ou `discord.guild-id`.
3. [Invite l’application MC-ESPORT](https://discord.com/oauth2/authorize?client_id=1575999260737015869&scope=bot%20applications.commands&permissions=268520468&integration_type=0). Active **Server Members Intent** dans [l’onglet Bot](https://discord.com/developers/applications/1575999260737015869/bot). Place le rôle du bot au-dessus des rôles et membres qu’il doit gérer.
4. Redémarre le serveur Minecraft. Termine les réglages depuis Discord avec `/config`.

Les réglages historiques de `config.yml` se chargent au premier démarrage. Les changements faits avec `/config` prennent ensuite la priorité et sont conservés dans `community.json`.

## Réglages du bot Java intégré depuis Discord

`/config` est réservé aux administrateurs. Les salons, catégories et rôles se choisissent dans les listes Discord.

| Commande | Action |
| --- | --- |
| `/config voir` | Affiche les réglages actuels. |
| `/config verification salon role` | Publie le bouton de vérification et choisit le rôle à attribuer. |
| `/config moderation salon role` | Choisit le salon des demandes de ban et ajoute un rôle staff. |
| `/config staff role [retirer]` | Ajoute ou retire un rôle staff. |
| `/config piege [salon]` | Active le ban automatique dans un salon dédié. Sans salon, désactive le piège. |
| `/config tickets salon categorie support` | Publie le menu de tickets et choisit la catégorie qui les contient et le rôle support. |

Le bot doit voir les salons configurés, y écrire et en lire l’historique. Dans le salon de modération, autorise-le à mentionner les rôles staff. Pour les tickets, donne-lui **Gérer les salons** et **Gérer les rôles** dans la catégorie, et **Intégrer des liens** dans le salon du menu.

Garde le menu des tickets accessible aux nouveaux membres s’ils doivent pouvoir demander de l’aide pour se vérifier. Les trois choix **Create team e-sport**, **Mod Question** et **Link Questions** ouvrent chacun un salon privé pour le joueur et le rôle support. Le bouton de fermeture ou `/ticket fermer` ferme la discussion côté joueur et conserve l’historique privé. Un membre peut avoir un ticket ouvert par sujet.

Les trois avertissements de `/warn` déclenchent une demande avec les boutons **Approuver le ban** et **Refuser**. `/casier pseudo:<pseudo>` affiche le dossier avec les sanctions prises par le bot. Les rôles staff configurés, les administrateurs et les bots sont protégés du salon piège.

## Lobby et menu de liaison

- `/linklobby creer` crée le monde **mcesport_link_lobby** et l’ouvre à l’administrateur qui lance la commande en jeu. Si ce nom est utilisé par un autre monde, la création s’arrête.
- `/linklobby` permet de visiter le lobby et sa borne interactive. `/linklobby retour` ramène le joueur à son point de départ.
- Sur Paper, le plugin affiche « Tu dois te link ! » à l’arrivée et ouvre le formulaire automatiquement sur le serveur de liaison. `/link` rouvre le formulaire. `/link <code>` permet aussi de confirmer le code reçu sur Discord.
- `minecraft.discord-invite-url` permet de rendre le bouton Discord du menu cliquable avec une invitation publique `https://discord.gg/…`.

### Installer la borne du datapack sur Minecraft Java 1.21.11

1. Mets à jour le bot Free Node en gardant son `config.json` et son dossier `data/`. Le bot doit avoir la permission **Gérer les rôles** pour créer et attribuer `link [PseudoMinecraft]`.
2. Remplace le JAR dans `plugins/` et le ZIP du datapack dans `world/datapacks/`. Garde le datapack au format ZIP. Si ton monde principal porte un autre nom, utilise le dossier indiqué par `level-name` dans `server.properties`. Redémarre Minecraft.
3. En jeu avec ton compte OP, lance `/linklobby scene`. La commande crée le nouvel accueil dans le monde `mcesport_link_scene_v2` et définit le point d’arrivée face à **LINK**. Tu peux reprendre cette commande même si tu avais déjà installé l’accueil précédent. `/linklobby retour` ramène à ton point de départ.
4. Teste avec un compte joueur. Récupère le code avec `/link` sur Discord et rejoins Minecraft. L’arrivée affiche « Tu dois te link ! ». Fais un clic droit sur le panneau flottant **LINK**, colle le code et valide.

Les joueurs ordinaires peuvent regarder autour d’eux pendant la liaison. Une fois le rôle attribué et la liaison sauvegardée, le serveur les déconnecte et les comptes liés ne peuvent plus y jouer. Les OP peuvent accéder au serveur pour gérer le lobby. Mets `minecraft.link-only-server: false` si le serveur sert aussi à jouer.

Pour placer une simple borne dans un lobby existant, utilise `/function mcesport:installer`, puis `/linklobby accueil` face à la borne. La fonction `mcesport:retirer` retire la borne à son emplacement.

Si le décor de liaison sauvegardé ne se charge pas, le plugin utilise le point d’apparition pour la liaison. Le formulaire reste accessible avec `/link`.

Si le serveur s’arrête avec `No key dimensions` ou `No key seed` dans `LevelStorageSource`, sauvegarde le dossier du monde avant d’intervenir. Vérifie la version Minecraft qui a enregistré ce monde. Restaure une sauvegarde compatible si `level.dat` est endommagé. Si la console signale `DETECTED OLD PLAYER DIRECTORY`, conserve aussi une copie de `world/players` et vérifie l’origine de ce dossier avant de déplacer des données de joueurs.

Minecraft doit authentifier les joueurs. Pour un serveur derrière un proxy qui authentifie les joueurs, active `minecraft.trust-proxy-forwarding` seulement si le transfert d’identité est sécurisé et que le backend est inaccessible directement.

## Open Tiers Co

Pour installer cette version, mets à jour le bot Node.js vers 1.10.11 et utilise le plugin 1.3.3. Conserve `config.json` et le dossier `data/`, dont `community.json`, `pvp.key` et les captures dans `replays/`. La recherche par pseudo trouve tous les comptes Minecraft liés et autorisés. Le classement inclut un joueur dès qu’il obtient un tier. Les joueurs classés à 0 point apparaissent en bas du classement général. La commande `/link` accepte les membres Discord sans rôle préalable.

Le token suffit pour enregistrer les commandes Discord Open Tiers et préparer les rôles au démarrage. Avec **Gérer les rôles**, le bot crée ou reprend **Juge**, **Testeur**, **Alertes tests** et les quinze tiers. `/opentiers-setup` relance cette opération. Attribue **Juge** aux personnes autorisées à lancer `/attribute tiers`.

Un membre **Testeur** ou un administrateur peut lancer `/filetest queue mode:cristal` dans le salon destiné aux inscriptions. Le message mentionne **Alertes tests** à l’ouverture. Les joueurs liés disposent de **Rejoindre** et **Quitter**, avec une heure entre deux inscriptions au même mode. `/filetest create` ouvre le dossier privé du joueur choisi et le retire de cette file. L’enregistrement du clip utilise toujours le serveur d’arène configuré.

Sur Discord, `/unlink` délie le compte Minecraft du membre qui l’exécute et lui retire le rôle `link [PseudoMinecraft]`. Pour te relier, génère un nouveau code avec `/link`, puis saisis-le dans Minecraft. Depuis la version 1.3.3, le plugin vérifie l’état de la liaison auprès du bot à chaque connexion.

### Activer le service

1. Sur le bot, renseigne `PVP_API_PORT`, `PVP_PUBLIC_URL` (l’origine publique HTTPS), `PVP_API_SECRET` (secret aléatoire de 32 à 128 caractères URL-safe), `PVP_TESTER_ROLE_ID`, `PVP_ADMIN_CHANNEL_ID` et `PVP_PUBLIC_CHANNEL_ID`. Le salon d’administration doit être privé. Laisse le reste de la configuration du bot en place.
2. Publie l’API derrière un reverse proxy HTTPS en laissant `PVP_API_BIND=127.0.0.1`. Pour héberger TLS directement, configure `PVP_TLS_PFX`, `PVP_TLS_PASSWORD` et `PVP_API_BIND=0.0.0.0` sur un port alloué. L’HTTP est réservé au test local sur la boucle locale.
3. Sur l’instance Paper dédiée à l’arène, mets `minecraft.link-only-server: false`, puis renseigne `tier.api-url` avec l’origine HTTPS de l’API. Injecte le même `PVP_API_SECRET` dans l’environnement de l’instance. Les testeurs doivent avoir le rôle Discord configuré et la permission Minecraft `mcesport.tier.test`.
4. Inscris les juges élus avec `/jury-inscrire` et valide leurs tests avec `/jury-maintien`. Chacun ouvre sa disponibilité avec `/jury-dispo`. Associe les joueurs à leur équipe avec `/pvp-equipe` afin d’exclure les conflits récents.

Le bot sert le site **Open Tiers Co** à la racine de `PVP_PUBLIC_URL`. Utilise la recherche par pseudo pour ouvrir la fiche d’un joueur. Son historique affiche les matchs et tests publiés. Le bouton **Voir le replay** ouvre la reconstruction du duel classé. Les matchs enregistrés avant la version 1.10.11 gardent leur résultat et affichent **Replay indisponible**. Les dossiers anonymes du jury restent accessibles depuis Discord.

Déploie le ZIP Free Node complet pour servir l’interface et ses données depuis la même adresse. Le ZIP Index contient le HTML, le JavaScript et les visuels. Si tu héberges ces fichiers séparément, ton serveur web doit transmettre le préfixe `/v1/open-tiers/` au service PvP. Le guide dans `site/guide.html` explique comment se lier et retrouver les replays.

### API REST pour les applications tierces

1. Utilise **Node.js 24** et configure le service PvP HTTPS ci-dessus. Sur Free Node, extrais le ZIP du bot. Pour une installation depuis les sources, exécute `npm ci` dans `node-bot/`.
2. Copie `node-bot/.env.example` dans `.env` à côté d’`index.js`, ou configure les mêmes variables dans l’environnement du bot. Active `OPEN_TIERS_API_ENABLED=true`. `ALLOWED_ORIGINS` accepte les origines web des partenaires séparées par une virgule. L’API utilise la même origine HTTPS et le même port que le site.
3. Lance `node index.js`. Swagger et le schéma OpenAPI sont accessibles depuis **`/docs`**. La page locale et `/docs/openapi.json` fonctionnent aussi hors ligne. La vue Swagger utilise un CDN et sert à consulter le contrat.
4. Depuis un terminal privé, génère une clé par application avec `npm run api:key -- create "Site partenaire"`. Copie la clé affichée sur le moment. Pour une clé liée à un testeur, ajoute `--tester ID_DISCORD`. Pour révoquer une clé, lance `npm run api:key -- revoke ID_CLE`.

Si Free Node ne fournit pas de terminal, génère les premières clés sur ton PC et importe `data/open-tiers.sqlite` avant le démarrage du bot. Pour ajouter des clés à une base déjà en service via transfert de fichier, arrête le bot et travaille à partir de la base existante. Conserve le dossier `data/` dans les sauvegardes. Les tables de consultation SQLite sont reconstructibles depuis le classement du bot. Les clés et leurs révocations sont conservées dans SQLite.

Les appels envoient la clé dans `X-API-Key`. Le quota par défaut est de 100 requêtes par minute par clé. Lis `X-RateLimit-Remaining` et `X-RateLimit-Reset` pour suivre le quota, puis `Retry-After` sur un `429`. Les listes prennent `page` et `limit` avec 20 éléments par défaut et 100 au maximum. Pour un profil, la pagination s’applique à l’historique. `crystal` est un alias de `cristal`, et `general` donne le classement général. Les résultats incluent les décisions nominatives publiables des tests Vanilla et les matchs classés terminés. Les dossiers de jury anonymes conservent leur anonymat. Les dates de test inconnues apparaissent avec la valeur `null`.

Exemple PowerShell avec une clé dans `OPEN_TIERS_API_KEY` et l’origine HTTPS dans `OPEN_TIERS_API_URL`.

```powershell
curl.exe -fsS "$env:OPEN_TIERS_API_URL/api/v1/leaderboard/crystal?page=1&limit=20" `
  -H "X-API-Key: $env:OPEN_TIERS_API_KEY"
```

Exemple JavaScript côté serveur, dans un fichier `.mjs`.

```javascript
const url = new URL('/api/v1/players?mode=sword&tier=MT3', process.env.OPEN_TIERS_API_URL);
const response = await fetch(url, {
  headers: { 'X-API-Key': process.env.OPEN_TIERS_API_KEY },
});
const result = await response.json();
if (!response.ok) throw new Error(result.error.message);
console.log(result.data, result.meta);
```

Un testeur habilité peut appeler `POST /api/v1/players/{uuid}/tiers` avec `mode`, `tier` et `testId`, la référence `FT-…` de son dossier après dépôt du clip. Une proposition créée renvoie `201`. Le même envoi peut être rejoué et renvoie la proposition existante. Les trois juges déterminent le tier publié, et la mise à jour apparaît dans le classement et l’historique. La migration SQL et le code se trouvent dans `node-bot/db/migrations/` et `node-bot/lib/public-api/`. Exécute `npm test` sous Node.js 24 pour tester les routes et le reste du bot.

### Configurer les juges et les tiers

1. Sur Discord, lance `/opentiers-setup` avec un compte administrateur. Le bot crée ou réutilise le rôle **Juge** et les quinze rôles Open Tiers. L’ordre va de **LT5**, **MT5**, **HT5** jusqu’à **LT1**, **MT1**, **HT1**. Relance la commande après la mise à jour pour créer les rôles MT manquants. Donne au bot **Gérer les rôles** et place son rôle au-dessus de ceux d’Open Tiers.
2. Attribue le rôle **Juge** aux personnes autorisées à modifier les tiers. Avec `/attribute tiers joueur:@membre tier:MT3`, un juge fixe le tier d’un joueur lié à Minecraft. Le site reflète le changement. Le bot retire l’ancien rôle de tier et attribue le nouveau.
3. Le tableau général est trié par points Elo à l’ouverture. Tu peux modifier le tri, chercher un pseudo et choisir un mode. Les joueurs liés apparaissent avec 1 000 points au départ. Les duels modifient ces points et l’attribution d’un tier change uniquement le rang.

### Jouer et juger

- Pour gagner des points, lance `/duelclasse` sur Discord et partage le code avec ton adversaire. Il accepte sur Paper avec `/duelclasse <ton_pseudo> <code>`. Les deux comptes doivent être liés. Le résultat alimente le classement et le niveau de chaque joueur.
- Sur Discord, le joueur crée son ticket avec `/duelticket` et transmet le code privé à son testeur. Le testeur lance `/dueltier <joueur> <code>` dans Paper. L’arène est créée lors du premier duel. Les joueurs retrouvent leur inventaire à la fin, y compris via la sauvegarde de secours à la reconnexion. Un duel interrompu avant résultat ne compte pas.
- Pendant le duel, Paper applique les profils `Combattant_A` et `Combattant_B` avec la texture Steve au moyen de mises à jour de profil. Il rétablit les profils d’origine à la sortie de l’arène. Le replay reconstruit le combat à partir des positions, orientations, PV, coups, blocages et ressources capturés automatiquement.
- Le lien remis au jury ouvre le lecteur dans le navigateur. **Exporter en vidéo** télécharge la reconstruction sur un navigateur équipé d’un encodeur compatible. L’export utilise uniquement la scène anonyme du lecteur. Sur Paper 1.21.11, **Ouvrir dans Minecraft** fournit la commande `/pvpreplay`. La clé privée d’un juge y est réservée à son compte Minecraft lié. Les liens du salon d’administration demandent la permission `mcesport.tier.review` en jeu.
- Le jury reçoit ses liens privés, avec une limite de 12 h. Le bot appelle un quatrième juge pour un écart supérieur à deux sous-paliers. L’administrateur statue depuis le salon privé. Après validation, le bot publie un reçu anonyme. Le joueur dispose de 48 h pour saisir cinq nouveaux juges avec `/pvpappel`.
- `/pvpprofil` sur Discord et `/pvpstat` dans Minecraft affichent le profil. Si tu as déjà configuré `PVP_RANK_ROLES`, `/opentiers-setup` reprend ces rôles et crée les tiers manquants.
- Les juges réactualisent leur maintien tous les 30 jours. `/jury-reference` ajoute des replays évalués à la réserve d’audits à l’aveugle. `/jury-sanction` demande une preuve qui reste dans le journal privé. Les exclusions bloquent les tickets existants et apparaissent dans le registre `/pvpexclusions`, accessible à tout membre.

Le replay en jeu et la vidéo du lecteur sont des reconstructions. Le bot vérifie au démarrage l’intégrité du journal signé et signale une modification des dossiers. La signature ne permet pas d’attribuer un changement à une personne qui contrôle les fichiers de l’hébergeur.

L’Elo initial et le seuil de test sont de 1 000 points. Le coefficient K vaut 32 et le seuil de maintien est HT2. Le jury utilise la moyenne des trois notes en cas d’accord et la moyenne des deux notes centrales après départage. Le niveau tient compte des duels et des victoires, puis baisse d’un niveau par semaine après 14 jours d’inactivité. Les variables `PVP_MIN_POINTS`, `PVP_ELO_K` et `PVP_MIN_JUDGE_GRADE` permettent de régler les seuils. Pour le maintien, indique le tier souhaité, par exemple `PVP_MIN_JUDGE_GRADE=MT2`. Une ancienne valeur numérique conserve le sens qu’elle avait avant l’ajout des tiers MT.

### Tests Vanilla et clips automatiques

1. Sur Discord, garde le rôle Testeur configuré par `PVP_TESTER_ROLE_ID` et lance `/opentiers-setup` pour configurer le rôle Juge si nécessaire. Pour les salons de test, le bot a besoin de **Gérer les salons**, **Lire l’historique**, **Envoyer des messages** et **Joindre des fichiers**. Pour notifier Juge, donne au bot **Mentionner tous les rôles** ou rends le rôle Juge mentionnable.
2. Sur le PC du testeur, mets `Open-Tiers-Clip-1.0.3.jar` et Fabric API dans le dossier `mods/` du profil **Minecraft Java 1.21.11 avec Fabric Loader 0.19.3 ou plus récent**. Installe FFmpeg avec l’encodeur `libx264` et assure-toi que la commande `ffmpeg` est disponible. La variable `MCESPORT_FFMPEG` permet d’indiquer le chemin de son exécutable.
3. Connecte-toi au serveur d’arène avec le profil moddé, puis saisis en jeu `/clipsetup https://adresse-de-ton-api`. Utilise la même adresse HTTPS pour le mod et le plugin d’arène. Cette commande locale autorise l’enregistrement sur le serveur Minecraft auquel tu es connecté.
4. Le testeur utilise `/filetest create joueur:@joueur mode:Sword` sur Discord. Les modes proposés sont Cristal, Sword, UHC, Neth Pot, Pot, SMP, Axe, Dia SMP, Spear et Mace. Les deux participants doivent être liés à Minecraft.
5. Dans le salon privé créé par le bot, `/test start` met le test en attente des deux participants et du mod du testeur. Chaque entrée dans la file déclenche **une heure d’attente pour le joueur testé dans ce mode**. Le délai survit au redémarrage et un autre mode peut être choisi une fois le dossier actif terminé. Le plugin amène les joueurs dans l’arène et lance la capture depuis le client du testeur.
6. Dans ce salon, `/test stop` arrête l’enregistrement et le bot joint le MP4 au dossier en mentionnant Juge. Le KO et la limite de deux minutes arrêtent aussi la capture. L’encodeur produit une vidéo de jeu sans audio et masque l’interface Minecraft pendant la capture. Une copie est conservée sur le PC du testeur sous `open-tiers-clips/`.
7. Trois juges distincts choisissent chacun un tier dans le menu sous le clip. La note médiane valide le tier du mode. Le site permet de filtrer par mode. Le rôle général prend le meilleur tier validé dans les modes.

Les kits utilisent des objets vanilla. Cristal, UHC, SMP et Dia SMP autorisent la construction dans la zone de combat. UHC coupe la régénération naturelle. Neth Pot utilise l’armure en netherite. Pot et Dia SMP utilisent l’armure en diamant. Spear dispose d’une lance en diamant et Mace de charges de vent.

## Bot Java autonome sur un deuxième hébergement

Le serveur du bot doit permettre de lancer **Java 21**. Sur ce serveur, place le JAR dans le répertoire de démarrage et lance `java -jar MC-ESPORT-1.3.3.jar`. Renseigne les variables d’environnement ou crée un fichier privé `bot.properties` à côté du JAR. Les variables d’environnement sont prioritaires.

| Réglage | Valeur |
| --- | --- |
| `MCESPORT_DISCORD_TOKEN` | Token du bot Discord |
| `MCESPORT_DISCORD_GUILD_ID` | ID du serveur Discord |
| `MCESPORT_BRIDGE_PORT` | Port alloué au bot et joignable depuis Minecraft pour la liaison distante |
| `MCESPORT_BRIDGE_CERTIFICATE` | Chemin du certificat et de sa clé dans un fichier PKCS#12 reconnu par Java, pour le nom d’hôte utilisé |
| `MCESPORT_BRIDGE_CERTIFICATE_PASSWORD` | Mot de passe de ce fichier |
| `MCESPORT_BRIDGE_SECRET` | Secret partagé d’au moins 32 caractères parmi lettres, chiffres, tirets et underscores |

Sur Minecraft, indique `minecraft.remote-bot-url` sous la forme `https://nom-du-bot:port`, et fournis le même secret via `MCESPORT_BRIDGE_SECRET` ou `minecraft.remote-bot-secret`. Le plugin utilise alors exclusivement le bot distant pour la liaison. Les fonctions Discord restent disponibles sans pont HTTPS si `MCESPORT_BRIDGE_PORT` est omis.

Pour passer du bot intégré au bot autonome, arrête l’ancien bot et copie son `plugins/MC-ESPORT/community.json` vers `data/community.json` sur l’hébergement du bot. Cela conserve les liens, warns, décisions et réglages Discord. Les codes en cours expirent au redémarrage.

## Compiler

`.\gradlew.bat build` sous Windows ou `./gradlew build` sous Linux.
