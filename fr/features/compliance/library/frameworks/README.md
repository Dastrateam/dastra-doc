---
description: >-
  Parcourez les frameworks de la bibliothèque, ouvrez leur fiche, et choisissez
  comment en créer un : modèle, fichier ou création personnalisée.
---

# Frameworks

Un framework regroupe des exigences, des contrôles, des risques et des menaces. Vous l'ajoutez ensuite à vos projets de conformité. Il porte aussi une [méthode de notation](scoring.md), qui fixe la façon dont les auditeurs évaluent ses exigences.

## Liste des frameworks

Ouvrez **Conformité** > **Bibliothèque** > **Frameworks**. La liste affiche les frameworks de votre organisation : ceux que vous avez créés, ceux que vous avez importés depuis un modèle Dastra et ceux que vous avez importés depuis un fichier.

<figure><img src="../../../../.gitbook/assets/compliance-library-frameworks-1.png" alt="Liste des frameworks de la bibliothèque avec le menu latéral et la jauge des frameworks utilisés"><figcaption></figcaption></figure>

Utilisez la recherche et les filtres **Statut** (brouillon ou publié) et **Langue du framework**. **Voir la corbeille** affiche les frameworks déplacés dans la corbeille.

Chaque carte montre :

* le logo et le nom du framework ;
* **Version n** et, pour une version en brouillon, le badge **Brouillon** ;
* le badge **Mise à jour disponible** quand une version plus récente du modèle d'origine existe (voir [Versions de framework](versions.md)) ;
* le nombre d'exigences, de contrôles, de tests et de risques.

Le menu de la carte propose **Détails**, **Modifier** et **Exporter**. Quand la bibliothèque est vide, la page propose directement **Importer un framework** et **Créer un framework**.

Au bas du menu latéral, la jauge des frameworks utilisés indique votre consommation de crédits. Le quota est commun à toute l'organisation, et pas seulement à l'espace de travail. Les versions d'un framework ne consomment pas de crédit.

## Créer et faire évoluer un framework

Cliquez sur **Créer un framework** : la fenêtre propose de partir d'un modèle, de partir de zéro ou d'importer un fichier. Les pages suivantes détaillent chaque méthode, ainsi que les versions et la notation.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Import et modèles Dastra</strong></td><td>Partez d'un modèle de la bibliothèque, ou importez un fichier JSON ou Excel.</td><td><a href="import.md">import.md</a></td></tr><tr><td><strong>Création de framework personnalisé</strong></td><td>Construisez votre propre framework chapitre par chapitre.</td><td><a href="custom.md">custom.md</a></td></tr><tr><td><strong>Versions de framework</strong></td><td>Faites évoluer un framework sans modifier les projets qui l'utilisent.</td><td><a href="versions.md">versions.md</a></td></tr><tr><td><strong>Méthode de notation</strong></td><td>Choisissez comment les exigences sont notées en audit, et fixez les seuils.</td><td><a href="scoring.md">scoring.md</a></td></tr></tbody></table>

## Fiche d'un framework

Cliquez sur une carte pour ouvrir la fiche du framework.

<figure><img src="../../../../.gitbook/assets/compliance-frameworks-1.png" alt="Fiche d'un framework avec ses onglets, les boutons Publier et Modifier et le menu Actions"><figcaption></figcaption></figure>

Sous le nom, la fiche indique la version, la mention **Version actuelle** et le statut. Le nom et le logo se modifient directement dans l'en-tête.

Les boutons en haut à droite sont :

* **Publier** ou **Annuler publication**, selon le statut ;
* **Modifier**, qui ouvre l'éditeur du framework. Il est désactivé sur une version publiée, dont les exigences sont verrouillées : créez une version pour les faire évoluer ;
* **Actions** : **Exporter** (PDF, Word, Excel, JSON, HTML ou Markdown), **Dupliquer** et **Déplacer dans la corbeille**. Dans la corbeille, le menu propose **Restaurer** et **Supprimer**.

Les onglets présentent le contenu du framework :

* **Exigences** : l'arborescence des chapitres et des exigences, en lecture seule ;
* **Contrôles**, **Tests**, **Risques** et **Menaces** : les objets rattachés au framework (voir [Contrôles](../controls.md), [Tests](../tests.md), [Risques](../risks.md) et [Menaces](../threats.md)) ;
* **Détails** : les cartes **Informations générales** (statut, langue, site web, description), **Méthode de notation** et **Informations de version** ;
* **Versions** : l'historique des versions.
