---
description: Gérez votre conformité aux différents frameworks dans Dastra.
---

# Conformité

Le module **Conformité** organise vos frameworks, vos contrôles, vos tests et vos audits pour démontrer votre conformité réglementaire. Dans le menu, **Conformité** donne accès à quatre entrées.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Projets</strong></td><td>Les projets de conformité, leurs phases, leurs audits et vos tâches.</td><td><a href="projects/README.md">README.md</a></td></tr><tr><td><strong>Bibliothèque</strong></td><td>Les frameworks, les contrôles, les tests, les risques et les menaces réutilisables.</td><td><a href="library/README.md">README.md</a></td></tr><tr><td><strong>Périmètres</strong></td><td>Les unités organisationnelles couvertes par un projet.</td><td><a href="scopes.md">scopes.md</a></td></tr></tbody></table>

La quatrième entrée, **Statistiques**, ouvre le tableau de bord de conformité de l'espace de travail (voir [Statistiques](#statistiques)).

***

## Les objets du module

Le module repose sur une chaîne d'objets, depuis les frameworks réglementaires jusqu'aux preuves de conformité.

<figure><img src="../../.gitbook/assets/compliance-object-chain.svg" alt="Chaîne d'objets du module : framework, exigences, contrôles, scénarios de risque, tests, preuves et audits"><figcaption></figcaption></figure>

| Objet | Rôle | Exemples | Liens avec les autres objets |
| --- | --- | --- | --- |
| Framework | Rassemble les exigences d'un cadre réglementaire ou normatif. Il porte aussi une [méthode de notation](library/frameworks/scoring.md). | RGPD, ISO 27701, ISO 27001, AI Act | Il contient plusieurs exigences (1 à N). |
| Exigence | Une obligation issue d'un framework, évaluée lors des audits. Elle peut être marquée comme mesure clé. | Contrôle des accès, gestion des habilitations, journalisation | Elle est mise en œuvre par un ou plusieurs contrôles (N à N). |
| Contrôle | Décrit comment une exigence est appliquée concrètement. | Revue périodique des accès, procédure d'habilitation | Il répond à plusieurs exigences, y compris de frameworks différents. Il est lié à un ou plusieurs risques (N à N) et vérifié par des tests (N à N). |
| Risque | Un événement redouté qui peut avoir un impact négatif sur l'organisation. Il s'affiche sous le nom **Risques** dans l'application. | Accès non autorisé à des données sensibles | Les contrôles préviennent ou réduisent le risque et montrent les mesures de remédiation en place. |
| Test | Vérifie l'efficacité des contrôles et produit des résultats mesurables. | Revue récurrente des accès, délégation de validation | Il vérifie un ou plusieurs contrôles et s'appuie sur plusieurs preuves (1 à N). |
| Campagne de tests | Organise les tests à grande échelle : envoi aux équipes ou aux clients, collecte centralisée des réponses, suivi de l'avancement. | | Elle regroupe des tests. |
| Preuve | Démontre la conformité. | Politiques, procédures, rapports de revue d'accès | Elle est associée à un test et utilisée lors des audits. |
| Audit | Évalue le niveau de conformité : audit interne, auto-évaluation, préparation d'un audit externe. | | Il s'appuie sur les exigences, les contrôles, les tests et leurs preuves. |

## Un contrôle partagé entre plusieurs frameworks

Un contrôle peut répondre à des exigences de plusieurs frameworks. Les tests et les preuves sont partagés, ce qui évite les doublons. Vous pilotez ainsi la conformité de manière transverse.

Par exemple, le contrôle de revue périodique des accès satisfait une exigence du RGPD et une exigence d'ISO 27001. Il est vérifié par un test appuyé par une preuve, et il réduit deux risques.

<figure><img src="../../.gitbook/assets/compliance-shared-control-example.svg" alt="Exemple d'un contrôle partagé par le RGPD et ISO 27001, avec son test, sa preuve et les deux risques qu'il réduit"><figcaption></figcaption></figure>

***

## Statistiques

**Conformité** > **Statistiques** ouvre le **Tableau de bord de conformité**, qui consolide tous les projets de l'espace de travail. Filtrez-le par **Statuts** (phase du projet), **Unités organisationnelles** et **Périmètres**.

Le tableau de bord contient :

* des indicateurs globaux, regroupés ainsi :
  * **Contrôles** : **Total de contrôles**, **Contrôles validés**, **Non implémentés** et **Contrôles orphelins** (sans exigence associée) ;
  * **Tests** : **Total de tests**, **Tests validés**, **Tests en échec** et **Preuves manquantes** ;
  * **Audits** : **Total d'audits**, **Audits terminés** et **Conformité moyenne**, avec la répartition des exigences entre **Conforme**, **Partiellement conforme**, **Non conforme** et **Non applicable** ;
* **Progression des frameworks** : pour chaque framework, le nombre de projets et l'avancement des contrôles, des tests, des exigences et des risques ;
* **Projets par statut** : la répartition des projets selon leur phase ;
* **Conformité par périmètre** : le niveau de conformité de chaque périmètre.

La **Conformité moyenne** est la moyenne des projets non archivés qui répondent aux filtres, chaque projet comptant autant. Dans un projet, une exigence conforme compte 1, une exigence partiellement conforme 0,5 et une exigence notée sa note divisée par l'échelle de sa méthode (une note de 3 sur 5 en CyFun compte 60 %). Le total est rapporté aux exigences applicables de tous les frameworks du projet : un framework pas encore audité fait donc baisser la conformité. Seul l'audit actif de chaque framework est pris en compte.

La répartition entre **Conforme**, **Partiellement conforme**, **Non conforme** et **Non applicable** à côté de cet indicateur compte les audits qui utilisent les statuts de conformité. Dans un audit noté, seules les exigences non applicables y sont comptées : les exigences notées n'apparaissent dans aucun de ces compteurs.

<figure><img src="../../.gitbook/assets/compliance-statistics-1.png" alt="Tableau de bord de conformité avec les indicateurs globaux, la progression des frameworks et la conformité par périmètre"><figcaption></figcaption></figure>
