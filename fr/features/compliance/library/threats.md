---
description: >-
  Documentez les menaces qui peuvent déclencher un risque, reliez-les aux risques
  et fusionnez les doublons de la bibliothèque.
---

# Menaces

Dans Dastra, une menace est le facteur déclencheur d'un risque : elle décrit comment ou pourquoi un risque peut se matérialiser. Une menace ne porte pas d'évaluation chiffrée et n'est pas liée directement aux contrôles.

## Menaces, risques et contrôles

Le modèle Dastra suit une chaîne causale : une menace peut déclencher un risque, des contrôles limitent la survenue ou les effets du risque, et des tests vérifient l'efficacité des contrôles.

| Menace | Risque | Contrôles | Tests |
| --- | --- | --- | --- |
| Absence de supervision des logs IA | Fuite d'informations via requêtes IA | Journalisation, supervision, sensibilisation | Vérification des journaux, audits périodiques |

## Liste des menaces

**Conformité** > **Bibliothèque** > **Menaces** centralise les menaces identifiées. Le tableau affiche leur nom, leur référence et leur date de création ; la colonne des risques liés s'ajoute avec le sélecteur de colonnes. Les filtres sont **Exigences** et **Framework**. Réutiliser les menaces existantes garde une terminologie homogène d'un risque à l'autre.

<figure><img src="../../../.gitbook/assets/compliance-threats-1.png" alt="Bibliothèque de menaces avec la liste des menaces"><figcaption></figcaption></figure>

* **Créer une menace** crée une menace. Sa flèche propose **Importer** (voir [Importer vos données](../../general/import.md)).
* Sélectionnez des lignes pour afficher les actions groupées, dont **Modifier les champs**, **Exporter** et **Fusionner**.

## Créer et modifier une menace

{% columns %}
{% column %}
Cliquez sur **Créer une menace** et renseignez :

* le **Nom de la menace** (160 caractères au plus) ;
* la **Référence** (obligatoire, 50 caractères au plus) ;
* la **Description**, facultative, qui contextualise la menace.

Pour modifier une menace, cliquez sur sa ligne : la fiche s'ouvre, où le nom s'appelle **Nom**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-threats-2.png" alt="Fiche d'une menace avec le bouton Risques liés, le nom, la référence et la description"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Associer des menaces à des risques

Le lien entre une menace et un risque est facultatif : une menace peut contribuer à plusieurs risques, et un risque peut avoir plusieurs menaces. Vous le gérez depuis la menace ou depuis le risque (voir [Risques](risks.md)).

{% columns %}
{% column %}
1. Ouvrez la fiche de la menace et cliquez sur **Risques liés (n)**. Un panneau liste les risques déjà liés.
2. Cliquez sur **Associer des risques**, sélectionnez les risques, puis validez.
3. Pour retirer un lien, cliquez sur l'icône de la ligne (infobulle **Supprimer la liaison**) et confirmez. Seul le lien est supprimé.

Le bouton **Risques liés** existe dans la bibliothèque, dans l'onglet **Menaces** d'un framework et dans l'onglet **Menaces** d'un projet. En lecture seule, le bouton **Associer des risques** et l'icône de retrait sont masqués.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-threats-3.png" alt="Panneau Risques liés d'une menace avec le bouton Associer des risques"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Fusionner des menaces

La bibliothèque de menaces se fusionne comme celle des risques. La fusion n'existe que dans la bibliothèque : le menu **⋯** de la fiche n'est pas proposé dans un projet.

1. Sélectionnez de 2 à 29 menaces, puis cliquez sur **Fusionner** dans les actions groupées. L'action n'apparaît que sous 30 lignes sélectionnées. Dans la fiche d'une menace, utilisez **⋯** > **Fusionner**.
2. Dans l'**Outil de fusion**, choisissez la **Version de référence** et les champs à reporter.

Le fonctionnement est le même que pour les contrôles (voir [Contrôles](controls.md)). La fusion est irréversible. **⋯** > **Supprimer** supprime la menace.
