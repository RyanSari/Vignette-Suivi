---
title: Références
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Références

Cette page rassemble les principales sources et ressources utilisées dans le cadre du projet, et précise comment elles ont contribué au travail réalisé.

## Références utilisées

### Documentation technique

**Spring Framework.** *Reference Documentation* (gestion des exceptions).
https://docs.spring.io/spring-framework/reference/

Utilisée pour comprendre le fonctionnement de l'aspect `@OwnerOrAdminOperation`.

**Spring Security.** *Reference Documentation*.
https://docs.spring.io/spring-security/reference/

Utilisée pour regrouper les 4 mécanismes de contrôle des droits en un seul et corriger les accès (invitations expirées, forks).

**Hibernate ORM.** *Documentation*.
https://hibernate.org/orm/documentation/

Utilisée pour comprendre le comportement de `ddl-auto` et le verrouillage des entités.

**Flyway.** *Documentation*.
https://documentation.red-gate.com/flyway

Utilisée pour gérer le schéma de la base de données à un seul endroit, via les migrations.

**PostgreSQL.** *Documentation*.
https://www.postgresql.org/docs/

Utilisée pour les contraintes d'unicité, les index sur expression (`lower()`) et `INSERT ... ON CONFLICT`, afin de supprimer les doublons sensibles à la casse et les conditions de concurrence.

**Glottolog.** *Base de données de langues*.
https://glottolog.org

Source des données de langues utilisées par les pipelines d'import de Vignette.

**Swagger / OpenAPI.** *Annotations Swagger Core (`@Schema`)*.
https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Annotations

Utilisée pour documenter chaque champ des DTO (description, exemple, valeurs possibles) dans la documentation Swagger de l'API.

**Mermaid.** *Documentation*.
https://mermaid.js.org

Utilisée pour écrire les diagrammes du modèle de données (`docs/modele-donnees-dto.md`), affichés directement par GitHub.

**Testcontainers.** *Documentation*.
https://testcontainers.com

Utilisée pour lancer les tests d'intégration sur une vraie base PostgreSQL dans Docker.

**Supabase.** *Documentation*.
https://supabase.com/docs

Utilisée pour évaluer Supabase comme base de données de production (PostgreSQL hébergé).

### Sécurité

**MDN Web Docs.** *Content Security Policy (CSP)*.
https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

Utilisée pour limiter l'exécution de scripts lors de l'affichage des vignettes SVG.

### Frontend

**MDN Web Docs.** *Window.open()*.
https://developer.mozilla.org/en-US/docs/Web/API/Window/open

Utilisée pour ouvrir la vue HTML d'un scénario dans un nouvel onglet sans qu'il soit bloqué comme pop-up.

**MDN Web Docs.** *FileReader.readAsDataURL()*.
https://developer.mozilla.org/en-US/docs/Web/API/FileReader/readAsDataURL

Utilisée pour intégrer les images et les sons directement dans la page HTML d'un scénario, afin qu'elle fonctionne hors ligne.

### Vidéos

**Programming w/ Professor Sluiter.** *What is a DTO? Data Transfer Object* (YouTube).
https://www.youtube.com/watch?v=F9M9bUq-0Z0

Utilisée pour comprendre ce qu'est un DTO et pourquoi on l'utilise entre l'API et le front, avant de documenter et nettoyer les DTO de Vignette (semaine 5).

**YouTube.** *Autres tutoriels vidéo* (semaine 3, 4 et 5).

Utilisés pour comprendre les autres notions travaillées cette semaine.

### Projet et outils

**Document d'audit interne.** *Backend Vignette : résumé des problèmes trouvés*, semaine 1 du projet. [PDF](rendus/semaine1-audit-backend.pdf)

Point de départ de tout le travail : liste des problèmes de doublons, de code dupliqué et de sécurité à corriger.

**Comptes rendus internes.** Résumé détaillé des modifications, des tests et des limites connues, repris dans la page [Suivi](suivi.md) :

- *Backend Vignette : travail réalisé* (semaine 4). [PDF](rendus/semaine4-travail-realise.pdf)
- *Vignette : travail réalisé (suite)* (semaine 5). [PDF](rendus/semaine5-travail-realise-suite.pdf)
- *Vignette : travail réalisé (suite)* (semaine 6). [PDF](rendus/semaine6-travail-realise-suite.pdf)

**Département d'informatique et de recherche opérationnelle (UdeM).** *Template de site de projet IFT3150*.
https://github.com/udem-diro/template-projet

Base du présent site de suivi.

**Zensical.** *Documentation*.
https://zensical.org

Générateur de site statique utilisé pour construire ce site.

## Utilisation de l'intelligence artificielle

**Claude (Claude Code) — Anthropic**

Utilisé comme assistant de développement sur le backend, principalement pour :

- explorer et comprendre le code existant (repérer où une logique est définie et utilisée) ;
- explication pour corriger des bugs ;
- rédiger les commentaires du code ;
- repérer et supprimer le code inutilisé ou écrit en double;
- comprendre comment fonctionne flyway (causée par une difficulté à comprendre la documentation);
- aide dans la rédaction de certains tests.

Les modifications proposées ont été relues et testées avant d'être conservées dans le projet.