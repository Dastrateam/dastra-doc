---
description: >-
  Ajoutez l'onglet Registre des traitements à votre Trust Center et choisissez
  les traitements publiés : tous les traitements publiés, ceux qui répondent à
  des conditions, ou une sélection.
---

# Registre des traitements

Cette fonctionnalité ajoute au portail un onglet **Registre des traitements**. Elle s'adresse aux personnes qui configurent le Trust Center et nécessite la fonctionnalité [Registre des traitements](../../ropa/README.md) dans votre abonnement.

## Activer l'onglet

Cochez **Registre des traitements** dans la section **Configuration** de la page d'édition. La section **Registre des traitements** se débloque alors plus bas sur la page, avec le choix des traitements publiés. Voir [Page d'accueil et configuration générale](home.md).

## Choisir les traitements publiés

Dans la section **Registre des traitements**, choisissez l'un des trois modes. Chaque Trust Center a son propre réglage : deux Trust Centers de la même unité organisationnelle peuvent publier des traitements différents.

| Mode | Traitements publiés |
| --- | --- |
| **Publier tous les traitements actifs** | Tous les traitements dont le statut est **Publié**. C'est le mode d'un Trust Center qui n'a jamais été réglé. |
| **Ne publier que les traitements qui répondent à ces conditions** | Les traitements qui répondent aux conditions que vous définissez. |
| **Ne publier que les traitements choisis ci-dessous, quel que soit leur état** | Les traitements que vous choisissez un par un, brouillons compris. |

Changer de mode remplace le réglage en cours : les conditions ou les traitements choisis sont perdus.

<figure><img src="../../../.gitbook/assets/trust-center-ropa-1.png" alt="Section Registre des traitements avec le mode des conditions, deux conditions (Statut et Type) et l'encadré du nombre de traitements publiés" width="994"><figcaption><p>Le mode des conditions et l'encadré qui compte les traitements publiés</p></figcaption></figure>

### Publier selon des conditions

Quand vous choisissez ce mode, une première condition apparaît : **Statut** **Egal à** **Publié**. Modifiez-la ou complétez-la :

1. Dans **Sélectionnez un champ**, choisissez la colonne à comparer. Les champs sont les colonnes du registre des traitements.
2. Choisissez l'opérateur, puis la valeur.
3. Cliquez sur **Ajouter une condition** pour en ajouter une, ou sur **Ajouter un groupe de conditions** pour regrouper plusieurs conditions.
4. Cliquez sur le bouton **Et**, à gauche des conditions, pour passer à **Ou**, et inversement. Le séparateur s'applique à toutes les conditions du groupe : pour combiner **Et** et **Ou**, utilisez un groupe de conditions.

Un Trust Center accepte au plus 10 conditions. Tant qu'une condition est incomplète, l'encadré du nombre de traitements publiés n'apparaît pas.

Par exemple, **Statut** **Egal à** **Publié**, puis **Et** **Type** **Egal à** **Sous-traitant**, publie les seuls traitements publiés que vous réalisez en tant que sous-traitant.

{% hint style="warning" %}
Les conditions remplacent la règle sur le statut. Si vous supprimez la condition sur le **Statut**, les traitements en brouillon qui répondent aux autres conditions sont publiés.
{% endhint %}

### Publier une sélection

Quand vous choisissez ce mode, le champ **Traitements** apparaît. Choisissez les traitements à publier : leur statut n'a pas d'importance. Tant qu'aucun traitement n'est choisi, le registre est vide.

### Un Trust Center par client

Un sous-traitant peut ouvrir un Trust Center par client, chacun publiant ses propres traitements. Pour ne publier que les traitements réalisés pour un client, rattachez-les à ce client de l'une de ces deux façons :

* choisissez-les un par un avec le mode de sélection ;
* ou donnez-leur un tag propre au client, puis, dans le mode des conditions, ajoutez une condition sur le champ **Tags** avec le tag du client.

### Contrôler le nombre de traitements publiés

Sous le réglage, un encadré indique en direct le nombre de traitements que publie le réglage, par exemple « 12 traitements sont publiés ». Il se met à jour à chaque modification, avant l'enregistrement. Vérifiez-le avant d'enregistrer ou de publier le Trust Center.

## Périmètre et affichage

Quel que soit le mode, le registre ne contient que les traitements qui appartiennent à l'unité organisationnelle du Trust Center ou à l'une de ses unités enfants. Un traitement que le réglage ne publie pas reste inaccessible, même avec son adresse directe.

Sur la page publique, les visiteurs disposent aussi d'un filtre **Unité organisationnelle** sur le registre lorsque l'unité du Trust Center a des unités enfants. Il ne propose que l'unité du Trust Center et ses unités enfants.
