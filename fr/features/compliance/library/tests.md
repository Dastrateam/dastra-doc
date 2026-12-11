---
description: >-
  Définissez les tests qui vérifient vos contrôles : procédure, fréquence,
  preuves, connecteurs automatiques et analyse IA des preuves.
---

# Tests

Un test définit comment et à quelle fréquence un contrôle est vérifié, et sur quelles preuves repose cette vérification. Il relie les contrôles, les preuves collectées et les résultats de conformité observés dans le temps. Il répond à une question : le contrôle est-il effectivement appliqué et efficace ?

Un test est associé à un ou plusieurs contrôles de référence, s'exécute selon une fréquence définie et sert, dans les projets de conformité, à produire des preuves et des résultats exploitables.

## Liste des tests

**Conformité** > **Bibliothèque** > **Tests** liste tous les tests disponibles : leur type (manuel ou automatisé), leur date de création et leurs contrôles associés. Les filtres sont **Orphelins**, **Exigences**, **Type** et **Framework**. Ils servent à repérer les tests réutilisés dans plusieurs contextes et ceux qui ne sont rattachés à aucun contrôle.

<figure><img src="../../../.gitbook/assets/compliance-tests-1.png" alt="Bibliothèque de tests avec le type, les contrôles associés et les filtres"><figcaption></figcaption></figure>

* **Créer un test** crée un test. Sa flèche propose **Importer** (voir [Importer vos données](../../general/import.md)).
* Sélectionnez des lignes pour afficher les actions groupées : **Modifier les champs**, **Exporter**, **Fusionner** et **Supprimer**.

## Créer et configurer un test

Cliquez sur **Créer un test**, renseignez la **Référence** et le **Libelle du test**, puis validez : la fiche **Modifier le test** s'ouvre.

{% columns %}
{% column %}
La fiche contient :

* le **Nom** et la **Référence** du test, avec un bouton de suggestion de référence ;
* la **Fréquence du test**, pour un test manuel ;
* la **Description** : l'objectif du test, la procédure à suivre et les éléments de preuve attendus ;
* la section **Automatisation**, avec **Installer connecteur** (voir plus bas) ;
* en tête de fiche, le bouton **Contrôles de référence associés**, pour lier et délier des contrôles.

Ces informations guident l'exécution du test dans un projet.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-tests-2.png" alt="Fiche d'un test avec le nom, la référence, la fréquence, la description et la section Automatisation"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Tests manuels

Un test est manuel par défaut. Il repose sur une action humaine : revue documentaire, entretien avec les équipes, vérification d'un registre, audit ponctuel d'un processus.

Quand un test manuel est ajouté à un projet, il demande une mise à jour régulière des preuves, selon la fréquence définie dans le test (mensuelle, trimestrielle, annuelle, etc.). Les preuves restent ainsi à jour.

### Fenêtre d'un test dans un projet

Dans un projet, un test s'ouvre dans une fenêtre à onglets :

* **Détails de test** : libellé, **Propriétaire du test**, état, **Procédure de test**, **Fréquence du test** et preuves ;
* **Contrôles Associés** : les contrôles vérifiés par le test ;
* **Tests en erreur** : les erreurs signalées par les auditeurs sur ce test (voir [Audits](../projects/audits.md)) ;
* **Contexte** : le projet, les frameworks et le périmètre auxquels le test appartient.

L'ajout de preuves, l'exécution et la validation d'un test sont décrits dans [Surveillance de la conformité](../projects/monitoring.md). Dans un projet, le menu **⋯** d'un test de la fiche d'un contrôle propose aussi **Dupliquer**, qui crée une copie du test liée au même contrôle (voir [Implémentation du projet](../projects/implement.md)).

## Tests automatisés avec les connecteurs

En complément des tests manuels, vous pouvez configurer des tests automatisés avec les connecteurs de Dastra, aussi appelés collecteurs automatiques de preuves. Un test automatisé interroge directement des éléments de l'espace de travail, collecte des preuves et vérifie la conformité selon des critères définis. Il convient aux contrôles récurrents ou structurés.

### Installer un connecteur sur un test

1. Ouvrez un test manuel et cliquez sur **Installer connecteur**.
2. Dans **Choisissez un collecteur automatique de preuves à installer**, sélectionnez le connecteur.

<figure><img src="../../../.gitbook/assets/compliance-tests-3.png" alt="Fenêtre de choix d'un collecteur automatique de preuves à installer sur un test"><figcaption></figcaption></figure>

3. Réglez la **Fréquence du test** (en jours, mois ou années) et configurez les valeurs par défaut du connecteur.
4. Cliquez sur **Valider**. La collecte de la preuve démarre immédiatement avec cette configuration.

Cliquez ensuite sur **Exécuter** pour relancer la collecte à la demande. Chaque exécution est enregistrée comme preuve du test. Si la configuration d'un connecteur est invalide, la collecte automatique reste désactivée jusqu'à ce que vous la corrigiez.

### Connecteurs disponibles

| Connecteur | Collecte |
| --- | --- |
| **Collecter des questionnaires** | Les questionnaires de l'espace de travail, selon des critères. |
| **Collecter un contrat ou une politique** | Un contrat ou une politique, par exemple pour vérifier sa présence et sa mise à jour. |
| **Collecter le registre des acteurs** | Les acteurs (tiers) de l'espace de travail. |
| **Collecter le registre des systèmes d'IA** | Le registre des systèmes d'IA, par exemple pour vérifier leur documentation. |
| **Collecter le registre des actifs** | Les actifs de l'espace de travail. |
| **Collecter le registre des incidents** | Les incidents de l'espace de travail. |
| **Collecte le registre des traitements de données** | Les traitements du registre. |
| **Requête HTTP** | Le résultat d'une requête vers n'importe quelle API ou endpoint (voir plus bas). |

Un test automatisé peut par exemple vérifier que chaque système d'IA dispose d'une documentation conforme et à jour, sans intervention manuelle.

## Connecteur Requête HTTP

Dastra ne permet pas de créer d'autres connecteurs : le connecteur **Requête HTTP** est le connecteur générique. Il interroge n'importe quelle API ou endpoint exposé, par exemple pour interroger un outil tiers, vérifier l'existence ou l'état d'une ressource, ou automatiser un contrôle technique ou documentaire.

<figure><img src="../../../.gitbook/assets/compliance-tests-4.png" alt="Fenêtre de configuration du connecteur Requête HTTP avec les champs URL et HTTP Method et les onglets Auth, En-têtes, Paramètres d'URL et Corps"><figcaption><p>La configuration du connecteur Requête HTTP, avec ses onglets Auth, En-têtes, Paramètres d'URL et Corps</p></figcaption></figure>

Vous construisez la requête sans écrire de JSON :

| Champ | Description |
| --- | --- |
| **URL** | Endpoint à interroger. Obligatoire, au format `http://` ou `https://`. |
| **HTTP Method** | `GET` ou `POST`. |
| Onglet **Auth** | Choisissez l'**Authentification** : **Aucune**, **Clé API**, **Jeton d'autorisation (Bearer)** ou **Authentification basique (Basic)**. L'en-tête correspondant est ajouté automatiquement à chaque requête. |
| Onglet **En-têtes** | En-têtes personnalisés sous forme de paires clé/valeur, envoyés en complément de l'authentification. |
| Onglet **Paramètres d'URL** | Paramètres de requête sous forme de paires clé/valeur, ajoutés à l'URL. |
| Onglet **Corps** | **Corps de la requête** au format JSON. |

Les champs sensibles (clé d'API, jeton, mot de passe) sont masqués par défaut ; une icône en forme d'œil les révèle ponctuellement. Des aperçus en lecture seule affichent ce qui sera envoyé : **En-têtes qui seront envoyés**, **URL qui sera appelée** et **Corps de la requête qui sera envoyé**, les valeurs sensibles restant masquées.

### Résultat de la requête

Le test réussit quand l'endpoint répond avec un code HTTP de la famille 2xx. Une réponse de plus de 10 Mo est refusée, et la requête s'interrompt au bout de 30 secondes. Chaque exécution est enregistrée comme preuve dans le projet de conformité, et le test est réexécuté selon la **Fréquence du test** choisie à l'installation du connecteur. Les critères de succès ne sont pas configurables.

## Joindre une preuve depuis le gestionnaire de fichiers

{% columns %}
{% column %}
Pour ajouter une preuve à un test, vous pouvez sélectionner un fichier déjà présent dans le gestionnaire de fichiers de Dastra, sans le réimporter. Cliquez sur **Explorateur de fichier** dans la fenêtre d'ajout de preuve.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-tests-5.png" alt="Fenêtre Ajouter une preuve avec le bouton Explorateur de fichier"><figcaption><p>Le bouton Explorateur de fichier sélectionne une preuve déjà présente dans le gestionnaire de fichiers</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Analyse IA des preuves

Dastra peut analyser les preuves jointes à un test et indiquer si elles correspondent à ce que la procédure attendait. Cette analyse aide l'auditeur à décider : elle ne remplace jamais son jugement et n'accepte ni ne rejette une preuve à sa place.

### Fonctionnement de l'analyse

Quand une preuve est ajoutée à un test, l'IA compare son contenu avec le libellé et la description de la procédure du test. Le résultat s'affiche dans la colonne **Appréciation IA** du tableau des preuves, sous la forme d'un badge coloré :

| Appréciation | Signification |
| --- | --- |
| **Correct** | La preuve correspond à la procédure. |
| **Probablement correct** | La preuve semble correspondre, une vérification humaine est recommandée. |
| **Non conforme** | La preuve ne correspond pas à la procédure. |
| **Inconnu** | L'IA ne peut pas conclure. |

Survolez le badge pour afficher le **Document** (résumé du document analysé), la **Confiance de l'analyse** (de 0 à 100 %) et les **Détails** qui justifient l'appréciation.

L'analyse s'adapte au type de preuve :

| Type de preuve | Méthode d'analyse |
| --- | --- |
| Image (capture d'écran, JPEG, PNG, etc.) | Analyse visuelle du contenu par un modèle de vision |
| Document (PDF, Word) | Extraction du texte, puis analyse du texte |

L'infobulle de l'en-tête de la colonne **Appréciation IA** rappelle cette méthode.

### Activation et paramétrage

La fonctionnalité dépend de l'abonnement IA du module Conformité. Elle est activée par défaut dans les espaces de travail créés depuis la version 2.0.3. Dans un espace plus ancien, elle reste désactivée jusqu'à ce qu'un administrateur l'active : ouvrez **Réglages espace de travail** > **Conformité** (page **Configuration de la conformité**) et activez l'option **Analyse IA automatique des preuves**.

{% hint style="info" %}
Tant que l'option n'est pas activée, aucune donnée de preuve n'est envoyée au modèle d'IA.
{% endhint %}

Pour désactiver l'analyse, cliquez sur **Je veux désactiver cette fonctionnalité** dans l'infobulle d'un résultat : le lien mène aux paramètres de conformité. Le modèle d'IA utilisé se configure selon le choix de votre organisation, dans les paramètres de l'assistant IA (famille de modèles ou Custom AI provider).

### Limites de l'analyse

* Elle n'accepte ni ne rejette une preuve automatiquement : la décision finale appartient à l'auditeur.
* Elle ne modifie pas le statut du test.
* Elle est non contraignante : une appréciation **Inconnu** ou **Probablement correct** signale qu'une vérification humaine est recommandée.

## Fusionner des tests

Après l'import de plusieurs frameworks, la bibliothèque peut contenir des tests redondants. Fusionnez-les en un seul test de référence.

1. Dans la bibliothèque des tests, sélectionnez de 2 à 29 tests. L'action groupée **Fusionner** n'apparaît que sous 30 lignes sélectionnées. Vous pouvez aussi ouvrir un test et choisir **⋯** > **Fusionner**.
2. Cliquez sur **Fusionner**.
3. Dans l'**Outil de fusion**, choisissez la **Version de référence**, c'est-à-dire le test à conserver.
4. Dans les colonnes **Conserver sélection**, cochez les champs à reporter. Pour un test de la bibliothèque, la fusion reprend les contrôles liés.
5. Confirmez. Les autres tests sont supprimés, et les tests de projet issus des tests supprimés sont rattachés au test conservé.

Le fonctionnement est le même que pour les contrôles (voir [Contrôles](controls.md)).

{% hint style="warning" %}
La fusion est irréversible. Vérifiez les associations de chaque test source avant de confirmer.
{% endhint %}

## Lier un test à un document

Un test de conformité peut être associé à un ou plusieurs documents du gestionnaire de fichiers de Dastra (contrats, politiques, preuves documentaires, accords de sous-traitance). La liaison vous fait retrouver les tests associés à un document, et inversement.

### Depuis la vue d'un document

Quand un test est lié à un document, un panneau **Tests** apparaît dans la vue d'édition du document ou du contrat. Il affiche la référence, le nom et le statut de chaque test associé.

<figure><img src="../../../.gitbook/assets/compliance-test-linked-document.png" alt="Vue d&#x27;un contrat avec le panneau Tests listant les tests de conformité associés"><figcaption><p>Un test lié apparaît dans le panneau Tests à droite du document (ici : G-T2 Lawful Basis Spot Check, Done / Pass)</p></figcaption></figure>

### Depuis le gestionnaire de fichiers

Dans le gestionnaire de fichiers, la fiche détail d'un document affiche dans la colonne latérale toutes les entités Dastra auxquelles il est rattaché : traitements, contrats et tests de conformité.

<figure><img src="../../../.gitbook/assets/file-manager-document-with-test.png" alt="Fiche document dans le gestionnaire de fichiers avec la section Tests dans la colonne latérale"><figcaption><p>Le gestionnaire de fichiers affiche les tests associés à chaque document dans la colonne de détail</p></figcaption></figure>

Ce lien dans les deux sens indique quels tests s'appuient sur quel document et retrouve les preuves documentaires depuis le gestionnaire de fichiers.
