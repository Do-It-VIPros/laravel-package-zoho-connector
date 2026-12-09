---
name: zoho-creator-oauth-bulk
description: Diagnostiquer ou modifier l'authentification OAuth et les traitements bulk asynchrones du package Laravel Zoho Connector.
---

# OAuth et bulk Zoho Creator

Utiliser ce skill pour un problème de jeton, de callback OAuth, de job bulk ou pour modifier ce fonctionnement dans le connecteur.

1. Lire les sections correspondantes du [README.md](../../../README.md), puis le code effectif : [ZohoTokenManagement.php](../../../src/Helpers/ZohoTokenManagement.php), [routes/web.php](../../../routes/web.php) et [ZohoCreatorBulkProcess.php](../../../src/Jobs/ZohoCreatorBulkProcess.php).
2. OAuth : vérifier domaine, application, URI de retour, scopes, environnement Creator, tables de jetons et configuration effective sans divulguer les secrets. Les routes de test et de réinitialisation ne sont pas chargées en production ; ne pas effacer de jetons pour un diagnostic en lecture seule.
3. Bulk : suivre la demande, le statut Creator, la queue et son worker, l'historique, le téléchargement ZIP, l'extraction CSV, la transformation JSON et l'appel HTTP de callback. `getWithBulk` est asynchrone ; une mise en file ou un statut local ne prouve pas à lui seul la bonne réception du résultat.
4. Lire les erreurs et étapes réelles dans les logs et l'historique avant de rejouer un job. Inspecter le code : le job actuel capture ses exceptions et journalise l'échec ; ne pas supposer qu'un mécanisme de retry ou une livraison de callback a eu lieu.
5. Pour les changements, ajouter ou adapter des tests significatifs à l'étape concernée, notamment les erreurs HTTP et le cycle des jetons ; indiquer si un test réel n'a pas été effectué. Ne lancer une opération distante qu'à la demande et sur la cible attendue.

Le job appelle le callback en GET et ne vérifie pas explicitement son statut HTTP avant de renseigner `finished`. `downloadBulk` ne vérifie pas explicitement la réponse HTTP avant de renvoyer le chemin ZIP. Vérifier le fichier et la réception réelle ; ne pas déduire leur succès du seul statut local.
