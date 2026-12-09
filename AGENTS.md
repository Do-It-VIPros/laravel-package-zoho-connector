# Instructions du package Zoho Connector

Ces instructions concernent uniquement ce dépôt. Respecter aussi les instructions applicables de l'application hôte et la demande de l'utilisateur.

## Rôle et sources

`agencedoit/zohoconnector` est le connecteur Laravel vers Zoho Creator API v2.1 : OAuth, rapports, écritures, métadonnées et traitements bulk. Le `composer.json` actuel déclare PHP `^8.2` et `illuminate/support` 11 ou 12. L'application MSYS fournit la configuration et peut charger le package localement ou depuis Composer.

- Service et contrats : `src/Services/ZohoCreatorService.php`.
- OAuth et jetons : `src/Helpers/ZohoTokenManagement.php`, `src/Models/` et `config/zohoconnector.php`.
- Bulk asynchrone : `src/Jobs/ZohoCreatorBulkProcess.php`, historique et queue configurée.
- Service provider, migrations et routes : `src/ZohoConnectorServiceProvider.php`, `database/migrations/` et `routes/web.php`.
- Utilisation et configuration : `README.md` ; documentation Creator locale : `docs/zoho-creator-api-doc/README.md`.

Lire les méthodes et tests concernés avant de changer un comportement ; les décomptes de tests ou les documents historiques ne prouvent pas l'état courant.

## Contrats à préserver

- Les lectures de rapports sont paginées : `get` utilise `record_cursor`, `getAll` suit les pages. Ne pas traiter une première page comme la totalité du rapport. Conserver les IDs Creator complets sous forme de chaînes.
- Pour `get`, les codes Creator 9280 et 3100 sont traités comme absence de résultats seulement selon les conditions HTTP du service ; ne pas assimiler une erreur d'authentification, de quota ou de serveur à un résultat vide.
- Vérifier l'application, l'environnement Creator, les droits et les champs exposés par le rapport avant d'interpréter une absence. Ne pas publier de jetons, secrets ou données personnelles inutiles.
- Les routes de test et de réinitialisation sont chargées hors production ; les routes OAuth de demande et de retour sont enregistrées lorsque le service n'est pas prêt. Vérifier `routes/web.php` avant toute modification.
- `/zoho/wip` appelle actuellement une mise à jour Creator codée en dur ; ce n'est pas un test de lecture. `ZOHO_TEST_MODE` et `ZOHO_MOCK_MODE` ne suffisent pas à simuler les requêtes HTTP : utiliser des mocks explicites et une cible isolée.
- Le job bulk actuel capture et journalise ses exceptions. Une demande acceptée, un job traité ou une étape locale ne prouvent pas à eux seuls que le callback a reçu le résultat. Ne pas présumer un retry automatique sans le vérifier dans le code et la configuration.
- Pour toute opération sur des données réelles, vérifier la cible et respecter le périmètre demandé. Une analyse en lecture seule n'autorise pas une écriture, une réinitialisation de jetons ou un rejeu bulk.

## Développement et validation

Préserver les signatures et formats de retour utilisés par les applications consommatrices ; lorsqu'un contrat évolue, examiner les appels concernés dans MSYS et les autres packages. Ajouter ou adapter des tests significatifs aux cas modifiés, notamment pagination, erreurs HTTP et limites OAuth/bulk.

Les scripts déclarés par le `composer.json` du package sont `composer test`, `composer test:core`, `composer test:mock`, `composer test:models` et `composer test:foundation`. `composer test` ne couvre que les chemins indiqués dans ce fichier ; il ne signifie pas que tous les tests ou accès réels ont été exécutés. Ces commandes nécessitent les dépendances de développement du package. Vérifier la configuration et isoler la base et les appels avant de lancer les tests non mockés ; certains tests peuvent dépendre de l'application hôte ou d'un accès externe. Indiquer les tests réellement exécutés et leurs limites.

## Skills de ce package

- `.agents/skills/zoho-creator-api/SKILL.md` : API Creator, pagination et réponses.
- `.agents/skills/zoho-creator-oauth-bulk/SKILL.md` : OAuth et bulk.

Les entrées `.claude/skills/` correspondantes renvoient à ces instructions communes. Utiliser le skill pertinent lorsque la tâche le justifie ; le détail des procédures appartient aux skills et au README.
