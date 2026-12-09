# Tests du connecteur Zoho

Le [README du package](../README.md) décrit les méthodes et leurs limites. Ce dossier regroupe des tests de modèles, de workflows mockés, des fixtures et des tests de comportements ciblés ; le résultat dépend des dépendances installées et de la configuration de l'application utilisée.

## Organisation

- `Unit/FoundationValidationTest.php` et `Unit/Models/` : fondations et modèles.
- `Feature/Mock/` : scénarios et utilitaires mockés ; vérifier la configuration de chaque test.
- `Safe/ZohoCreatorServiceNoRecordsTest.php` : distinction entre l'absence de résultats Creator et une erreur serveur.
- `Fixtures/`, `Helpers/`, `Pest.php`, `TestCase.php` : jeux de données et infrastructure de tests. Certains chemins de test peuvent utiliser l'application hôte ou une base configurée : lire leur classe de base avant exécution.

## Commandes

Depuis la racine du package, **si ses dépendances de développement sont installées**, `composer.json` déclare :

```bash
composer test            # FoundationValidationTest, Unit/Models et Feature/Mock
composer test:core       # FoundationValidationTest et Unit/Models
composer test:mock       # Feature/Mock
composer test:models     # Unit/Models
composer test:foundation # FoundationValidationTest
```

`composer test` ne couvre pas automatiquement tous les fichiers de ce dossier. Choisir et exécuter les tests complémentaires avec le runner et la configuration adaptés à leur classe de base. Des tests de l'application MSYS peuvent aussi couvrir le connecteur depuis `service-mysys/tests/`.

## Isolation et interprétation

Configurer une base de test et utiliser des mocks HTTP explicites pour éviter les effets sur Creator. `ZOHO_TEST_MODE` contourne certains contrôles de disponibilité ; `ZOHO_MOCK_MODE` est déclaré dans la configuration, mais le code `src/` actuel ne s'en sert pas pour simuler automatiquement toutes les requêtes. Vérifier les fixtures, la base, la queue et les URL avant exécution.

Les tests mockés vérifient les scénarios définis dans le code ; ils ne prouvent pas les droits, la connexion OAuth ou l'état réel d'un environnement Creator. Rapporter le nom des tests exécutés, leurs résultats et toute limite.
