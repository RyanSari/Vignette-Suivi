---
title: Suivi du projet
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Suivi de projet

Cette page documente l’évolution du projet Vignette semaine par semaine.

---

## Semaine 1 (30 octobre – 5 novembre)

### Objectifs de la période
- Prendre en main le projet et le faire tourner en local
- Faire un état des lieux du backend

### Travail réalisé

!!! abstract "Avancement"
    - [x] Projet installé et lancé en local (mise à jour de Lombok 1.18.36 → 1.18.42 pour qu'il compile)
    - [x] Lecture du backend : auth, scénarios, médias, collaborations, forks, likes/favoris, notifications, Glottolog
    - [x] Rédaction du document « Backend Vignette : résumé des problèmes trouvés » (3 pages)

| Section | Principaux problèmes trouvés |
|---------|------------------------------|
| **1.1 Doublons de données** | Username/email et titres vérifiés deux fois et sensibles à la casse (`Alice` ≠ `alice`) ; invitations refusées ou expirées impossibles à renvoyer ; conditions de concurrence sur les likes/favoris, l'`idx` des médias, `maxUses` des liens d'invitation et les notifications ; même image uploadable plusieurs fois. |
| **1.2 Code dupliqué** | Deux gestionnaires d'exceptions ; droits vérifiés de 4 façons différentes ; `isAdmin` / `requireAuthenticated` copiés dans 5-6 services ; copie de fork incomplète ; schéma de BD géré à 3 endroits ; deux pipelines Glottolog ; méthodes de repository jamais utilisées. |
| **1.3 Sécurité** | SVG/XML acceptés (XSS stockée) ; invitation expirée encore valide ; approbation des forks contournable ; identifiants admin en dur. |

---

## Semaine 2 (6 – 12 novembre)

### Objectifs de la période
- Corriger les sections 1.1 (doublons de données) et 1.2 (code dupliqué) du document

### Travail réalisé

!!! abstract "Avancement"
    - [x] Section **1.1** corrigée, avec tests
    - [x] Section **1.2** corrigée, sauf le schéma de BD
    - [x] Bugs trouvés en chemin : mot de passe (6 caractères côté front, 8 côté back), `LazyInitializationException` sur les tags
    - [ ] Schéma de BD et section 1.3 → reportés à la semaine 3

| Sujet | Ce qui a été fait |
|-------|-------------------|
| Username / email / titres | Une seule vérification, dans le service, insensible à la casse (`…IgnoreCase`) ; le titre est vérifié chez l'auteur du scénario. |
| Concurrence | Verrous `FOR UPDATE` pour l'`idx` des médias et `maxUses` ; likes/favoris/suivi de langue tolèrent un double clic ; notifications identiques non lues pas recréées. |
| Invitations | Une invitation refusée ou expirée peut être renvoyée. |
| Images en double | Refusées dans un même scénario (comparaison par SHA-256). |
| Droits | Un seul endroit : `ScenarioAccessService`. Aspect et classes `*Security` supprimés, `AuthUtils` remplace les copies. |
| Forks | Copie complète (musique de fond, `sourceLabel`, volume), dans `ScenarioForkService`. |
| Nettoyage | `RestExceptionHandler` et `SwaggerConfig` supprimés ; pipeline Glottolog Java supprimé (−29 600 lignes) ; `BootstrapData` passe par `UserService.register` ; `ScenarioService` passe de 842 à 510 lignes. |

---

## Semaine 3 (13 – 19 novembre)

### Objectifs de la période
- Regrouper la base de données en une seule, puis corriger la sécurité (1.3)
- Continuer le refactoring, commencer le modèle de données (DTO)
- Évaluer l'usage de Supabase

### Travail réalisé

!!! abstract "Avancement"
    - [x] Base de données regroupée en une seule
    - [x] Sécurité (section 1.3)
    - [x] Refactoring, Utils, Priority
    - [x] Étude de Supabase
    - [ ] Modèle de données (DTO) ⏳ en cours

| Sujet | Ce qui a été fait |
|-------|-------------------|
| Base de données | PostgreSQL partout (local, tests avec Testcontainers, Supabase en production). Flyway est seul à gérer le schéma (`ddl-auto=validate`), les classes `SchemaMaintenance` sont supprimées, une vingtaine de migrations regroupées en 2. |
| Supabase | C'est un PostgreSQL hébergé : il sert de base de production sans changer de moteur. |
| Sécurité | SVG/XML refusés ; invitation expirée = plus d'accès ; modifier un fork approuvé le renvoie en review ; identifiants admin configurables par variables d'environnement. |
| Refactoring | Nouveaux services `ScenarioDeletionService`, `ThumbnailManagementService`, `AudioManagementService`, `NotificationStream` ; `CountryGeoService` passe de 395 à 137 lignes ; nouvelle classe `util/Text`. |

!!! note "Reste à faire"
    Les deux systèmes de notifications (`Notification` / `GlottologNotification`) existent encore, et `admin` / `admin12345` restent les valeurs par défaut en dev.

---

## Semaine 4 (20 – 26 novembre)

### Objectifs de la période
- Réorganiser le code (`util/`, méthodes de repository à 2-3 paramètres max)
- Remettre le format SVG de façon sécurisée
- Créer un contrôleur pour enregistrer les vignettes en SVG
- Mettre en place le site de suivi

### Travail réalisé

!!! abstract "Avancement"
    - [x] Organisation du code et base de données
    - [x] Retour du SVG sécurisé
    - [x] Nouveau contrôleur vignette SVG
    - [x] Téléchargement des scènes (SVG ou ZIP)
    - [x] Suppression d'un scénario par un admin
    - [x] Documentation et tests
    - [x] Site de suivi du projet (à partir du [template IFT3150](https://github.com/udem-diro/template-projet))
    - [ ] Modèle de données (DTO) ⏳ en cours

| Sujet | Ce qui a été fait |
|-------|-------------------|
| Organisation du code | `AuthUtils` déplacé dans `util/`, `firstNonBlank` et `trimmedOrEmpty` dans `util/Text`. Repositories d'accréditation : méthodes à 2 paramètres max grâce au record `AccreditationScope`. |
| Base de données | `V1__baseline.sql` réécrit à la main : 667 → 393 lignes, plus aucun `ALTER TABLE`. |
| Retour du SVG | Nouveau `SvgSanitizer` : ne garde que le dessin, supprime tout ce qui peut exécuter du code. XML toujours refusé, 5 Mo max. |
| Contrôleur vignette | `VignetteApiController` (POST / GET / PUT) + `VignetteService` : la vignette du Vignette Maker est enregistrée en SVG **avec son dessin** (`vignette_scene_json`), pour pouvoir la rouvrir. |
| Téléchargement | Bouton partout où l'on voit les scènes : SVG (image) ou ZIP (image + prises audio + ambiance + `scenario.txt`), créé dans le navigateur. |
| Suppression | Un admin peut maintenant supprimer n'importe quel scénario depuis le Studio (`canDeleteScenario`). |
| Documentation | README principal réorganisé, un README par dossier du backend, `CONTRIBUTORS.md`, `SECURITY.md`… |
| Tests | 389 tests backend et 205 frontend passent (les 16 tests d'intégration demandent Docker). |

!!! warning "Limites connues"
    - Le décor des vignettes reste une image dans le SVG.
    - Pas encore de bouton « Edit vignette » dans l'interface.
    - Après un redémarrage du serveur, il faut se reconnecter (clé JWT recréée).

### Prochaines étapes
- Terminer le modèle de données (DTO)
- Rendre la clé de signature des jetons persistante entre deux redémarrages
- Faire tourner les tests d'intégration (avec Docker)

---

## Semaine 5 (27 novembre – 3 décembre)

### Objectifs de la période
- Terminer le modèle de données (DTO)
- Regrouper les notifications en un seul système
- Pouvoir visualiser un scénario sans le télécharger
- Faire tourner les tests d'intégration (avec Docker)

### Travail réalisé

!!! abstract "Avancement"
    - [x] Modèle de données et nettoyage des DTO
    - [x] Un seul système de notifications (toasts)
    - [x] Visualisation d'un scénario en HTML, sans téléchargement
    - [x] Tests, y compris les tests d'intégration avec Docker
    - [ ] Annuler (undo) sur plusieurs étapes : tenté, pas abouti

| Sujet | Ce qui a été fait |
|-------|-------------------|
| DTO | `@Schema` avec description et exemple sur chaque champ des 23 DTO de `api/dto/` (valeurs possibles listées pour les statuts) ; noms Swagger uniformisés sans le suffixe `Dto` ; exemples Glottolog corrigés (`language`, `dialect`, `family`) ; 4 DTO jamais utilisés supprimés. Aucun champ renommé : le JSON reçu par le front est identique. |
| Modèle de données | Nouveau document `docs/modele-donnees-dto.md` qui explique les DTO sans avoir à lire les 67 fichiers : un schéma général, puis un diagramme par partie de l'application (scénarios, collaboration, communauté, langues, utilisateurs, admin, Glottolog). Il indique aussi, pour chaque endpoint, ce qu'il reçoit et ce qu'il renvoie, et comment ajouter un nouveau DTO. |
| Notifications | Messages écrits dans la page remplacés par `toast.success` / `toast.error` (vues admin, `ScenarioManageView`, `UserView`, lecteur) ; messages affichés deux fois corrigés (audio, upload d'images, enregistrement rapide, login/register) ; une notification serveur en temps réel déclenche aussi un toast. Toasts passés au-dessus de toutes les fenêtres (`z-index` 1200 → 10000). |
| Vue HTML | Troisième choix « HTML — View in browser » dans le menu de téléchargement : nouvel onglet avec titre, auteur, ambiance et chaque scène (image, prises audio, transcription, glose, traduction). Images et sons intégrés : la page fonctionne seule, même hors ligne. Disponible dans le lecteur, le Studio, la liste des scénarios et les favoris. |
| Tests | 6 nouveaux tests (`scenarioHtmlView.test.js`). 405 tests backend passent, dont les 16 tests d'intégration (lancés avec Docker), et 211 tests frontend ; le build Vite réussit. |

!!! warning "Limites connues"
    - Undo : pas réussi à le faire fonctionner, non inclus.
    - Vue HTML : les sons étant intégrés, la page peut être lourde pour un gros scénario.
    - Le bouton affiche « Downloading… » pendant la préparation de la page HTML.

### Prochaines étapes
- **Déploiement de l'application, prévu la semaine prochaine (semaine 6)**

---

## Semaine 6 (4 – 10 décembre)

### Objectifs de la période
- Mettre l'application en ligne
- Séparer le backend et le frontend dans le dépôt
- Faciliter le démarrage du projet en local et simplifier la documentation
- Corriger les bugs trouvés en chemin

### Travail réalisé

!!! abstract "Avancement"
    - [x] Backend et frontend séparés (`backend/`, `frontend/`)
    - [x] Tableau du modèle de données complété (ce qui est envoyé à chaque requête)
    - [x] Petits pays ajoutés sur les cartes
    - [x] Démarrage en une commande (`./start.sh`)
    - [x] README et documentation simplifiés
    - [x] Corrections de bugs
    - [x] Application en ligne : [site](https://vignette-web-j5qs.onrender.com) et [API](https://vignette-v2fb.onrender.com) sur Render, base Supabase

| Sujet | Ce qui a été fait |
|-------|-------------------|
| Organisation du dépôt | Le Java et les scripts Python passent dans `backend/`, le frontend (ancien dossier `vite`) dans `frontend/` : 471 fichiers déplacés, historique Git conservé. `package.json` renommé `vignette-frontend` ; un seul fichier de configuration (`vite.config.js` au lieu de `vite.config.js` + `vitest.config.js`) ; les 3 workflows CI et les liens de la documentation pointent vers les nouveaux dossiers. |
| Modèle de données | Le tableau des requêtes de `docs/modele-donnees-dto.md` a une nouvelle colonne « Ce qui est envoyé » pour les 24 requêtes (champs, types, valeurs acceptées, champs optionnels) et un exemple de requête HTTP complète. |
| Petits pays | La carte du monde allégée (110m) ne contenait pas une soixantaine de petits pays (Comores, Maurice, Singapour, Malte…). Nouveau module partagé `utils/worldCountryShapes.js` qui ajoute les 61 pays manquants, extraits de la carte 50m (31 Ko au lieu d'environ 750 Ko) par `scripts/build-small-countries.mjs`. Les territoires sans contour (Réunion, Mayotte…) restent trouvables par la recherche. Côté backend, `CountryGeoService` utilise la carte 50m : un clic sur un petit pays le trouve. |
| Démarrage | `./start.sh` remplace une dizaine d'étapes manuelles : vérifie les outils, libère les ports 8081 et 5173, démarre PostgreSQL, crée l'utilisateur et la base si besoin, installe les dépendances manquantes, lance backend et frontend. Ctrl+C arrête tout ; `./start.sh prod` utilise Supabase. |
| Documentation | README racine 288 → 108 lignes, détail dans `backend/README.md` et `frontend/README.md` (nouveaux). `docs/glottolog-import.md` 389 → 225 lignes, réécrit selon le worker Python actuel. Script `migrate_h2_to_postgres.py` (ancienne base H2) supprimé. |
| Bugs corrigés | Filtre « Dialects » de la page Langues (toujours « 0 result(s) ») : filtré par la base (paramètre `level` de `GET /api/languages`) et gardé dans l'URL. Recherche et filtre par langue des scénarios : ne se limitent plus aux 50 premières langues, ignorent les accents, acceptent l'identifiant Glottolog. Scénarios sans coordonnées (216 langues) placés au centre du premier pays de la langue sur le globe. « Learning cards » fictives retirées. `System.out.println` remplacés par le logger Spring. Code mort supprimé (`AudioPanel`, `PaginationControls`, `ScenarioCard` : environ 900 lignes). |
| Mise en ligne | Nouveau `backend/Dockerfile` (compilation Maven, puis JRE léger + Python pour le worker Glottolog, sans droits administrateur). Base Supabase réparée pour Flyway (V1 réécrite après avoir été appliquée). Mémoire limitée pour tenir dans les 512 Mo de l'instance gratuite (386 Mo utilisés). Frontend servi par Render, qui transmet `/api/*` à l'API sous le même domaine (cookies et CSRF sans configuration). Images et audios stockés dans Supabase Storage (`APP_STORAGE_TYPE`), les 14 fichiers existants transférés. |
| Tests | Nouveaux : `SupabaseBlobStoreTest` (7), `CountryGeoServiceTest` (Comores, Maurice, Singapour, Malte, Saint-Marin), `worldCountryShapes.test.js` (4), `languages.test.js` (3). 414 tests backend passent, dont les 16 tests d'intégration (avec Docker), et 214 tests frontend ; le build Vite réussit. Vérifié à la main : image Docker à 512 Mo, site en ligne (langues, filtre des dialectes, accès direct à une page, images et audios depuis Supabase). |


### Prochaines étapes
- **Présentation du projet la semaine du 14 décembre**
