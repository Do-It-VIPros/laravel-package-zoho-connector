---
name: zoho-creator-api
description: Développer ou diagnostiquer les appels API Zoho Creator du package zohoconnector, notamment pagination, critères, métadonnées et réponses HTTP.
---

# API Zoho Creator dans MSYS

Utiliser ce skill pour modifier ou analyser le connecteur Creator, ses appels aux rapports ou ses contrats de réponse. Pour OAuth et bulk, utiliser le skill `zoho-creator-oauth-bulk` du même package.

1. Lire [README.md](../../../README.md), puis les méthodes concernées dans [ZohoCreatorService.php](../../../src/Services/ZohoCreatorService.php) et leurs tests ; les descriptions historiques ne remplacent pas le code exécuté.
2. Identifier l'application, l'environnement Creator, le nom technique du rapport ou formulaire, les droits et les champs exposés. En cas d'audit, distinguer la réponse actuelle des exports et logs historiques. Garder les IDs Creator comme chaînes complètes.
3. Pour une lecture exhaustive, suivre `record_cursor` jusqu'à épuisement ou utiliser `getAll` en tenant compte du volume et du délai ; une page `get` ne suffit pas. Vérifier les critères et les champs réellement renvoyés.
4. Préserver la distinction entre absence de résultats et erreur : dans `get`, les codes 9280 et 3100 ne deviennent une liste vide que sous les conditions HTTP définies par le service ; 401, 403, 429 et les autres erreurs ne doivent pas être interprétés comme des suppressions.
5. Pour une modification, suivre les conventions Laravel et les contrats de retour des méthodes. Tester les cas pertinents avec les tests mockés/unitaires existants ; n'utiliser des accès réels ou des écritures Creator que dans le périmètre demandé.
6. Consulter les logs `storage/logs/zohoconnector/` et les `trace_id` quand ils existent. Ne pas exposer de jetons, secrets ou données personnelles inutiles. Signaler les limites des vérifications et les tests non exécutés.

`getByID` retourne la réponse JSON complète, alors que `get` retourne les données ; `update` accepte aussi un mode multiple quand l'ID est nul. `ZOHO_TEST_MODE` et `ZOHO_MOCK_MODE` ne garantissent pas la simulation des appels HTTP : utiliser des mocks explicites et une cible isolée pour les tests. La route `/zoho/wip` actuelle déclenche une écriture et ne doit pas servir de simple test de lecture.

Référence API locale : [docs/zoho-creator-api-doc/README.md](../../../docs/zoho-creator-api-doc/README.md). La configuration réelle se trouve dans [config/zohoconnector.php](../../../config/zohoconnector.php).
