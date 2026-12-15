---
description: >-
  Publiez la liste de vos sous-traitants dans votre Trust Center : choisissez
  les acteurs, leur ordre et leur description.
---

# Sous-traitants

Cette fonctionnalité ajoute au portail un onglet **Sous-traitants**. Il présente les tiers qui traitent des données personnelles pour votre compte, avec un lien vers leur politique de confidentialité. Elle s'adresse aux personnes qui configurent le Trust Center.

Vous choisissez les sous-traitants parmi les [acteurs](../../mapping/repositories/stakeholders.md) de l'espace de travail. La liste ne dépend pas de l'unité organisationnelle du Trust Center.

## Activer l'onglet

Cochez **Sous-traitants** dans la section **Configuration** de la page d'édition. La section **Sous-traitants** se débloque alors plus bas sur la page. Son titre indique le nombre de sous-traitants affichés, par exemple **Sous-traitants (3)**. Voir [Page d'accueil et configuration générale](home.md).

## Choisir les sous-traitants

1. Ouvrez la section **Sous-traitants** de la page d'édition.
2. Cliquez sur **Ajouter des sous-traitants**.
3. Dans la fenêtre, cochez les acteurs à afficher. Pour retrouver un acteur, utilisez la recherche et les filtres :
   * **Traitements** : les acteurs destinataires des traitements que vous choisissez ;
   * **Référencé en tant que** : le rôle de l'acteur, par exemple sous-traitant.
4. Cliquez sur **Valider**. Les acteurs déjà listés ne sont plus proposés.
5. Enregistrez le Trust Center.

<figure><img src="../../../.gitbook/assets/trust-center-subprocessors-2.png" alt="Fenêtre Ajouter des sous-traitants avec la liste des acteurs et les filtres Traitements et Référencé en tant que, ce dernier ouvert" width="1000"><figcaption><p>La sélection des acteurs à afficher comme sous-traitants</p></figcaption></figure>

## Régler l'affichage de chaque sous-traitant

Chaque ligne de **Sous-traitants affichés** présente le logo de l'acteur, son nom, qui ouvre sa fiche dans un nouvel onglet, et sa politique de confidentialité. Vous pouvez :

* saisir une description courte de 160 caractères au plus, par exemple ce que le sous-traitant fait pour vous. Cette description est propre au Trust Center : elle n'est pas lue dans la fiche de l'acteur ;
* changer l'ordre en faisant glisser la poignée à gauche de la ligne. Le portail respecte cet ordre ;
* retirer un sous-traitant de la liste avec l'icône de corbeille. Cela ne supprime pas l'acteur.

La politique de confidentialité vient de la fiche de l'acteur, dans le champ **Url de la politique de confidentialité**. Un acteur sans cette adresse porte l'avertissement **Aucune politique de confidentialité** : renseignez le champ dans sa fiche. Voir [Acteurs](../../mapping/repositories/stakeholders.md).

<figure><img src="../../../.gitbook/assets/trust-center-subprocessors-1.png" alt="Section Sous-traitants avec trois sous-traitants listés, chacun avec son logo, sa politique de confidentialité et sa description" width="994"><figcaption><p>La section Sous-traitants de la page d'édition</p></figcaption></figure>

## Ce que voient les visiteurs

L'onglet **Sous-traitants** du portail affiche le nombre de sous-traitants et un champ de recherche sur le nom. La liste compte 10 sous-traitants par page. Chaque ligne présente :

* le logo et le nom du sous-traitant, suivis de sa description ;
* le lien **Politique de confidentialité**, quand l'acteur a une adresse ;
* le pays de l'acteur, ou **Monde entier** quand il n'en a pas.

Aucune donnée de contact n'est publiée. Quand la liste est vide, l'onglet affiche **Aucun sous-traitant à afficher**.

<figure><img src="../../../.gitbook/assets/trust-center-subprocessors-3.png" alt="Onglet Sous-traitants du portail public avec la recherche, trois sous-traitants et leur pays" width="1034"><figcaption><p>L'onglet Sous-traitants du portail public</p></figcaption></figure>

## Garder la liste à jour

La liste suit le référentiel des acteurs :

* un acteur supprimé disparaît de tous les Trust Centers ;
* quand vous fusionnez des acteurs, l'acteur conservé remplace les autres dans chaque Trust Center. S'il n'y figurait pas, il reprend la position et la description du premier acteur fusionné ;
* le nom, le logo, le pays et l'adresse de la politique de confidentialité d'un acteur sont ceux de sa fiche : une modification s'y applique aussitôt.

{% hint style="info" %}
Supprimer ou fusionner un acteur modifie la liste publiée sans autre action de votre part. Relisez la section **Sous-traitants** après un nettoyage du référentiel.
{% endhint %}
