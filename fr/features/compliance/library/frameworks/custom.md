---
description: >-
  Créez votre propre framework : chapitres, exigences, mesures clés et
  association de contrôles, avec l'aide de l'IA pour les références et les
  contrôles.
---

# Création de framework personnalisé

Un framework personnalisé traduit un cadre propre à votre organisation en éléments exploitables dans Dastra : politique interne, référentiel sectoriel, démarche IA, sécurité, qualité ou gouvernance. Cette méthode dépend de votre offre. Elle consomme un crédit de framework, comme un import.

## Créer le framework

{% columns %}
{% column %}
1. Dans **Conformité** > **Bibliothèque** > **Frameworks**, cliquez sur **Créer un framework**, puis sur **À partir de zéro**.
2. Ajoutez si vous le souhaitez un logo, puis renseignez le **Nom du framework** (120 caractères au plus, par exemple _Custom IA_ ou _PSSI-IA, Démo_) et la **Langue du framework**. Le nom et la langue sont obligatoires.
3. Cliquez sur **Créer**.

Le framework est ajouté à la bibliothèque à l'état brouillon et sa fiche s'ouvre. La langue reste modifiable dans l'onglet **Détails**.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-1.png" alt="Fenêtre de création d'un framework avec le logo, le nom et la langue"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Ouvrir l'éditeur

Un framework nouvellement créé est vide et sa fiche est en lecture seule. Cliquez sur **Modifier** : l'éditeur s'ouvre et affiche **Votre framework est vide**, avec les boutons **Créer chapitre** et **Créer exigence**. Le lien **Revenir à la vue détails du framework** ramène à la fiche.

Depuis la fiche, **Publier** et le menu **Actions** restent disponibles : **Exporter** (PDF, Word, Excel, JSON, HTML ou Markdown), **Dupliquer** et **Déplacer dans la corbeille**. **Restaurer** rétablit un framework de la corbeille, **Supprimer** l'efface définitivement.

<figure><img src="../../../../.gitbook/assets/compliance-custom-2.png" alt="Éditeur d'un framework vide avec les boutons Créer chapitre et Créer exigence"><figcaption></figcaption></figure>

{% hint style="warning" %}
L'éditeur n'est disponible que pour une version en brouillon. Les exigences d'une version publiée sont verrouillées et **Modifier** est désactivé : créez une version pour les faire évoluer (voir [Versions de framework](versions.md)). Le nom, le logo et la description restent modifiables, ainsi que la **Langue du framework**, l'**Url du site web** et, selon votre offre, la [méthode de notation](scoring.md).
{% endhint %}

## Structurer en chapitres

Dastra accepte des chapitres racine et des sous-chapitres, sur deux niveaux au plus.

{% columns %}
{% column %}
Cliquez sur **Créer chapitre** et renseignez :

* **Référence** : obligatoire, 50 caractères au plus. Elle doit être unique dans le framework, et Dastra vérifie sa disponibilité pendant la saisie ;
* **Nom** : obligatoire, 200 caractères au plus.

Utilisez les chapitres pour regrouper par grands thèmes, par exemple gouvernance, sécurité, exploitation ou usages.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-3.png" alt="Fenêtre de création d'un chapitre"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Créer une exigence

Une exigence exprime ce que l'organisation doit respecter. Elle relie le framework aux contrôles.

{% columns %}
{% column %}
Cliquez sur **Créer exigence** et renseignez :

* **Référence** : obligatoire, 50 caractères au plus ;
* **Nom** : obligatoire, 200 caractères au plus ;
* **Description** : facultative, 4 000 caractères au plus.

Dastra peut proposer une référence cohérente avec le nom de l'exigence, son chapitre parent et le contexte du framework. Vous pouvez la modifier.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-4.png" alt="Fenêtre de création d'une exigence avec la référence proposée"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Marquer une exigence comme mesure clé

Le commutateur **Mesure clé** n'apparaît pas dans la fenêtre de création.

{% columns %}
{% column %}
1. Dans l'éditeur, cliquez sur l'exigence pour afficher sa carte.
2. Cliquez sur **Modifier** sur la carte.
3. Activez **Mesure clé** : une mesure clé non conforme est une non-conformité majeure.
4. Cliquez sur **Enregistrer**.

Une pastille **Clé** s'affiche ensuite sur l'exigence dans l'arborescence. Seules les exigences peuvent être des mesures clés, pas les chapitres. L'effet dans les audits est décrit dans [Méthode de notation](scoring.md).
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-5.png" alt="Carte d'une exigence en modification avec le commutateur Mesure clé"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Organiser les chapitres et les exigences

Le menu de chaque élément de l'arborescence propose :

* **Renommer**, pour un chapitre ;
* **Déplacer vers**, pour choisir un autre chapitre ou la **Racine du framework** ;
* **Supprimer**.

Vous pouvez aussi réordonner les éléments par glisser-déposer. Chaque exigence affiche le nombre de contrôles, de tests et de risques liés, ce qui donne son niveau de couverture.

<figure><img src="../../../../.gitbook/assets/compliance-custom-6.png" alt="Menu de déplacement d'une exigence dans l'arborescence du framework" width="730"><figcaption></figcaption></figure>

## Associer des contrôles à une exigence

Les contrôles sont les mesures concrètes qui démontrent la conformité à une exigence. Ouvrez l'exigence : le bouton **Associer des contrôles** ouvre une fenêtre qui propose deux options. Son menu propose aussi **Créer un contrôle**, pour en créer un nouveau.

<figure><img src="../../../../.gitbook/assets/compliance-custom-7.png" alt="Choix entre associer des contrôles existants ou créer ou associer avec l'IA"><figcaption></figcaption></figure>

### Associer des contrôles existants

{% columns %}
{% column %}
Choisissez **Associer des contrôles**, sélectionnez un ou plusieurs contrôles déjà présents dans la bibliothèque et rattachez-les à l'exigence. Un même contrôle peut répondre à plusieurs exigences : il est alors mutualisé entre elles.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-8.png" alt="Liste des contrôles existants à associer à une exigence"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Créer ou associer avec l'IA

{% columns %}
{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-custom-9.png" alt="Fenêtre Créer ou associer avec IA avec les contrôles existants et les nouveaux contrôles proposés"><figcaption></figcaption></figure>
{% endcolumn %}

{% column %}
Choisissez **Créer ou associer avec IA**. À partir du contenu de l'exigence, du contexte du framework et des contrôles de la bibliothèque, l'assistant repère les contrôles existants pertinents et propose de créer ceux qui manquent. Un contrôle créé de cette façon reprend sa description, son rattachement à l'exigence et les tests associés. L'option demande l'abonnement IA du module Conformité et le droit d'écriture sur la bibliothèque, et chaque appel consomme 1 crédit IA.
{% endcolumn %}
{% endcolumns %}
