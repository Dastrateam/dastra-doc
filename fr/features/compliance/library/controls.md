---
description: >-
  Créez, documentez et reliez les contrôles de la bibliothèque aux exigences,
  aux tests et aux risques, puis fusionnez les doublons.
---

# Contrôles

Un contrôle traduit une exigence en mesure concrète, que l'on peut vérifier et auditer dans le temps. Il peut couvrir plusieurs exigences, être partagé entre plusieurs frameworks et être relié à des tests et à des risques. Les contrôles de la bibliothèque n'ont pas de statut : le statut d'un contrôle (par exemple **Non implémenté**) n'existe que dans un projet.

## Où trouver les contrôles

{% tabs %}
{% tab title="Depuis le framework" %}
Dans l'onglet **Contrôles** d'une fiche de framework, vous voyez les contrôles rattachés aux exigences du framework, leur type de remédiation et les exigences couvertes. Cette vue sert à comprendre la couverture du framework.

Les colonnes des tests et des risques associés ne sont pas affichées par défaut : ajoutez-les avec le sélecteur de colonnes.

<figure><img src="../../../.gitbook/assets/compliance-controls-1.png" alt="Onglet Contrôles d'un framework avec la liste des contrôles et leur type de remédiation"><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Depuis la bibliothèque" %}
**Conformité** > **Bibliothèque** > **Contrôles** liste tous les contrôles de l'organisation, tous frameworks confondus. Les tuiles du haut comptent les contrôles : **Total**, **Orphelins**, **Avec tests**, **Avec risques** et le nombre d'**Associations**. Les filtres sont **Tags**, **Orphelins**, **Exigences** et **Framework**.

* **Créer un contrôle** crée un contrôle. Sa flèche propose **Importer** (voir [Importer vos données](../../general/import.md)).
* Sélectionnez des lignes pour afficher les actions groupées : **Modifier les champs**, **Exporter**, **Fusionner** et **Supprimer**. Le menu d'une ligne propose aussi l'export.

<figure><img src="../../../.gitbook/assets/compliance-controls-2.png" alt="Bibliothèque de contrôles avec les tuiles, les filtres et la liste de tous les contrôles"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

## Créer un contrôle

1. Dans la bibliothèque des contrôles, cliquez sur **Créer un contrôle**.
2. Renseignez le **Libellé du contrôle**. Dastra remplit la **Référence** avec une valeur suggérée, que vous pouvez modifier.
3. Validez : la fiche **Modifier le contrôle** s'ouvre pour compléter le contrôle. Le bouton de suggestion à droite de la **Référence** y propose une autre valeur.

La référence est l'identifiant unique du contrôle dans la bibliothèque. Dastra la propose à partir du contexte du contrôle et des conventions de nommage ; vous pouvez la modifier.

<figure><img src="../../../.gitbook/assets/compliance-controls-4.png" alt="Fenêtre de création d'un contrôle avec la référence suggérée" width="700"><figcaption></figcaption></figure>

## Fiche d'un contrôle

{% columns %}
{% column %}
La fiche **Modifier le contrôle** se compose de ces champs :

* **Libellé du contrôle** (obligatoire) : l'action ou la mesure mise en œuvre ;
* **Référence** (obligatoire) ;
* **Description** (facultative) ;
* **Type de remédiation** (obligatoire) : **Préventif** si le contrôle vise à éviter la survenue d'un risque (formation, règles d'accès, validation avant mise en production), **Atténuation** s'il vise à réduire l'impact ou la probabilité d'un risque existant (supervision, détection, plan de mitigation) ;
* **Tags**, pour catégoriser les contrôles, les rechercher et les filtrer.

Trois sections repliables suivent : **Exigences associées (n)**, **Tests associés (n)** et **Risques associés (n)**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-controls-3.png" alt="Fiche d'un contrôle avec les champs et les sections Exigences, Tests et Risques associés"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Associer des exigences

Dans **Exigences associées (n)**, cliquez sur **Associer des exigences**. Un contrôle peut répondre à plusieurs exigences d'un même framework et à des exigences de frameworks différents. La fenêtre affiche un framework à la fois, avec un récapitulatif des exigences sélectionnées, regroupées par framework. Dans la fiche du contrôle, la section **Exigences associées (n)** regroupe les exigences par framework, avec le numéro de version à côté du nom (par exemple _Version 2_). Vous pouvez ainsi relier un contrôle interne à un framework réglementaire et créer des ponts entre frameworks.

<figure><img src="../../../.gitbook/assets/compliance-controls-6.png" alt="Fenêtre d'association d'un contrôle à des exigences, avec un framework à la fois et le récapitulatif par framework"><figcaption></figcaption></figure>

### Associer des tests

Les [tests](tests.md) vérifient l'existence, l'application et l'efficacité d'un contrôle. Dans **Tests associés (n)**, deux boutons sont proposés : **Associer des tests** pour relier des tests existants, et **Créer un test** pour en créer un.

{% columns %}
{% column %}
Pour être aidé par l'IA :

1. Cliquez sur **Associer des tests**.
2. Choisissez **Sélectionner ou générer des tests par IA**.
3. Parcourez les **Tests existants** de la bibliothèque, puis les **Nouveaux tests** que l'assistant propose de créer.
4. Sélectionnez ceux que vous voulez et validez.

L'option demande l'abonnement IA du module Conformité et le droit d'écriture sur la bibliothèque. Chaque appel consomme 1 crédit IA.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-controls-5.png" alt="Fenêtre Sélectionner ou générer des tests par IA avec les tests existants et les nouveaux tests"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Associer des risques

Dans **Risques associés (n)**, cliquez sur **Associer des risques** pour relier des [risques](risks.md) existants, ou sur **Créer un risque** pour en créer un depuis la fiche. L'association montre les risques qu'un contrôle couvre et permet d'évaluer son effet sur le risque résiduel.

## Fusionner des contrôles

Au fil du temps, la bibliothèque peut contenir des contrôles redondants, issus de frameworks différents. Fusionnez-les en un seul contrôle de référence.

Le rapprochement est entièrement manuel : Dastra ne détecte pas les doublons, c'est à vous de choisir les contrôles à consolider.

1. Dans la bibliothèque, ou dans un projet, sélectionnez de 2 à 29 contrôles. L'action groupée **Fusionner** n'apparaît que sous 30 lignes sélectionnées.
2. Cliquez sur **Fusionner**. Vous pouvez aussi ouvrir un contrôle et choisir **⋯** > **Fusionner** : une étape permet alors de choisir les autres contrôles.
3. Dans l'**Outil de fusion**, choisissez le contrôle à conserver avec le bouton radio de sa colonne : il porte l'étiquette **Version de référence**.
4. Dans les autres colonnes, étiquetées **Conserver sélection**, cochez les champs à reporter sur la version de référence. **Sélectionner tout** coche toute la colonne.
5. Confirmez. Les autres contrôles sont supprimés, et les contrôles de projet issus des contrôles supprimés sont rattachés au contrôle conservé.

Pour un contrôle de la bibliothèque, la fusion reprend les tags, les risques, les tests et les exigences cochés. Pour un contrôle de projet, elle reprend les exigences, les tests, les risques, les tags et le propriétaire.

<figure><img src="../../../.gitbook/assets/compliance-controls-7.png" alt="Sélection de plusieurs contrôles et menu d'actions groupées avec l'option Fusionner"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/compliance-controls-8.png" alt="Tableau de comparaison côte à côte des contrôles avec sélection des valeurs à conserver"><figcaption><p>L'Outil de fusion affiche les contrôles côte à côte, une colonne par contrôle</p></figcaption></figure>

{% hint style="warning" %}
La fusion est irréversible. Vérifiez les associations de chaque contrôle avant de confirmer.
{% endhint %}

Cas d'usage courants :

* plusieurs imports de frameworks ont créé des contrôles équivalents : la fusion les regroupe en un seul contrôle ;
* un contrôle qui couvre à la fois ISO 27001 et l'AI Act peut s'obtenir en fusionnant les contrôles issus de chaque framework ;
* avant un audit, supprimer les contrôles orphelins ou redondants rend le tableau de bord plus lisible.
