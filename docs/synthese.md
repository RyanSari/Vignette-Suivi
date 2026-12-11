---
title: Synthèse
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>


# Synthèse

Cette page résume le projet : ce qui a guidé les choix, ce qui a été réalisé, comment le résultat a été vérifié, et où en est le projet. Le détail semaine par semaine se trouve dans la page [Suivi](suivi.md).

## 1. Études préliminaires

### Audit du backend

Le projet a commencé par l'installation de Vignette en local, puis par la lecture complète du backend : authentification, scénarios, médias, collaborations, forks, likes et favoris, notifications, import Glottolog. Le projet ne compilait pas tel quel : il a fallu mettre à jour Lombok (1.18.36 → 1.18.42).

Cette lecture a donné le document « Backend Vignette : résumé des problèmes trouvés », qui classe les problèmes en trois familles :

| Famille | Exemples |
|---------|----------|
| **Doublons de données** | Usernames et titres comparés en tenant compte de la casse (`Alice` ≠ `alice`), invitations impossibles à renvoyer, conditions de concurrence sur les likes, l'ordre des médias et les liens d'invitation. |
| **Code dupliqué** | Deux gestionnaires d'exceptions, quatre façons de vérifier les droits, mêmes méthodes copiées dans 5 ou 6 services, schéma de BD géré à trois endroits, deux pipelines Glottolog. |
| **Sécurité** | Fichiers SVG/XML acceptés (XSS stockée), invitations expirées encore valides, approbation des forks contournable, identifiants admin en dur. |

Ce document a fixé l'ordre du travail. Les doublons de données sont passés en premier, parce qu'ils touchent à la justesse des données enregistrées. Le code dupliqué venait ensuite : une fois les contrôles de droits regroupés dans un seul service (semaine 2), chaque faille d'accès de la semaine 3 n'avait plus qu'un seul endroit à corriger.

### Choix de la base de données et étude de Supabase

Le schéma de la base était géré à trois endroits : Hibernate (`ddl-auto`), des classes Java `SchemaMaintenance` et les migrations Flyway. L'étude de Supabase a montré qu'il s'agit d'un PostgreSQL hébergé. On pouvait donc utiliser le même moteur partout : en local, dans les tests et en production. Deux décisions en découlent :

- **PostgreSQL partout**, y compris dans les tests d'intégration (Testcontainers), au lieu d'une base différente selon l'environnement ;
- **Flyway seul responsable du schéma** : Hibernate ne fait plus que vérifier (`ddl-auto=validate`).

### Choix pour la mise en ligne

L'application devait être hébergée gratuitement. Le choix s'est porté sur Render pour l'API et le site, et sur Supabase pour la base et les fichiers. Ces offres gratuites imposent des contraintes qui ont orienté la réalisation : 512 Mo de mémoire, un disque effacé à chaque redémarrage et 5 connexions à la base.

## 2. Réalisation

### Données fiables et concurrence

- Une seule vérification des usernames, des emails et des titres, dans le service, sans tenir compte de la casse. Quand un éditeur ou un admin renomme le scénario d'un autre, le titre est comparé aux scénarios de l'auteur, et plus à ceux de l'éditeur.
- Une invitation refusée ou expirée peut être renvoyée : avant, la personne ne pouvait plus jamais être réinvitée.
- Les likes et les favoris vérifient maintenant la visibilité du scénario : on ne peut plus liker ni mettre en favori un scénario qu'on n'a pas le droit de voir.
- Verrous (`FOR UPDATE`) sur l'ordre des médias et le nombre d'utilisations des liens d'invitation. Un double clic sur un like, un favori ou le suivi d'une langue ne crée plus d'erreur, et une notification identique non lue n'est pas recréée.
- Une image déjà présente dans un scénario est refusée (comparaison par SHA-256).

### Code simplifié

- Les droits sont vérifiés à un seul endroit, `ScenarioAccessService`. L'aspect et les classes `*Security` sont supprimés et `AuthUtils` remplace les méthodes copiées.
- Les utilitaires sont regroupés dans `util/` (`AuthUtils`, `Text`), et le rôle admin n'est plus écrit en dur. Les méthodes des repositories d'accréditation passent de 4 ou 5 paramètres à 2 au maximum, grâce au record `AccreditationScope`.
- La création du compte admin au démarrage passe par `UserService.register`, au lieu de refaire la même chose à la main.
- La copie d'un fork est maintenant complète (musique de fond, libellé de source, volume) et regroupée dans `ScenarioForkService`.
- Les gros services sont découpés : `ScenarioService` passe de 842 à 510 lignes, `CountryGeoService` de 395 à 137, et de nouveaux services prennent chacun une responsabilité (suppression, miniatures, audio, flux de notifications).
- Le code mort est supprimé : l'ancien pipeline Glottolog en Java (−29 600 lignes), les gestionnaires et la configuration en double, puis environ 900 lignes de composants frontend inutilisés. Les `System.out.println` du backend sont remplacés par le logger Spring.

### Sécurité

- Le SVG est revenu de façon sécurisée : `SvgSanitizer` ne garde que le dessin et retire tout ce qui peut exécuter du code. Le XML reste refusé, avec une limite de 5 Mo.
- Une invitation expirée ne donne plus accès au scénario, et modifier un fork approuvé le renvoie en révision.
- Les identifiants admin sont configurables par des variables d'environnement.

### Base de données

- PostgreSQL en local, dans les tests et en production (Supabase).
- Une vingtaine de migrations regroupées, puis une migration de base (`V1__baseline.sql`) réécrite à la main. Le fichier généré par `pg_dump` faisait 667 lignes avec 59 `ALTER TABLE`. Il en fait maintenant 393, sans aucun `ALTER TABLE` : clés, contraintes et colonnes sont déclarées dans chaque `CREATE TABLE`, et les tables sont classées par domaine.
- Réécrire une migration déjà appliquée change son empreinte, et Flyway refuse alors de démarrer sur les bases existantes. La marche à suivre pour les mettre à jour est documentée dans le README des migrations.

### Modèle de données et documentation de l'API

- Chaque champ des DTO est décrit dans Swagger, avec un exemple et les valeurs possibles pour les statuts. Les noms sont uniformisés et 4 DTO inutilisés sont supprimés. Aucun champ n'a été renommé, donc le frontend n'a pas eu à changer.
- Le document `docs/modele-donnees-dto.md` donne une vue d'ensemble des DTO, un diagramme par partie de l'application et, pour chacune des 24 requêtes, l'endpoint, ce qui est envoyé (champs, types, valeurs acceptées) et ce qui est renvoyé.

### Fonctionnalités et interface

- **Vignettes en SVG** : avant, la vignette du Vignette Maker était envoyée comme une simple image et son dessin était perdu. Elle est maintenant exportée en SVG (personnages et bulles restent vectoriels) et enregistrée avec son dessin. Trois endpoints permettent de la créer, de relire le dessin et de la remplacer en gardant la position, le titre et les audios de la scène (`VignetteApiController`). `VignetteService` vérifie les droits, n'accepte que du SVG, limite le dessin à 1 Mo et écrit l'historique du scénario. Le dessin est aussi copié lors d'un fork.
- **Téléchargement et visualisation** : chaque scène se télécharge en SVG ou en ZIP (un dossier par scène avec l'image et les prises audio, l'ambiance, et un fichier `scenario.txt` avec les transcriptions et les traductions). Le ZIP est créé dans le navigateur, sans nouvelle librairie. Une troisième option ouvre le scénario dans une page HTML autonome, lisible hors ligne.
- **Notifications** : un seul système de messages (toasts) au lieu de messages écrits à la main dans chaque page. Les messages affichés deux fois sont corrigés, et les toasts s'affichent au-dessus de toutes les fenêtres.
- **Cartes** : 61 petits pays ajoutés (Comores, Maurice, Singapour, Malte…). On peut les voir, cliquer dessus et les trouver dans la recherche.
- **Langues** : le filtre des dialectes est appliqué par la base de données. La recherche ignore les accents et accepte l'identifiant Glottolog, et les scénarios dont la langue n'a pas de coordonnées apparaissent quand même sur le globe.
- **Suppression par un admin** : le serveur autorisait déjà un admin à supprimer n'importe quel scénario, mais le Studio lui cachait le bouton. La règle `canDeleteScenario` (auteur ou admin) corrige l'interface.

### Organisation du dépôt et prise en main

- Le dépôt est séparé en `backend/` et `frontend/` (471 fichiers déplacés, historique conservé). L'intégration continue et la documentation suivent cette organisation.
- `./start.sh` lance tout le projet en une commande, au lieu d'une dizaine d'étapes manuelles.
- Un README dans chaque dossier du backend et pour les tests (backend et frontend), ainsi que `CONTRIBUTORS.md`, `SECURITY.md` et `API_DOCUMENTATION.md` à la racine.
- Le README racine passe de 288 à 108 lignes et renvoie à un README par partie. La documentation de l'import Glottolog est réécrite selon le fonctionnement actuel.

### Mise en ligne

L'application est en ligne : [site](https://vignette-web-j5qs.onrender.com) et [API](https://vignette-v2fb.onrender.com).

- Le `Dockerfile` du backend compile avec Maven, puis exécute l'application sur un JRE léger avec Python pour le worker Glottolog, sans droits administrateur. Des limites de mémoire la font tenir dans les 512 Mo de l'offre gratuite.
- Le site transmet les appels `/api/*` à l'API sous le même domaine. Les cookies de session et la protection CSRF fonctionnent ainsi sans configuration supplémentaire.
- Les images et les audios sont stockés dans Supabase Storage, puisque le disque de Render est effacé à chaque redémarrage. Le stockage sur disque reste le mode par défaut en développement.

## 3. Évaluation

### Tests automatisés

Chaque série de changements est accompagnée de tests, et toute la suite est relancée à chaque fois.

| Fin de semaine | Tests backend | Tests frontend | Remarque |
|----------------|---------------|----------------|----------|
| 4 | 389 | 205 | Les 16 tests d'intégration n'ont pas pu être lancés (Docker requis). |
| 5 | 405 | 211 | Premier passage complet, tests d'intégration compris. |
| 6 | 414 | 214 | Build Vite réussi. |

- Les **16 tests d'intégration** tournent sur une vraie base PostgreSQL (Testcontainers). Ils vérifient donc aussi que les migrations Flyway produisent le schéma attendu. L'un d'eux vérifie que la documentation Swagger se génère.
- Les parties sensibles ont des tests dédiés, par exemple `SvgSanitizerTest` (23 tests) et `VignetteServiceTest` (20 tests, dont le refus de tout ce qui n'est pas du SVG).
- Les tests ciblent les cas d'erreur, pas seulement le cas normal. Par exemple, un chemin de fichier invalide (`../`) ou une clé manquante pour le stockage Supabase, une pop-up bloquée ou un scénario vide pour la vue HTML, un pays enclavé (Saint-Marin, entouré par l'Italie) pour la recherche par clic.

### Suivi de l'audit

Chaque problème du document d'audit de la semaine 1 est repris dans le [suivi](suivi.md), avec la correction faite et la semaine où elle a été faite. Les trois familles de problèmes (doublons, code dupliqué, sécurité) sont traitées. Deux points restent ouverts :

- les deux systèmes de notifications du backend (`Notification` et `GlottologNotification`) existent toujours ;
- `admin` / `admin12345` restent les identifiants par défaut en développement (ils sont configurables par variables d'environnement).

### Vérifications à la main

- Suppression par l'auteur, testée sur une copie du serveur avec un compte normal (`ROLE_USER`) : un brouillon et un scénario publié avec une scène sont supprimés (réponse 204).
- Export ZIP créé avec de vrais fichiers du serveur : il s'ouvre normalement et les fichiers extraits sont identiques aux originaux.
- Image Docker lancée avec la même limite que Render (512 Mo) : 386 Mo utilisés, plus d'arrêt du service.
- Site en ligne : inscription et connexion avec un vrai compte, liste des langues et filtre des dialectes, accès direct à une page par son URL, images et audios servis depuis Supabase.

### Ce qui reste à valider

- Le comportement sous charge n'a pas été mesuré. Avec 5 connexions à la base, beaucoup de requêtes lourdes en même temps peuvent attendre plus de 30 secondes.

## 4. Bilan

Le projet s'est déroulé sur six semaines, du 30 octobre au 11 décembre 2026. J'ai reçu une application riche mais qui ne tournait qu'en local, avec des doublons de données, du code dupliqué et des failles de sécurité. Je la laisse consolidée, documentée et en ligne sur Render et Supabase.

En résumé :

- **Objectifs** : les dix objectifs fixés au départ sont atteints. 
- **Sécurité** : les cinq failles trouvées pendant l'audit sont corrigées.
- **Code** : une seule source pour le schéma de la base, les droits d'accès, l'import Glottolog et les messages de l'interface.
- **Nouvelles fonctions** : vignettes en SVG sécurisé, export SVG, ZIP et HTML, 61 pays ajoutés sur la carte.
- **Tests** : 414 tests backend et 214 tests frontend passent, plus 16 tests d'intégration sur une vraie base PostgreSQL.
- **Reprise du projet** : dépôt séparé en backend/ et frontend/, démarrage en une commande avec `./start.sh`.

Les sous-sections suivantes détaillent les objectifs, les difficultés rencontrées, les limites et ce que j'ai appris.

### Objectifs

| Objectif | Statut |
|----------|--------|
| 1. Corriger les doublons de données et la concurrence | ✅ Atteint |
| 2. Refactoriser le code dupliqué | ✅ Atteint |
| 3. Corriger les failles de sécurité et de contrôle d'accès | ✅ Atteint |
| 4. Unifier la gestion du schéma de la base de données | ✅ Atteint |
| 5. Définir un modèle de données et un système de priorités | ✅ Atteint |
| 6. Évaluer l'usage de Supabase | ✅ Atteint, Supabase est utilisé en production |
| 7. Enregistrer les vignettes en SVG et réintroduire le SVG sécurisé | ✅ Atteint (le décor reste une image dans le SVG) |
| 8. Simplifier l'interface (notifications, vue HTML) | ✅ Atteint |
| 9. Déployer l'application | ✅ Atteint, avec les limites de l'offre gratuite |
| 10. Rendre le projet plus simple à prendre en main | ✅ Atteint |

Un « undo » sur plusieurs étapes a été tenté en semaine 5, mais n'a pas abouti.

### Difficultés rencontrées

- **Migration Flyway réécrite** : la réécriture de V1 en semaine 4 a eu un coût à la mise en ligne. La base Supabase avait été créée avec l'ancienne version, et Flyway refusait de démarrer. La marche à suivre documentée a été appliquée après une copie de sauvegarde : colonne manquante ajoutée, empreinte de V1 mise à jour.
- **Mémoire** : avec 512 Mo, Java dépassait la limite et Render arrêtait le service juste après son démarrage.
- **Fichiers** : les images et les audios enregistrés sur le disque disparaissaient en ligne. Il a fallu ajouter un stockage dans Supabase.

### Limites et suites possibles

- L'API gratuite s'endort après environ 15 minutes sans visite : la visite suivante attend environ une minute.
- La clé qui signe les jetons de connexion est recréée à chaque démarrage du serveur. Après un redémarrage, il faut se reconnecter, sinon les actions protégées répondent 401. En ligne, cela arrive à chaque réveil de l'API.
- Les scènes créées avant le nouveau contrôleur de vignettes n'ont pas de dessin enregistré : leur SVG contient seulement l'image d'origine.
- Les scénarios créés sur d'autres machines restent sans images ni audios tant que leurs fichiers ne sont pas transférés.
- L'image Docker utilise Java 23, qui n'est plus maintenu. Il faudrait la passer en Java 21, la version visée par le code.
- Pendant la préparation de la vue HTML, le bouton affiche « Downloading… », comme pour un téléchargement.
- Pistes : rendre la clé des jetons persistante, terminer l'« undo », alléger la vue HTML pour les gros scénarios, rendre les décors des vignettes vectoriels.

### Apprentissages

**Techniques**

- **Docker** : écrire un `Dockerfile` en deux étapes, une pour compiler avec Maven et une pour exécuter sur une image légère, afin de ne pas livrer les outils de compilation. Faire tourner l'application sans droits administrateur, exclure les secrets avec `.dockerignore`, et tester l'image en local avec la même limite de mémoire que l'hébergeur avant de la déployer. Docker a aussi servi aux tests d'intégration : Testcontainers lance une vraie base PostgreSQL le temps des tests.
- **Render et déploiement** : une application qui marche en local ne marche pas forcément en ligne. Le déploiement a fait apparaître des problèmes invisibles en développement : Dockerfile manquant, mémoire dépassée (erreur 502), fichiers perdus parce que le disque est effacé à chaque redémarrage, mise en veille de l'API. Il a aussi fallu configurer le site pour qu'il transmette les appels `/api/*` à l'API sous le même domaine, et comprendre pourquoi c'est nécessaire pour les cookies de session et le CSRF.
- **Mémoire de la JVM** : la mémoire utilisée par Java ne se résume pas au tas : métadonnées des classes, threads et autres zones s'y ajoutent. Il faut fixer des limites pour que l'ensemble tienne dans 512 Mo.
- **Supabase** : utiliser un PostgreSQL hébergé comme base de production, et son stockage de fichiers (bucket privé) à la place du disque local. Les limites de l'offre gratuite, comme les 5 connexions, influencent l'application.
- **Flyway et migrations** : Flyway vérifie l'empreinte de chaque migration déjà appliquée. Réécrire une migration oblige donc à réparer chaque base existante à la main. Documenter la marche à suivre au moment de la réécriture a permis de réparer la base de production sans risque (copie de sauvegarde d'abord).
- **Concurrence et intégrité des données** : verrous `FOR UPDATE`, contraintes d'unicité insensibles à la casse et `ON CONFLICT` pour qu'un double clic ou deux requêtes simultanées ne créent pas de doublons.
- **Sécurité web** : un fichier SVG peut contenir du code. Il faut le nettoyer avant de l'accepter, et un contrôle d'accès dispersé à plusieurs endroits finit par laisser des trous.
- **Documentation d'une API** : décrire chaque champ des DTO dans Swagger (`@Schema`) et documenter le modèle de données avec des diagrammes Mermaid.

**Méthodologiques**

- **Commencer par un audit** : documenter les problèmes avant de toucher au code a permis de fixer des priorités et de vérifier ensuite que chaque point avait été traité.
- **Regrouper avant de corriger** : centraliser la logique (droits, exceptions, schéma de BD) rend les corrections suivantes plus simples et plus sûres.
- **Tester à chaque série de changements** : relancer toute la suite de tests, y compris les tests d'intégration, permet de modifier du code existant sans casser ce qui marchait déjà.
- **Signaler ce qui n'a pas abouti** : noter les limites connues chaque semaine (undo, tests d'intégration pas encore lancés, limites de l'hébergement gratuit) donne une image honnête de l'état réel du projet.
