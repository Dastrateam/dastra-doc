---
description: >-
  Configurez les tests, évaluez les risques, assignez les propriétaires et
  automatisez la collecte des preuves.
---

# Implémentation du projet

Dans la phase **Implémentation**, vous configurez les contrôles, définissez comment ils sont vérifiés et préparez la collecte des preuves. Le projet dispose déjà des frameworks, des contrôles, des tests et des risques importés pendant la phase de conception (voir [Conception du projet](design.md)).

## Statut des tests

{% columns %}
{% column %}
Par défaut, tous les tests du projet ont le résultat **Preuve manquante** : le contrôle existe et le test est défini, mais aucune preuve n'est encore fournie ou collectée.

Tant que le projet n'est pas en phase **Surveillance**, la modification ou la validation des preuves n'est pas recommandée : Dastra affiche un avertissement, sans vous bloquer.

L'onglet **Contexte** du détail d'un test indique d'où vient le test : le **Projet** (nom, statut, description et **Frameworks**) et son **Périmètre**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-project-test-detail.png" alt="Détail d'un test du projet avec son résultat Preuve manquante" width="497"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Configurer les tests de conformité

Chaque contrôle peut être vérifié par un ou plusieurs tests. Un test définit :

* une procédure de vérification ;
* une fréquence d'exécution (par exemple mensuelle, trimestrielle ou annuelle) ;
* un propriétaire.

Un test est manuel, quand il demande une action humaine et une preuve, ou automatisé, par un connecteur Dastra ou personnalisé.

<figure><img src="../../../.gitbook/assets/compliance-project-test-install-connector.png" alt="Installation d'un connecteur sur un test" width="462"><figcaption></figcaption></figure>

### Dupliquer un test

Dans l'onglet **Contrôles** du projet, ouvrez un contrôle : le tableau **Tests (n)** liste ses tests. Le menu **⋯** d'un test propose **Dupliquer**, à côté de **Supprimer la relation**.

**Dupliquer** crée une copie du test, liée au même contrôle. La copie reprend le nom, la description, le type, la fréquence, le propriétaire et le test de la bibliothèque, et reçoit une nouvelle référence. Renommez-la si besoin. Cette action sert par exemple à répéter un même test sur plusieurs applications.

<figure><img src="../../../.gitbook/assets/compliance-implement-1.png" alt="Menu ⋯ d'un test dans la fenêtre d'un contrôle, avec les actions Dupliquer et Supprimer la relation" width="954"><figcaption></figcaption></figure>

## Statut des contrôles et exclusion

Chaque contrôle du projet a un **Statut du contrôle**, modifiable dans la liste de l'onglet **Contrôles** ou dans la fenêtre du contrôle :

| Statut | Signification |
| --- | --- |
| **Non implémenté** | Le contrôle est identifié mais pas encore mis en œuvre. C'est le statut des contrôles ajoutés au projet depuis un framework. |
| **Implémenté** | Le contrôle est en place. Il est validé lorsque tous ses tests réussissent. |
| **Exclu** | Le contrôle ne s'applique pas au projet. |

Pour exclure un contrôle, choisissez **Exclu** : la fenêtre **Justifier l'exclusion du contrôle** s'ouvre. Saisissez la raison dans **Expliquez pourquoi ce contrôle doit être exclu** (2 000 caractères au maximum). La justification est facultative, mais recommandée. Elle s'affiche sur le contrôle et pendant les audits. Elle est reprise dans la déclaration d'applicabilité, où le contrôle exclu est marqué non applicable (voir [Surveillance de la conformité](monitoring.md)).

Un contrôle exclu n'est plus évalué : lors d'un audit, la justification s'affiche à la place de ses tests. Ajouter de nouveau au projet un contrôle exclu, par ajout groupé, le repasse à **Non implémenté** : passez-le à **Implémenté** une fois qu'il est en place.

<figure><img src="../../../.gitbook/assets/compliance-project-control-exclusion-1.png" alt="Fenêtre Justifier l'exclusion du contrôle avec le champ d'explication" width="700"><figcaption></figcaption></figure>

## Assigner un propriétaire à tous les contrôles et tests d'une exigence

Dans l'onglet **Exigences** du projet, le bouton en forme d'utilisateurs, à droite d'une exigence, ouvre la fenêtre **Assigner un propriétaire à tous les contrôles et tests**. Utilisez-la en début d'implémentation, avant l'étape de checklist **Attribuer des propriétaires aux tests**.

1. Cliquez sur le bouton de l'exigence concernée. L'action s'applique à l'exigence et à ses sous-exigences.
2. Dans **Sélectionner un utilisateur à assigner comme propriétaire**, choisissez la personne.
3. Activez **Écraser les assignations de propriétaire existantes** si vous voulez remplacer les propriétaires déjà définis. Sinon, seuls les éléments sans propriétaire sont renseignés.
4. Cliquez sur **Valider**.

Il faut le droit d'écriture sur la conformité opérationnelle.

<figure><img src="../../../.gitbook/assets/compliance-project-mass-assign-owner-1.png" alt="Fenêtre Assigner un propriétaire à tous les contrôles et tests avec la sélection de l'utilisateur et l'option d'écrasement" width="700"><figcaption></figcaption></figure>

## Associer et évaluer les risques

Les contrôles peuvent être liés à un ou plusieurs risques, pour mesurer leur effet sur la réduction du risque. Dans l'onglet **Risques** du projet, cliquez sur un risque pour ouvrir le panneau **Détails du risque**. Vous pouvez y :

* définir l'évaluation initiale (probabilité × impact) et l'évaluation résiduelle, après application des contrôles ;
* choisir le **Traitement du risque** : **Réduction du risque**, **Acceptation du risque**, **Évitement du risque** ou **Transfert du risque**. Le choix se fait une fois les risques initial et résiduel évalués ;
* associer des contrôles avec **Assigner des contrôles**, et des menaces avec **Assigner des menaces**.

<figure><img src="../../../.gitbook/assets/compliance-implement-2.png" alt="Panneau Détails du risque avec les risques initial, courant et résiduel, l'atténuation, les contrôles associés et les menaces associées" width="986"><figcaption></figcaption></figure>

En haut du panneau, une tuile place côte à côte le **Risque initial**, le **Risque courant** et le **Risque résiduel**. Tant que le risque résiduel n'est pas évalué, le risque courant est égal au risque initial.

Le **Risque courant** et l'**Atténuation** n'apparaissent que lorsque le **Traitement du risque** est **Réduction du risque**. Pour un autre traitement, la carte **Contrôles associés** reste vide et invite à choisir la réduction pour associer des contrôles.

* **Atténuation** : la part de l'écart entre le risque initial et le risque résiduel déjà obtenue. C'est la moyenne de l'efficacité des contrôles associés. Les contrôles exclus ne comptent pas.
* **Contrôles associés** : chaque contrôle affiche son efficacité, c'est-à-dire la part de ses tests qui réussissent, avec la mention « {n}/{total} tests réussis ». Un contrôle sans test porte la mention « Aucun test : ce contrôle ne réduit pas encore le risque ». Un contrôle exclu est marqué **Non pris en compte**.

### Visualiser les risques en carte

Dans l'onglet **Risques** du projet, le sélecteur situé au-dessus de la liste bascule de la vue **Tableau**, qui liste chaque risque avec ses scores, à la vue **Cartographie**, qui place les risques sur une matrice probabilité × impact.

La vue **Cartographie** affiche trois matrices côte à côte :

* **Risque initial** : le niveau évalué à l'identification du risque, avant toute mesure de remédiation ;
* **Risque courant** : le niveau à l'instant T, selon l'avancement réel des actions de remédiation et des contrôles ;
* **Risque résiduel** : le niveau attendu une fois toutes les mesures prévues mises en œuvre, c'est-à-dire le risque accepté ou toléré par l'organisation.

Filtrez par **Framework** pour ne voir que les risques d'un référentiel, cliquez sur un risque pour l'ouvrir, ou cliquez sur **Imprimer** pour imprimer la page.

<figure><img src="../../../.gitbook/assets/compliance-project-risks-cartography-1.png" alt="Vue Cartographie des risques d'un projet avec les matrices Risque initial, Risque courant et Risque résiduel"><figcaption></figcaption></figure>

## Lier menaces, risques et contrôles

Les menaces représentent les scénarios concrets pouvant déclencher un risque, par exemple l'injection de données malveillantes, l'absence de supervision ou l'exfiltration d'informations. Une menace peut être liée à un ou plusieurs risques, et elle est indirectement couverte par les contrôles mis en place.

Ce chaînage assure la traçabilité : menace, risque, contrôle, test, preuve. Voir [Menaces](../library/threats.md) pour associer les risques à une menace.

## Installer un connecteur pour automatiser les preuves

Pour certains tests, vous pouvez installer un connecteur Dastra pour automatiser la collecte des preuves. Un connecteur peut par exemple :

* vérifier la présence d'une politique ou d'un contrat ;
* interroger un registre (systèmes d'IA, actifs, incidents, traitements, tiers) ou les audits ;
* répéter un contrôle sans action manuelle.

La liste des connecteurs et leur configuration sont décrites dans [Tests](../library/tests.md). Chaque connecteur est configuré avec une fréquence d'exécution et des paramètres de collecte adaptés au test.

<figure><img src="../../../.gitbook/assets/compliance-project-install-connector-list.png" alt="Liste des connecteurs disponibles à installer" width="461"><figcaption></figcaption></figure>

## Exporter les listes du projet

Les onglets **Contrôles**, **Tests** et **Risques** d'un projet ont chacun un bouton **Exporter**. Il exporte la liste telle qu'elle est affichée : les filtres actifs s'appliquent. Dans la fenêtre d'export, choisissez le format (CSV, Excel ou JSON) et les colonnes à inclure, puis cliquez sur **Télécharger le fichier**.

Le bouton nécessite la permission d'exporter les données opérationnelles du module de conformité. Sans elle, il est désactivé.
