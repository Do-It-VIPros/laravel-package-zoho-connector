# Zoho Connector

Package Laravel privé `agencedoit/zohoconnector` : authentification OAuth et accès à l'API Zoho Creator v2.1 depuis MSYS. Il sert notamment aux packages Elastic Models et Superset Sync.

## Sommaire

- [Prérequis et installation](#prérequis-et-installation)
- [Configuration](#configuration)
- [Authentification et diagnostic](#authentification-et-diagnostic)
- [Architecture et stockage](#architecture-et-stockage)
- [Utilisation](#utilisation)
- [Catalogue des méthodes](#catalogue-des-méthodes)
- [Mises à jour et critères](#mises-à-jour-et-critères)
- [Routes disponibles](#routes-disponibles)
- [Imports bulk et files](#imports-bulk-et-files)
- [Erreurs et limites connues](#erreurs-et-limites-connues)
- [Tests et documentation](#tests-et-documentation)
- [Skills pour les agents IA](#skills-pour-les-agents-ia)
- [FAQ](#faq)

## Prérequis et installation

- PHP `^8.2`, Laravel 11 ou 12 et accès au dépôt privé. Le projet MSYS peut utiliser le package local dans `packages/` ou une dépendance Composer selon sa configuration.
- Une application OAuth **Server-based** dans la console Zoho du bon domaine, avec comme URI de retour `{APP_URL}/zoho/request-code-response`.
- Une base Laravel pour les jetons et l'historique bulk ; l'extension PHP ZIP et un worker pour les traitements bulk.

Après installation de la dépendance dans l'application hôte, configurer l'environnement puis exécuter `php artisan migrate`. Le service provider charge automatiquement les migrations et les routes du package. La configuration et les secrets restent dans l'environnement de l'application, jamais dans le dépôt.

Dans l'espace MSYS actuel, les dépôts des packages sont distincts et `composer.local.json` configure les chemins locaux ; ce fichier est ignoré par Git. Le `composer.json` MSYS le fusionne via le plugin Composer. Sur un nouveau poste, vérifier la présence du package, les droits aux dépôts privés, la configuration locale et le `composer.lock`, puis installer les dépendances depuis la racine MSYS (`composer install`, ou la commande équivalente de l'environnement). `composer.local.json.exemple` est un point de départ à comparer aux packages réellement nécessaires. Un changement dans ce dépôt doit être versionné dans **ce dépôt de package** ; le dépôt MSYS et son installation Composer restent des éléments distincts.

## Configuration

| Variable | Rôle / valeur par défaut |
| --- | --- |
| `ZOHO_ACCOUNT_DOMAIN` | Domaine Zoho, `eu` par défaut. |
| `ZOHO_CLIENT_ID`, `ZOHO_CLIENT_SECRET` | Identifiants OAuth du client. |
| `ZOHO_USER`, `ZOHO_APP_NAME` | Propriétaire et nom technique de l'application Creator. |
| `ZOHO_SCOPE` | Permissions OAuth ; `ZohoCreator.report.READ` par défaut. Adapter aux opérations réellement utilisées. |
| `ZOHO_CREATOR_ENVIRONMENT` | Environnement Creator ; `production` par défaut. Le vérifier avant toute écriture. |
| `ZOHO_REQUEST_TIMEOUT` | Délai HTTP en secondes, `30` par défaut ; appliqué explicitement à `get`, pas à tous les appels du service. |
| `ZOHO_TOKENS_TABLE`, `ZOHO_BULKS_TABLE` | Tables des jetons et de l'historique bulk. |
| `ZOHO_BULK_DOWNLOAD_PATH`, `ZOHO_BULK_QUEUE` | Répertoire des téléchargements et file des jobs ; par défaut `storage/zohoconnector` et `default`. |
| `ZOHO_TEST_MODE`, `ZOHO_MOCK_MODE` | Paramètres destinés aux tests. `test_mode` contourne les contrôles de disponibilité et fournit un jeton factice ; `mock_mode` est défini dans la configuration mais aucun usage n'a été trouvé dans le code `src/` actuel. Aucun des deux ne garantit à lui seul que les requêtes HTTP sont simulées. |

Les valeurs exactes et options se trouvent dans [config/zohoconnector.php](config/zohoconnector.php). Vérifier que les scopes du client couvrent la lecture des rapports et métadonnées, ainsi que les écritures ou le bulk nécessaires.

## Authentification et diagnostic

1. Renseigner `APP_URL`, les variables Zoho et effectuer les migrations.
2. Ouvrir `/zoho/request-code`, autoriser le client Zoho et terminer le retour OAuth. Les routes de demande et de retour sont enregistrées lorsque le service n'est pas prêt.
3. En environnement autre que `production`, `/zoho/test` affiche l'état du connecteur et `/zoho/reset-tokens` permet de réinitialiser ses jetons. Ces routes ne sont pas disponibles en production.
4. En cas d'échec, consulter `storage/logs/zohoconnector/`, vérifier le domaine, les scopes, l'environnement Creator et l'URI de retour.

## Architecture et stockage

Le [service provider](src/ZohoConnectorServiceProvider.php) enregistre `ZohoCreatorService` comme singleton, fusionne la configuration et le canal de logs, charge les routes, les vues et les migrations. La façade `Agencedoit\ZohoConnector\Facades\ZohoCreatorFacade` expose ce service à Laravel. Les URL Creator sont construites à partir du domaine Zoho, du propriétaire et du nom technique de l'application ; l'en-tête `environment` est défini par `ZOHO_CREATOR_ENVIRONMENT`.

La table configurée par `ZOHO_TOKENS_TABLE` conserve les jetons d'accès et de renouvellement, leurs dates et leur durée. `isReady()` vérifie la table et un jeton utilisable ; cette vérification peut déclencher un renouvellement et écrire un nouveau jeton. `generateFirstToken($code)` échange le code OAuth ; `resetTokens()` vide la table. La table `ZOHO_BULKS_TABLE` conserve l'identifiant bulk, le rapport, les critères, l'étape, le callback et la dernière date de lancement. Les migrations sont dans [database/migrations/](database/migrations/).

Les journaux du canal `zohoconnector_log` sont configurés dans [config/zohoconnector_log.php](config/zohoconnector_log.php). Les logs et tables peuvent contenir des informations sensibles ; restreindre leur accès et ne pas recopier de jetons dans un ticket.

## Utilisation

Importer explicitement la façade :

```php
use Agencedoit\ZohoConnector\Facades\ZohoCreatorFacade as ZohoCreatorApi;

$cursor = '';
$page = ZohoCreatorApi::get('API_brand', '', $cursor);
$tous = ZohoCreatorApi::getAll('API_brand');
$record = ZohoCreatorApi::getByID('API_brand', '61757000000000001');
```

`get` demande jusqu'à 1 000 enregistrements et actualise le curseur passé par référence. `getAll` suit les pages, avec un délai de deux secondes par défaut entre elles : tenir compte du volume et des limites API. Conserver les identifiants Creator sous forme de chaînes.

| Besoin | Méthodes |
| --- | --- |
| Créer, modifier, joindre un fichier | `create($form, $attributes, $additionalFields)`, `update($report, $id, $attributes, $additionalFields)`, `upload($report, $id, $field, $file)` |
| Appeler une fonction Creator | `customFunctionGet($url, $parameters, $publicKey)` et `customFunctionPost($url, $body, $publicKey)` |
| Lire les métadonnées | `getFormsMeta()`, `getFieldsMeta($form)`, `getReportsMeta()`, `getPagesMeta()` |

Attention aux formes de retour : `get` et `getAll` renvoient les éléments `data`, tandis que `getByID` renvoie le JSON complet de la réponse, contenant généralement sa clé `data`. Les fonctions personnalisées renvoient une réponse HTTP Laravel, non directement un tableau métier. Les signatures et les types de retour réels sont dans [ZohoCreatorService.php](src/Services/ZohoCreatorService.php) ; vérifier le résultat avant de poursuivre un traitement.

## Catalogue des méthodes

| Méthode | Entrée et résultat / effet |
| --- | --- |
| `isReady()` | Vérifie la disponibilité du service et d'un jeton ; peut renouveler ce dernier. |
| `generateFirstToken($code)` | Échange un code OAuth et indique si le service est prêt. |
| `resetTokens()` | Vide la table des jetons ; nécessite une réauthentification. |
| `get($report, $criteria, &$cursor)` | Lit une page d'un rapport, jusqu'à 1 000 lignes demandées, et met à jour le curseur. |
| `getAll($report, $criteria, $delay)` | Enchaîne les pages et renvoie leur contenu ; délai par défaut de deux secondes. |
| `getByID($report, $id)` | Lit un enregistrement par rapport et renvoie la réponse JSON complète. |
| `create($form, $attributes, $additionalFields)` | Crée des données dans un formulaire ; le résultat varie selon la réponse unitaire ou multiple. |
| `update($report, $id, $attributes, $additionalFields)` | Modifie un enregistrement si l'ID est renseigné ; avec `null` ou une chaîne vide, utilise les critères ou IDs du mode multiple ci-dessous. |
| `upload($report, $id, $field, $file)` | Envoie un fichier local ou téléchargé depuis une URL dans un champ du rapport ; renvoie le JSON Zoho. |
| `customFunctionGet($url, $parameters, $publicKey)` | Appelle une fonction Creator par GET ; sans clé publique, utilise OAuth. Renvoie une réponse HTTP Laravel. |
| `customFunctionPost($url, $body, $publicKey)` | Appelle une fonction par POST et renvoie une réponse HTTP Laravel. Le code effectue le contrôle de disponibilité et construit les en-têtes OAuth même avec une clé publique. |
| `getFormsMeta()`, `getFieldsMeta($form)`, `getReportsMeta()`, `getPagesMeta()` | Renvoient respectivement les listes `forms`, `fields`, `reports` ou `pages` de la réponse. |
| `createBulk($report, $criteria)` | Crée une lecture bulk et renvoie l'ID Zoho ; la requête demande jusqu'à 200 000 enregistrements. |
| `readBulk($report, $id)`, `bulkIsReady($report, $id)` | Lisent le statut ; la seconde méthode renvoie vrai pour `Completed`. |
| `downloadBulk($report, $id)` | Télécharge vers `ZOHO_BULK_DOWNLOAD_PATH` et renvoie un chemin ZIP ; le contrôle de réponse Zoho est commenté dans le code actuel. |
| `createBulkAuto($report, $callbackUrl, $criteria)` | Crée une demande bulk, enregistre son historique et renvoie l'ID de cette ligne locale, distinct de l'ID Zoho. |
| `readBulkAuto($historyId)` | Retrouve le rapport et l'ID Zoho dans l'historique local puis renvoie le statut fourni par `readBulk`. |
| `bulkIsReadyAuto($historyId)` | Interroge le statut depuis l'historique et renvoie vrai pour `Completed`. |
| `downloadBulkAuto($historyId)` | Retrouve le rapport et l'ID Zoho dans l'historique puis renvoie le chemin de téléchargement. |
| `getWithBulk($report, $callbackUrl, $criteria)` | Met un job en file et renvoie `OK` si le dispatch ne lève pas d'exception ; ce n'est pas l'ID du bulk ni une preuve de fin. |
| `extractCsvFromZip(...)`, `transformCsvToJson($path)` | Helpers de fichiers utilisés par le job ; la transformation remplace les points des en-têtes CSV par `->`. |
| `test()` | Méthode de test interne renvoyant `blob` ; ne pas confondre avec un contrôle complet de connexion. |

## Mises à jour et critères

`update($report, $id, $fields)` envoie un PATCH ciblé quand `$id` est présent. Avec `$id = null`, le tableau d'attributs doit contenir `data` et soit `criteria`, soit `ids`. Le mode multiple accepte aussi `skip_workflow` et `process_until_limit` ; ce dernier n'est transmis en query string que s'il vaut strictement `true`. La réponse multiple a la forme `['items' => ..., 'more_records' => ...]`. Vérifier les résultats et le périmètre plutôt que supposer que toutes les lignes ont été modifiées.

Pour les critères de lecture, la chaîne Creator est transmise telle quelle. Un tableau est converti en concaténant pour chaque champ les clés `comparaison` et `value`, puis les conditions avec `&&` : le code ne construit pas une expression avancée avec parenthèses. Pour un critère complexe, vérifier explicitement la chaîne et le comportement de la version cible. Les mises à jour et les fonctions personnalisées peuvent modifier des données ou déclencher des workflows Creator.

## Routes disponibles

| Route GET | Condition et comportement |
| --- | --- |
| `/zoho/request-code`, `/zoho/request-code-response` | Enregistrées quand `isReady()` est faux ; initialisation et retour OAuth. |
| `/zoho/test` | Hors `APP_ENV=production` : affiche la vue de diagnostic. |
| `/zoho/reset-tokens` | Hors production : appelle `resetTokens()` et vide la table de jetons. |
| `/zoho/wip` | Hors production : la méthode de test actuelle appelle `update` sur un rapport et un ID codés en dur ; ce n'est pas une lecture seule et la cible Creator dépend de la configuration. |

Les conditions se trouvent dans [routes/web.php](routes/web.php), les effets dans [ZohoController.php](src/Http/Controllers/ZohoController.php). Un `APP_ENV` non productif ne garantit pas que la cible Creator est non productive.

## Imports bulk et files

Le processus manuel utilise `createBulk($report, $criteria)`, `readBulk($report, $id)` puis `downloadBulk($report, $id)`. `getWithBulk($report, $callbackUrl, $criteria)` lance le traitement automatisé : configurer le worker Laravel sur `ZOHO_BULK_QUEUE` et un callback accessible. Le résultat transformé est transmis au callback par `json_location` ; le ZIP et le CSV temporaires sont nettoyés.

Le job écrit les étapes `created`, `reading`, `ready`, `downloaded`, `extracted`, `transformed`, puis `finished`. Il interroge le statut toutes les dix secondes jusqu'à `Completed`, sans limite de boucle explicite dans ce code. Il appelle ensuite le callback en **GET** avec `json_location`. Le code ne vérifie pas explicitement le statut HTTP du callback avant d'inscrire `finished` et capture les exceptions en les journalisant : ni `finished` ni la fin du job ne prouvent une réception effective du fichier. Vérifier le callback, le fichier et les logs avant une reprise.

## Erreurs et limites connues

- `get` traite les codes Creator 9280 et 3100 comme absence de résultats seulement pour les statuts HTTP acceptés par son code ; 401, 403, 429 et les erreurs serveur restent des erreurs. Le curseur est vidé dans le cas sans résultat.
- Le contrôle générique attend une réponse HTTP réussie et le code Zoho `3000` ; le code `2945` signale un problème de scope. Les exceptions sont journalisées et souvent réémises avec le code `503` : conserver la cause et le contexte d'origine.
- `customFunctionGet` journalise actuellement l'objet réponse au niveau erreur même en cas de réponse réussie : éviter de recopier ce contenu sans examen et distinguer le niveau du log d'un échec réel.
- `downloadBulk` renvoie le chemin du fichier sans contrôle HTTP explicite dans cette méthode. Contrôler le fichier et le statut du processus avant exploitation.
- Les méthodes de création, de mise à jour et de téléchargement peuvent produire des effets externes. Le contenu de `tests/README.md` comprend des chiffres et affirmations historiques : privilégier les tests et scripts réellement présents et ne pas assimiler des mocks à une preuve de production.

## Tests et documentation

Depuis le package, avec ses dépendances de développement installées : `composer test`, `composer test:core` ou `composer test:mock`. Voir [tests/README.md](tests/README.md) et la [documentation API locale](docs/zoho-creator-api-doc/README.md). Les tests mockés ne prouvent pas la connexion à Creator.

## Skills pour les agents IA

Ce package comprend deux skills au format `SKILL.md` :

- [zoho-creator-api](.agents/skills/zoho-creator-api/SKILL.md) : appels API, rapports, pagination et erreurs.
- [zoho-creator-oauth-bulk](.agents/skills/zoho-creator-oauth-bulk/SKILL.md) : OAuth, jetons et traitements bulk.

Les instructions communes sont dans `.agents/skills/` et les points d'entrée Claude Code dans `.claude/skills/` les référencent. Pour la découverte locale par Codex, lancer la session depuis ce package ou un sous-dossier ; Claude Code peut également découvrir les skills imbriqués en travaillant sur les fichiers du package. Selon l'environnement et sa configuration, un rechargement ou une nouvelle session peut être nécessaire. Pour ChatGPT ou Claude en dehors de ces outils locaux, la mise à disposition du skill dépend du produit et de ses mécanismes d'import.

## FAQ

### Pourquoi la connexion ne fonctionne-t-elle pas ?

Contrôler l'URI OAuth exacte, le domaine du compte, les jetons, les scopes, le nom technique de l'application et l'environnement Creator, puis lire les logs du connecteur.

### Pourquoi manque-t-il des enregistrements ?

`get` ne lit qu'une page : suivre le curseur ou utiliser `getAll`. Vérifier aussi les critères et les droits sur le rapport.

### Pourquoi le bulk reste-t-il en attente ?

Vérifier le worker, sa connexion et sa file, les permissions bulk, l'extension ZIP, le stockage et l'accès au callback. Consulter l'historique bulk et les logs.

### Le connecteur utilise-t-il Zoho CRM ?

Les méthodes documentées ici concernent Creator ; ne pas supposer une prise en charge CRM.

### Existe-t-il une méthode publique pour supprimer un enregistrement Creator ?

La documentation locale de l'API Zoho décrit une opération de suppression, mais le service de ce package ne déclare pas de méthode publique `delete` dans sa version actuelle. Vérifier le code et les fonctionnalités réellement exposées avant de l'utiliser.

### Pourquoi `getByID` et `get` n'ont-ils pas la même forme de réponse ?

`get` extrait la clé `data` pour renvoyer les lignes d'une page ; `getByID` retourne la réponse JSON entière. Un appelant ne doit pas supposer que les deux valeurs ont la même structure.

### `ZOHO_TEST_MODE=true` empêche-t-il les appels réseau ?

Non. Ce paramètre contourne notamment les contrôles de disponibilité et fournit un jeton factice, mais les méthodes utilisent toujours le client HTTP. Le paramètre `ZOHO_MOCK_MODE` n'est pas exploité dans `src/` actuellement. Utiliser des mocks HTTP explicites et contrôler les cibles de test.

### Pourquoi une route de test a-t-elle modifié Creator ?

La route `/zoho/wip`, chargée hors production Laravel, appelle actuellement une mise à jour Creator codée en dur. `APP_ENV=local` ne garantit pas que `ZOHO_CREATOR_ENVIRONMENT` pointe vers un environnement de test. Vérifier les deux configurations avant tout appel.

### L'historique bulk affiche `finished` : le destinataire a-t-il reçu le fichier ?

Pas nécessairement. Le job envoie un GET au callback puis renseigne `finished` sans contrôle explicite du statut HTTP de sa réponse. Contrôler la réception côté destinataire, le fichier JSON et les logs.

### Comment interpréter une exception de code `503` ?

Plusieurs méthodes réémettent les exceptions avec ce code, y compris après une erreur Zoho précise. Examiner le message, le statut HTTP et le code Zoho présents dans les logs plutôt que conclure automatiquement à une indisponibilité générale.
