---
description: >-
  Identifiez et évaluez les risques de la bibliothèque, associez-leur des
  contrôles et des menaces, et fusionnez les doublons.
---

# Risques

Dans Dastra, un risque est un événement redouté susceptible d'avoir un impact négatif sur l'organisation, en lien avec l'utilisation, le développement ou l'exploitation de systèmes, par exemple des systèmes d'IA. Les risques mesurent l'exposition de l'organisation et l'efficacité réelle des contrôles en place.

Un contrôle peut réduire un ou plusieurs risques. Les contrôles sont les mesures de maîtrise du risque : ils réduisent sa probabilité, son impact, ou les deux. Une menace décrit une cause possible du risque (voir [Menaces](threats.md)).

## Liste des risques

**Conformité** > **Bibliothèque** > **Risques** donne une vision globale des risques identifiés. Par défaut, le tableau affiche le nom, la référence interne, les tags, la date de création et les niveaux initiaux d'impact et de probabilité. La description s'ajoute avec le sélecteur de colonnes.

<figure><img src="../../../.gitbook/assets/compliance-risks-1.png" alt="Bibliothèque de risques avec la liste des risques et les filtres"><figcaption></figcaption></figure>

Les filtres sont **Tags**, **Exigences**, **Risque évalué**, **Risques non évalués**, **Avec des contrôles associées**, **Avec des menaces associées** et **Framework**. Ils servent à identifier les risques majeurs, de vérifier leur couverture par des contrôles et de prioriser les efforts.

* **Créer un risque** crée un risque. Sa flèche propose **Importer** (voir [Importer vos données](../../general/import.md)) et **Exporter**.
* Sélectionnez des lignes pour afficher les actions groupées : **Modifier les champs**, **Exporter**, **Fusionner** et **Supprimer**.

## Fiche d'un risque

Cliquez sur **Créer un risque**, renseignez le nom et la référence, puis validez : la fiche du risque s'ouvre. Cliquez sur une ligne de la liste pour ouvrir la fiche d'un risque existant.

La fiche présente, à gauche :

* le **Nom** (240 caractères au plus), la **Référence interne** et les **Tags** ;
* la **Description**, qui qualifie le scénario de risque ;
* le tableau **Contrôles associés (n)**, avec le bouton **Associer des contrôles** ;
* le tableau **Menaces associées (n)**, avec les boutons **Associer des menaces** et **Créer une menace**.

À droite, la carte **Evaluation du risque** porte le **Risque initial**, le **Risque résiduel** et la grille de risques. Le menu **⋯** en haut de la fiche propose **Fusionner** et **Supprimer**.

<figure><img src="../../../.gitbook/assets/compliance-risks-2.png" alt="Fiche d'un risque avec les tableaux des contrôles et des menaces associés et la carte d'évaluation"><figcaption></figcaption></figure>

## Évaluer un risque

Un risque a trois niveaux : deux sont saisis, le troisième est calculé dans un projet.

| Niveau | Saisi ou calculé | Ce qu'il mesure | Où le voir |
| --- | --- | --- | --- |
| **Risque initial** | Saisi : une probabilité et un impact | Le niveau avant la mise en place des contrôles | La carte **Evaluation du risque** de la fiche |
| **Risque résiduel** | Saisi : une probabilité et un impact | Le niveau après application des contrôles associés | La carte **Evaluation du risque** de la fiche |
| **Risque courant** | Calculé, dans un projet seulement | Le niveau à l'instant T, selon l'état réel des actions de remédiation et des contrôles. Il évolue entre le risque initial et le risque résiduel. | La vue **Cartographie** de l'onglet **Risques** d'un projet, le panneau **Détails du risque** et la colonne **Risque courant** du tableau des risques de la fiche d'un contrôle de projet |

La probabilité et l'impact se placent sur une grille de risques. Cette grille est la même pour tous les risques, ce qui garde les évaluations comparables. Comparer le risque initial et le risque résiduel mesure l'efficacité des contrôles et justifie les choix de remédiation. Dans un projet, le risque résiduel ne peut pas dépasser le risque initial.

Le risque courant reste égal au risque initial tant que le risque résiduel n'est pas évalué ou qu'aucun contrôle n'est lié au risque. Il se rapproche ensuite du risque résiduel à mesure que les tests des contrôles liés réussissent. Seul un risque dont le **Traitement du risque** est **Réduction du risque** peut recevoir des contrôles, et sa carte affiche alors le risque courant. Voir [Implémentation du projet](../projects/implement.md).

## Associer des contrôles

{% columns %}
{% column %}
Dans le tableau **Contrôles associés (n)**, cliquez sur **Associer des contrôles**, recherchez et sélectionnez les contrôles, puis validez. Pour retirer un contrôle, cliquez sur l'icône corbeille de sa ligne (**Supprimer**) : seul le lien est supprimé.

L'association montre les leviers de réduction du risque et sert à suivre l'effet des contrôles sur le risque résiduel. Dans un projet, des contrôles ne se lient à un risque que si son **Traitement du risque** est **Réduction du risque**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-risks-3.png" alt="Recherche de contrôles à associer à un risque"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Associer des menaces

Dans le tableau **Menaces associées (n)**, cliquez sur **Associer des menaces** pour relier des menaces existantes, ou sur **Créer une menace** pour en créer une. Une menace décrit l'événement ou la cause qui peut déclencher le risque.

Par exemple, la menace « absence de supervision des logs IA » peut déclencher le risque « fuite d'informations via requêtes IA ». Le lien se gère aussi depuis la fiche d'une menace (voir [Menaces](threats.md)).

## Fusionner des risques

La bibliothèque de risques peut contenir des doublons, comme celles des contrôles et des tests.

1. Sélectionnez de 2 à 29 risques, puis cliquez sur **Fusionner** dans les actions groupées. L'action n'apparaît que sous 30 lignes sélectionnées. Dans la fiche d'un risque, utilisez **⋯** > **Fusionner**.
2. Dans l'**Outil de fusion**, choisissez la **Version de référence** et les champs à reporter. La fusion reprend les tags, les contrôles et les menaces cochés.

Le fonctionnement est le même que pour les contrôles (voir [Contrôles](controls.md)). La fusion est irréversible.
