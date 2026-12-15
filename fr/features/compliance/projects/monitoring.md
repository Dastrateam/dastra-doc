---
description: >-
  Collectez les preuves avec des campagnes de tests, suivez la conformité dans
  le temps et exportez la déclaration d'applicabilité.
---

# Surveillance de la conformité

Dans la phase **Surveillance**, vous collectez les preuves avec des campagnes de tests récurrentes et vous suivez l'évolution de la conformité dans le temps.

## Suivi global des contrôles et des tests

Dans la zone **Contrôles & tests** de la **Vue d'ensemble** du projet, quatre indicateurs résument l'état du projet :

* **Statut des contrôles** : la proportion de contrôles validés, c'est-à-dire implémentés avec tous leurs tests réussis ;
* **Implémentation** : les contrôles **Implémenté** et **Non implémenté**. Les contrôles exclus ne sont comptés dans aucun des deux. Les contrôles importés avec un framework partent à **Non implémenté** : cet indicateur progresse à mesure que vous les passez à **Implémenté** ;
* **État des tests** : les tests réussis, les preuves manquantes et les tests qui échouent ;
* **Fraîcheur des tests** : les tests à jour et les tests expirés qui demandent une nouvelle preuve.

<figure><img src="../../../.gitbook/assets/compliance-project-monitoring-overview.png" alt="Vue d'ensemble d'un projet en phase Surveillance avec les indicateurs des contrôles et des tests" width="748"><figcaption></figcaption></figure>

### Historique du projet

Sous ces indicateurs, le graphique **Historique du projet** montre l'évolution du projet dans le temps. Choisissez la période avec le sélecteur de dates (3 ans au maximum), puis réglez :

* **Unité de temps** : **Jour**, **Semaine**, **Mois** ou **An** ;
* **Métrique** : **Tests**, **Contrôles**, **Exigences**, **Risques** ou **Conformité**.

Ce graphique sert à montrer la progression de la conformité à la direction ou aux auditeurs.

<figure><img src="../../../.gitbook/assets/compliance-monitoring-history-1.png" alt="Graphique Historique du projet avec la période, l'unité de temps et la métrique Tests"><figcaption></figcaption></figure>

### Suivi des risques

Le bloc **Risques** de la **Vue d'ensemble** réunit :

* le **Taux de remédiation moyen** et le **Taux d'évaluation** des risques du projet ;
* la **Cartographie des risques**, qui place les risques sur la matrice, avec un sélecteur pour le risque initial, courant ou résiduel ;
* la **Répartition des niveaux de risques initiaux**, la **Répartition des niveaux de risques courants** et la **Répartition des niveaux de risques résiduels**, qui montrent le nombre de risques par niveau.

Pour le détail d'un risque, voir [Implémentation du projet](implement.md#associer-et-evaluer-les-risques).

## Gestion des preuves

{% columns %}
{% column %}
Les preuves sont l'objet de la phase de surveillance. Ajoutez-les directement depuis un test avec **Ajouter preuve** : une preuve peut être réutilisée sur plusieurs tests du projet.

Vous pouvez ajouter :

* des fichiers de preuve ;
* des liens externes ;
* des preuves déjà présentes dans le projet.

Documentez chaque preuve avec une **Description de la preuve** pour faciliter les audits ultérieurs.

Dastra peut aussi analyser les preuves avec l'IA et afficher le résultat dans la colonne **Appréciation IA** : voir [Tests](../library/tests.md).
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-project-add-evidence-modal.png" alt="Fenêtre Ajouter preuve avec le fichier, le lien externe et la description" width="362"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Campagnes de tests

Une campagne de tests regroupe des tests à exécuter, chacun avec un propriétaire, avant une échéance. Elle se gère dans l'onglet **Campagnes de test** du projet. Vous pouvez y suivre l'avancement de tous les tests de la campagne.

1. Cliquez sur **Créer une campagne de tests**.
2. Saisissez le **Libellé de la campagne**.
3. Cochez au besoin **Pré-sélectionnez tous les tests de votre projet en attente de preuves**.
4. La campagne s'ouvre en configuration : sous **Définissez le contenu de la campagne de tests**, ajoutez les tests et vérifiez que chacun a un propriétaire.
5. Lancez la campagne en envoyant les invitations (voir ci-dessous).

{% hint style="warning" %}
Si un ou plusieurs tests de la campagne n'ont pas de propriétaire, Dastra affiche un avertissement et vous invite à les vérifier avant d'envoyer les invitations. Utilisez **Voir tests sans propriétaires** pour les retrouver.
{% endhint %}

Lancer une campagne hors de la phase **Surveillance** n'est pas recommandé : Dastra affiche un avertissement sans vous bloquer.

<figure><img src="../../../.gitbook/assets/compliance-project-test-campaign-content.png" alt="Configuration d'une campagne de tests avec le contenu, les propriétaires et l'échéance"><figcaption></figcaption></figure>

## Lancement et suivi des campagnes

{% columns %}
{% column %}
Une fois la campagne configurée :

* les utilisateurs concernés reçoivent une invitation par e-mail, que vous envoyez avec **Envoyer les invitations** en sélectionnant les propriétaires à notifier ;
* vous pouvez ajouter un message personnalisé pour contextualiser la demande ;
* chaque test progresse individuellement : **A faire**, **En cours de vérification**, puis **Terminé**.

L'avancement global de la campagne est visible en temps réel.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-project-test-campaign-send-invitations.png" alt="Fenêtre d'envoi des invitations avec la liste des propriétaires de tests" width="389"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### Relancer, clôturer et suivre une campagne

Dans la liste des campagnes, le menu **⋯** de chaque ligne propose :

* **Configurer** : rouvre la configuration de la campagne ;
* **Détails** : ouvre le tableau de bord de la campagne (voir ci-dessous) ;
* **Envoyer un rappel** : sélectionnez les propriétaires qui ont encore des tests à terminer. Un rappel par défaut est envoyé, auquel vous pouvez ajouter un **Message de relance personnalisé** ;
* **Clôturer la campagne** : termine la campagne ; **Ré ouvrir la campagne** la remet en cours ;
* **Copier lien** : copie le lien de la campagne ;
* **Déplacer dans la corbeille** : retire la campagne de la liste. Utilisez **Restaurer** pour la rétablir, ou **Supprimer** pour l'effacer définitivement.

Le tableau de bord ouvert par **Détails** affiche :

* la liste **Tests de la campagne (n)**, que vous filtrez par **Statuts** ;
* un encart avec le propriétaire et l'**Echéance** de la campagne, la progression **Tests validés** et les indicateurs **Tests**, **Utilisateurs** et **Frameworks**.

## Validation des tests

Pour valider un test :

1. Consultez la **Procédure de test**.
2. Ajoutez ou mettez à jour les preuves.
3. Cliquez sur **Valider test**.

Le résultat d'un test est **Réussi**, **Échec**, **Preuve manquante** ou **Preuve expirée**. Pour un test manuel, **Valider test** le fait passer à **Terminé** ; **Invalider le test** annule cette validation. Une fois validé, le test contribue à l'amélioration du statut du contrôle associé et aux indicateurs globaux du projet.

L'invitation envoie l'utilisateur vers un tableau de suivi personnalisé dans lequel il renseigne les preuves des tests dont il est propriétaire. Ce tableau est aussi accessible depuis **Mes tests** (voir [Projets](README.md)). Lorsqu'un utilisateur a terminé tous ses tests, Dastra affiche un message de félicitations avec le bouton **Voir mes tâches**.

<figure><img src="../../../.gitbook/assets/compliance-project-test-campaign-user-view.png" alt="Tableau de suivi d'un propriétaire de tests avec ses tests à renseigner" width="661"><figcaption></figcaption></figure>

## Exporter la déclaration d'applicabilité (SOA)

La déclaration d'applicabilité (SOA, Statement of Applicability) est le document de référence qui regroupe tous les contrôles d'un framework du projet. Elle sert aux audits de certification, par exemple ISO 27001, et à démontrer la couverture des exigences à votre direction ou à vos auditeurs.

L'export se fait par framework, au format XLSX :

{% columns %}
{% column %}
1. Ouvrez le projet de conformité.
2. Sur la **Vue d'ensemble**, cliquez sur le menu **⋯** de la carte du framework, ou ouvrez l'onglet **Exigences** et utilisez le menu **⋯** du framework.
3. Cliquez sur **Exporter la déclaration d'applicabilité**.

Il faut le droit d'export sur la conformité opérationnelle.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-monitoring-1.png" alt="Menu de la carte d'un framework avec l'action Exporter la déclaration d'applicabilité" width="376"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Le fichier contient une ligne par contrôle, avec les colonnes suivantes :

| Colonne | Contenu |
| --- | --- |
| `ControlId` | Référence du contrôle. |
| `Label` | Nom du contrôle. |
| `Description` | Description du contrôle, sans mise en forme. |
| `Applicable` | Statut d'applicabilité : un contrôle dont le statut est **Exclu** n'est pas applicable. |
| `Justification` | Justification de l'exclusion saisie sur le contrôle (voir [Statut des contrôles et exclusion](implement.md#statut-des-controles-et-exclusion)). |
| `ImplementationStatus` | Statut du contrôle : **Non implémenté**, **Implémenté** ou **Exclu**. |
| `Evidence` | Références aux preuves collectées sur les tests du contrôle. |
| `Auditor` | Propriétaire du contrôle. |
| `RequirementNodes` | Exigences couvertes par le contrôle. |
