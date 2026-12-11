---
description: >-
  Choisissez la méthode avec laquelle les auditeurs notent les exigences d'un
  framework, fixez les seuils à atteindre et désignez les mesures clés.
---

# Méthode de notation

Chaque version d'un framework porte une méthode de notation. Elle fixe ce que l'auditeur saisit pour chaque exigence pendant un audit, et la façon dont Dastra calcule le score, les non-conformités et la cible atteinte ou non. La méthode par défaut reste les statuts de conformité : un framework existant n'est pas modifié.

Ce réglage s'adresse aux responsables de la bibliothèque. Il dépend de votre offre, comme la création d'un framework à partir de zéro. Il demande aussi le droit d'écriture sur la bibliothèque de conformité ; sans ce droit, la carte s'affiche en lecture seule.

## Choisir la méthode

1. Ouvrez **Conformité** > **Bibliothèque** > **Frameworks**, puis le framework.
2. Ouvrez l'onglet **Détails**. La carte **Méthode de notation** se trouve entre **Informations générales** et **Informations de version**.
3. Sous **Méthode**, cliquez sur la méthode voulue.
4. Pour une méthode notée, renseignez les seuils (voir plus bas), puis cliquez sur **Enregistrer**. Le bouton n'est actif qu'après une modification.

La carte reste modifiable sur une version publiée : elle ne dépend pas du mode édition du framework.

<figure><img src="../../../../.gitbook/assets/compliance-scoring-1.png" alt="Carte Méthode de notation d'un framework avec les quatre méthodes, les préréglages CyFun et les trois seuils"><figcaption><p>La carte Méthode de notation, dans l'onglet Détails d'un framework</p></figcaption></figure>

### Les quatre méthodes

| Méthode | Ce que l'auditeur saisit | Échelle |
| --- | --- | --- |
| **Statuts de conformité** (par défaut) | Un statut par exigence : conforme, partiellement conforme, non conforme ou non applicable. | Aucune, pas de seuil |
| **CyberFundamentals (CyFun)** | Deux notes de 1 à 5 par exigence, la maturité de la documentation et celle de l'implémentation. Le score de l'exigence est leur moyenne, arrondie à 0,5 près. | De 1 à 5 |
| **Niveau de maturité** | Un niveau de maturité de 0 (Inexistant) à 5 (Optimisé) par exigence. | De 0 à 5 |
| **Taux de couverture** | Un taux de couverture de 0 à 100 % par exigence. | De 0 à 100 |

Dans les trois méthodes notées, le score d'un audit est la moyenne des scores des exigences notées. Les exigences non applicables ne sont pas comptées.

{% hint style="info" %}
Changer de méthode efface les seuils saisis : ils se règlent dans l'échelle de la méthode choisie.
{% endhint %}

## Fixer les seuils

Les méthodes notées ajoutent trois seuils, tous facultatifs. Sous les champs, la ligne **Échelle de la méthode** rappelle les valeurs acceptées, par exemple « de 1 à 5 » pour CyFun. Une valeur hors de l'échelle est refusée. Les champs proposent des pas de 0,1 en CyFun et en niveau de maturité (2,5 par exemple), et de 1 en taux de couverture.

| Seuil | Effet dans un audit |
| --- | --- |
| **Score cible** | Le score moyen que l'audit doit atteindre. Une exigence notée sous ce score est une non-conformité. |
| **Minimum des mesures clés** | Le score que chaque mesure clé doit atteindre. En dessous, la mesure clé est une non-conformité majeure. Laissé vide, c'est le score cible qui s'applique aux mesures clés. |
| **Minimum par catégorie** | Le score moyen que chaque catégorie doit atteindre. Une catégorie est le chapitre placé juste au-dessus des exigences. À laisser vide si cela ne s'applique pas. |

Sans seuil, aucune exigence n'est considérée comme non conforme sur la base de son score.

### Préréglages CyFun

Avec la méthode CyFun, les boutons **Basic**, **Important** et **Essential** de **Seuils CCB du niveau d'assurance** renseignent les trois seuils d'un clic. Ce sont les seuils du schéma d'évaluation de conformité CyberFundamentals du CCB (Centre pour la Cybersécurité Belgique). Le bouton du niveau dont les valeurs correspondent à vos seuils est mis en évidence.

| Préréglage | Score cible | Minimum des mesures clés | Minimum par catégorie |
| --- | --- | --- | --- |
| **Basic** | 2,5 | 2,5 | vide |
| **Important** | 3 | 3 | vide |
| **Essential** | 3,5 | 3 | 3 |

Vous pouvez ensuite ajuster les valeurs à la main.

## Mesures clés

Une mesure clé est une exigence que le framework juge déterminante. Une mesure clé non conforme est une non-conformité majeure, alors qu'une autre exigence non conforme est une non-conformité mineure. La notion s'applique à toutes les méthodes.

Pour marquer une exigence comme mesure clé, modifiez-la dans l'éditeur du framework et activez **Mesure clé** (voir [Création de framework personnalisé](custom.md)). Comme la méthode, ce réglage dépend de votre offre. Une pastille **Clé** s'affiche ensuite sur l'exigence dans l'arborescence. Seule une version en brouillon peut être modifiée. Un framework importé depuis un modèle ou depuis un fichier JSON ou Excel arrive avec ses mesures clés déjà marquées.

## Cible atteinte ou non

Quand un **Score cible** est fixé, l'audit affiche **Cible n atteinte** ou **Cible n non atteinte**. La cible n'est atteinte que si toutes ces conditions sont réunies :

* toutes les exigences applicables sont notées ;
* le score moyen atteint le score cible ;
* aucune mesure clé n'est sous son minimum ;
* aucune catégorie n'est sous son minimum.

Lorsque la cible n'est pas atteinte, l'audit indique les causes : **Des exigences applicables ne sont pas encore notées**, **Score moyen sous la cible**, **Mesures clés sous leur minimum** ou **Catégories sous leur minimum**. La saisie des notes et la lecture des résultats sont décrites dans [Audits](../../projects/audits.md).

## Verrouillage et recalcul

### Méthode verrouillée après un audit

La méthode est verrouillée dès qu'un audit existe sur la version du framework, y compris un audit archivé : les notes déjà saisies ne voudraient plus rien dire avec une autre méthode. Dastra refuse alors le changement avec le message « La méthode de notation ne peut plus changer une fois le référentiel audité. Créez plutôt une nouvelle version du référentiel. »

### Seuils toujours modifiables

Les seuils restent modifiables, même sur une version publiée et auditée. Modifier un seuil, ou marquer ou démarquer une mesure clé, relance le calcul des audits non archivés : leurs scores, leurs non-conformités et la mention de cible sont mis à jour.

### Nouvelle version

Une nouvelle version reprend la méthode et les seuils de la version dont elle est issue. Une version créée avec **Créer une nouvelle version** reprend aussi ses mesures clés. Une version importée ou issue de la source prend les mesures clés du fichier ou de la source. Elle n'a pas encore d'audit : sa méthode est modifiable. Voir [Versions de framework](versions.md).

## Cas d'un modèle ou d'un fichier importé

Un framework créé à partir d'un modèle Dastra ou importé depuis un fichier arrive avec sa méthode, ses seuils et ses mesures clés. L'onglet **Détails** du modèle les montre en lecture seule avant la création (voir [Import et modèles Dastra](import.md)). Un fichier JSON ou Excel exporté depuis Dastra porte la méthode, les seuils et les mesures clés.

### Réimporter un fichier Excel

Importez le fichier avec la même langue d'interface que celle de l'export, ou cochez les colonnes natives des deux côtés (voir [Import et modèles Dastra](import.md)). Sinon, les colonnes ne sont pas reconnues et l'import est refusé. Dans la même langue, un libellé de méthode modifié ou mal saisi est remplacé sans avertissement par **Statuts de conformité** : gardez le libellé exporté.

### Importer une nouvelle version

Avec **Importer une nouvelle version** (Excel ou JSON) ou une mise à jour depuis la source, la méthode et les seuils du fichier ou du modèle sont ignorés : la version garde ceux de la version précédente. Les mesures clés du fichier sont appliquées. Un fichier sans la colonne **Mesure clé** retire les mesures clés des exigences qu'il contient.
