---
description: >-
  Un périmètre regroupe des unités organisationnelles pour définir le champ
  d'application d'un projet de conformité. Créez-les et réutilisez-les.
---

# Périmètres

Un périmètre regroupe des unités organisationnelles pour indiquer à quelle partie de l'organisation s'applique un projet de conformité. Il détermine où la conformité s'applique, pas ce qui s'applique : il ne modifie pas les frameworks.

Un périmètre est défini à partir des unités organisationnelles de l'espace de travail. Il peut représenter l'ensemble de l'entreprise (par exemple _Global_), une direction ou un département (_IT_, _RH_), un site, une filiale ou une activité. Les unités se sélectionnent une à une ou par groupes, en respectant leur hiérarchie.

## Où le périmètre est utilisé

* Chaque projet de conformité a un périmètre, obligatoire. Vous le choisissez à la création du projet, où le sélecteur propose aussi **Créer un périmètre**, et vous pouvez le changer ensuite dans les paramètres du projet.
* Le tableau de bord de conformité se filtre par **Périmètres** et affiche le widget **Conformité par périmètre** (voir [Conformité](README.md#statistiques)).
* Les audits indiquent le périmètre du projet.

Un même périmètre peut servir à plusieurs projets : vous appliquez ainsi un même framework à plusieurs parties de l'organisation et vous comparez leurs résultats.

## Liste des périmètres

**Conformité** > **Périmètres** affiche les périmètres de l'espace de travail dans un tableau, avec notamment leur nom, leurs unités organisationnelles, leur créateur et leur date de création. Cliquez sur une ligne pour ouvrir le périmètre. Le menu de la ligne propose **Modifier** et **Supprimer**.

## Créer un périmètre

{% columns %}
{% column %}
1. Dans **Conformité** > **Périmètres**, cliquez sur **Créer un périmètre**. Un panneau s'ouvre à droite.
2. Renseignez le **Nom** du périmètre (obligatoire), par exemple _Global_ ou _IT et sécurité_.
3. Ajoutez si vous le souhaitez une **Description**.
4. Sélectionnez les **Unités Organisationnelles liées au périmètre**. Un périmètre doit contenir au moins une unité. Le sélecteur propose **Sélectionnez toutes les entités** et **Effacer**.
5. Enregistrez.

Pour un périmètre déjà utilisé, le panneau liste aussi les **Projets associés** : cliquez sur un projet pour l'ouvrir.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/compliance-scopes-1.png" alt="Panneau de création d'un périmètre avec le nom, la description et les unités organisationnelles"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Exemple de périmètre pour toute l'entreprise :

| Champ | Valeur |
| --- | --- |
| Nom | Global |
| Description | Toute l'entreprise |
| Unités organisationnelles | Global, HR, IT, Factory, Sub / Service |

## Bonnes pratiques

* Créez un périmètre global pour les démarches transverses et des périmètres plus restreints pour des projets ciblés.
* Réutilisez les périmètres entre projets pour garder des résultats comparables.
* Donnez aux périmètres des noms explicites, que les équipes métier reconnaissent.
