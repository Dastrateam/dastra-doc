---
description: >-
  Ajoutez les frameworks d'un projet de conformité et choisissez les contrôles,
  tests et risques à importer.
---

# Conception du projet

La phase de conception, nommée **Exigences** dans l'application, sert à ajouter les frameworks du projet et à choisir les contrôles, tests et risques à importer. Pour une vue d'ensemble des phases, voir [Projets](README.md).

Le périmètre et les utilisateurs du projet se définissent à sa création : voir [Créer un projet](README.md#creer-un-projet).

<figure><img src="../../../.gitbook/assets/compliance-project-steps-requirements.png" alt="Les phases du projet de conformité, avec la phase Exigences" width="500"><figcaption></figcaption></figure>

## Ajouter un framework

Un projet de conformité repose sur un ou plusieurs frameworks : des frameworks standards, internes ou personnalisés. L'ajout d'un framework importe ses exigences et, selon vos choix, ses contrôles, ses tests et ses risques. Vous pouvez ajouter plusieurs frameworks successivement au même projet.

1. Sur la **Vue d'ensemble** du projet, cliquez sur **Ajouter un framework au projet**.
2. À l'étape **Sélection du framework**, cliquez sur **Ajouter** sur la carte du framework. **Aperçu** détaille son contenu.
3. À l'étape **Sélection des contrôles**, choisissez **Importer tous les contrôles du framework** ou **N'importer aucun contrôle, je veux implémenter moi-même le framework**, puis cliquez sur **Suivant**.
4. À l'étape **Sélection des risques**, choisissez **Importer tous les risques du framework** ou **Importer aucun risque, je veux implémenter moi-même le framework**, puis cliquez sur **Suivant**.
5. À l'étape **Résultat**, vérifiez l'aperçu des éléments qui seront ajoutés à votre projet : contrôles, tests, risques et menaces, chacun avec son état. Cliquez sur **Valider**.

<figure><img src="../../../.gitbook/assets/compliance-project-add-framework-selection.png" alt="Sélection d'un framework à ajouter au projet"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compliance-design-1.png" alt="Étape Sélection des contrôles avec les options d'import des contrôles du framework"><figcaption></figcaption></figure>

Seules les versions publiées d'un framework sont proposées. Lorsque plusieurs versions publiées existent, choisissez la version dans la liste **Version à installer** affichée à l'étape **Sélection des contrôles**, à côté du nom du framework ; la version actuelle est présélectionnée.

Le projet reste rattaché à la version installée. Lorsqu'elle n'est plus la version actuelle, la carte du framework dans la vue d'ensemble du projet affiche le badge **Mise à jour disponible**. Le passage à une autre version se fait manuellement avec l'action **Mettre à jour la version du framework**, impossible tant qu'un audit est en cours dans le projet (voir [Versions de framework](../library/frameworks/versions.md)).

## Mutualiser les contrôles entre frameworks

Lorsque plusieurs frameworks sont ajoutés au projet, Dastra détecte les contrôles communs. Un contrôle déjà présent dans le projet n'est pas importé une seconde fois : sa mise en œuvre couvre aussi les exigences du nouveau framework. Sur la carte d'un framework à l'étape **Sélection du framework**, le pourcentage indique la part de ses contrôles déjà présents dans le projet.

## Initialisation des contrôles et des tests

Les contrôles importés sont ajoutés au projet avec le statut **Non implémenté** : il reste à les mettre en œuvre, puis à passer leur statut à **Implémenté** (voir [Statut des contrôles et exclusion](implement.md#statut-des-controles-et-exclusion)). Leurs tests sont rattachés aux contrôles, avec le résultat **Preuve manquante** : aucune preuve n'est encore collectée.

<figure><img src="../../../.gitbook/assets/compliance-project-requirements-frameworks-overview.png" alt="Vue d'ensemble du projet avec les frameworks importés" width="551"><figcaption></figcaption></figure>

## Préparation de l'analyse des risques

Les risques importés avec un framework servent de base à l'évaluation du risque initial et de point de référence pour le calcul du risque résiduel après application des contrôles. Pour les évaluer, voir [Implémentation du projet](implement.md#associer-et-evaluer-les-risques).

<figure><img src="../../../.gitbook/assets/compliance-project-risks-matrix.png" alt="Matrice de risques du projet" width="508"><figcaption></figcaption></figure>

## Retirer un framework du projet

Sur la **Vue d'ensemble** du projet, le menu **⋯** de la carte d'un framework propose **Retirer le framework**. Dastra supprime alors du projet les contrôles, tests, risques et menaces rattachés uniquement à ce framework. Un contrôle que le projet applique encore par un autre framework est conservé. Les audits archivés de ce framework sont supprimés avec lui, évaluations comprises.

Le retrait est impossible tant qu'un audit de ce framework n'est pas archivé (voir [Audits](audits.md)).

Passez ensuite à la phase **Implémentation** (voir [Implémentation du projet](implement.md)).
