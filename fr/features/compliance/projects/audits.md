---
description: >-
  Créez, pilotez et finalisez les audits internes et finaux d'un projet de
  conformité : notation, non-conformités, budget de remédiation et rapport.
---

# Audits

Les phases **Audit interne** et **Audit final** d'un projet servent à évaluer la conformité à une date donnée, en interne ou avec des auditeurs externes.

Un audit porte sur un framework du projet. Les auditeurs évaluent chaque exigence à partir des contrôles, des tests et des preuves déjà présents dans le projet, puis l'audit est finalisé avec une appréciation globale.

<figure><img src="../../../.gitbook/assets/compliance-project-audit-internal-checklist.png" alt="Vue d'ensemble d'un projet en phase Audit interne avec la checklist de l'assistant" width="493"><figcaption></figcaption></figure>

## Ce que permet le module

* Réaliser des audits internes ou externes avec les frameworks standards (RGPD, AI Act, etc.) ou vos propres frameworks.
* Évaluer les exigences par statut de conformité, ou par note selon la méthode de notation du framework.
* Repérer les non-conformités majeures et mineures, et mesurer l'écart avec le score cible.
* Chiffrer le budget de remédiation exigence par exigence.
* Consulter pendant l'évaluation les contrôles, les tests et les preuves collectés par le projet.
* Signaler les erreurs constatées sur les tests et créer des tâches de correction.
* Exporter les résultats aux formats XLSX, PDF, DOCX, JSON, HTML ou Markdown.

## Gérer la liste des audits

L'onglet **Audits** du projet liste les audits de tous les frameworks. Le badge **Actif** repère l'audit défini comme actif de chaque framework. Pour un framework à méthode notée, un badge de score `x / échelle` s'affiche à côté du pourcentage de conformité (voir [Notation et non-conformités](#notation-et-non-conformites)).

<figure><img src="../../../.gitbook/assets/compliance-project-audits-list.png" alt="Onglet Audits d'un projet avec la liste des audits et le bouton Créer un nouvel audit"><figcaption></figcaption></figure>

Le menu **⋯** de chaque ligne propose :

* **Exporter** ;
* **Modifier** ;
* **Activer l'audit** : l'audit devient l'audit actif de son framework ;
* **Déplacer dans la corbeille**, puis **Restaurer** ou **Supprimer**.

## Créer un audit

Créez un audit depuis le projet de conformité, et non depuis le module Questionnaires.

{% columns %}
{% column %}
1. Ouvrez l'onglet **Audits** du projet et cliquez sur **Créer un nouvel audit**. Vous pouvez aussi ouvrir le menu **⋯** de la carte d'un framework sur la **Vue d'ensemble** et choisir **Créer un nouvel audit** : le framework est alors déjà choisi.
2. Dans **Sélectionnez un framework à auditer**, choisissez le framework. La liste indique pour chacun si un audit est déjà en cours.
3. Renseignez les informations générales, la phase de l'audit et les dates (tableaux ci-dessous).
4. Choisissez les options.
5. Cliquez sur **Valider**. Le **Récapitulatif de l'audit** s'ouvre.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-project-create-audit-modal.png" alt="Fenêtre de création d'un audit avec le nom, les auditeurs, la phase et les dates" width="339"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Si le projet ne contient aucun framework, Dastra affiche **Aucun framework à auditer** : ajoutez d'abord un framework au projet (voir [Conception du projet](design.md)).

{% hint style="info" %}
Créer un audit hors d'une phase d'audit n'est pas recommandé : Dastra affiche un avertissement mais ne vous bloque pas. Le choix de la phase d'audit **Audit final** déclenche un avertissement similaire tant que le projet n'est pas en phase **Audit final**.
{% endhint %}

### Informations générales

| Champ | Description |
| --- | --- |
| **Nom** | Titre de la mission, par exemple « Audit de conformité annuel ». Obligatoire, 80 caractères au maximum. |
| **Description** | Contexte ou périmètre spécifique de la mission. Facultatif, 500 caractères au maximum. |
| **Auditeurs** | Utilisateurs autorisés à réaliser l'audit. Obligatoire. Si vous n'êtes pas dans cette liste, vous ne pourrez pas évaluer les exigences, même si vous êtes propriétaire de l'organisation. |

### Phase de l'audit et dates

La **Phase de l'audit** segmente la mission et sert de filtre dans les tableaux de bord de gouvernance. Elle est indépendante de la phase du projet.

| Phase | Usage |
| --- | --- |
| **Analyse initiale** | Cadrage : définition du périmètre, du référentiel et des enjeux réglementaires. Valeur par défaut. |
| **Préparation** | Logistique : affectation des contrôles aux auditeurs et planification des entretiens. |
| **Pré-audit** | Audit à blanc : auto-évaluation pour identifier les écarts avant l'échéance officielle. |
| **Audit final** | Clôture : notation finale, conclusions et rapport officiel. |

Renseignez la **Date de début** et l'**Échéance** pour encadrer la mission dans le temps. Les deux sont obligatoires.

### Options

* **Préserver les résultats d'un précédent audit ?** : repart des évaluations d'un audit existant, avec leurs statuts, leurs commentaires, leurs notes par dimension et leur budget de remédiation. C'est utile pour les audits récurrents ou pour refaire un audit dont des contrôles n'étaient pas satisfaisants. Sélectionnez ensuite l'audit dont vous souhaitez reprendre les résultats.
* **Définir comme audit actif** : l'audit alimente les indicateurs de suivi du framework, dont le taux de conformité affiché sur la vue d'ensemble du projet. Activé par défaut.
* **Notifier l'auditeur par email** : envoie une invitation aux auditeurs désignés. Saisissez au besoin un **Contenu du message**, puis laissez **Envoyer l'email immédiatemment** activé, ou désactivez-le et choisissez une date et une heure d'envoi, dans les 3 jours à venir.

La devise du budget de remédiation ne se choisit pas à la création : elle vaut EUR par défaut. Pour la changer, cliquez sur **Modifier** dans le récapitulatif de l'audit, puis renseignez **Devise du budget**.

## Piloter l'audit

Le **Récapitulatif de l'audit** centralise l'avancement, les résultats et l'équipe. Il est composé de deux colonnes.

| Zone | Contenu |
| --- | --- |
| Colonne de gauche, onglet **Exigences auditées (x/y)** | L'arborescence du framework avec le statut de chaque exigence. **Filtrer par statut** et **Non-conformités** restreignent la liste. Les interrupteurs **Commentaires** et **Coûts** affichent sous chaque exigence son commentaire et son budget de remédiation. |
| Colonne de gauche, onglet **Tests en erreur (n)** | Les erreurs signalées par les auditeurs sur les tests (voir [Signaler une erreur sur un test](#signaler-une-erreur-sur-un-test)). |
| Colonne de gauche, onglet **Cartographie** | Un graphique, en radar ou en barres, des exigences de premier ou de deuxième niveau : taux de complétion, conformité et contrôles validés de chacune. |
| Colonne de droite, en haut | Le périmètre audité, le titre, la description, l'état et la phase de l'audit, les dates et le framework avec sa version. **Modifier** ouvre les informations générales et la devise du budget. |
| **Progression** | Le pourcentage d'avancement et la répartition des exigences (non auditées, conformes, partiellement conformes, non conformes, non applicables). Pour une méthode notée, la carte ajoute le **Score de conformité**, le badge de cible et la moyenne de chaque dimension. Les badges de non-conformités majeures et mineures s'affichent dès qu'il y en a. |
| **Budget de remédiation** | L'**Effort** total, le **Coût de mise en place** et le **Coût récurrent** (par an) de l'audit. La carte n'apparaît que lorsqu'au moins un budget est saisi. |
| **Auditeurs** | Les auditeurs, avec le nombre d'évaluations réalisées par chacun. **Ajouter un auditeur** et **Retirer l'auditeur** ajustent l'équipe en cours de mission. |
| **Pièces jointes** | Les documents de preuve externes, accessibles à tous les auditeurs. |

<figure><img src="../../../.gitbook/assets/compliance-audits-2.png" alt="Colonne de droite du récapitulatif d'un audit noté avec le score, la cible, les moyennes par dimension, les non-conformités et le budget de remédiation" width="317"><figcaption></figcaption></figure>

Les boutons de tâches et de commentaires du récapitulatif servent à suivre l'audit avec les autres utilisateurs, par exemple pour créer des tâches de correction.

Le bouton **Compléter l'audit** ouvre l'évaluation sur la première exigence restant à évaluer. Son menu propose aussi :

* **Réouvrir l'audit** : rend un audit finalisé de nouveau modifiable ;
* **Exporter** ;
* **Copier lien** ;
* **Archiver l'audit**, puis **Restaurer** pour le rétablir. L'audit défini comme actif ne peut pas être archivé.

Si vous n'êtes pas désigné comme auditeur, le bouton **Compléter l'audit** est verrouillé : demandez à être ajouté à la liste des **Auditeurs**. Une fois finalisé, l'audit s'affiche en lecture seule. Depuis l'onglet **Audits**, son récapitulatif s'ouvre avec **Compléter l'audit** verrouillé. **Réouvrir l'audit** le rend de nouveau modifiable.

## Notation et non-conformités

La façon d'évaluer les exigences dépend de la **Méthode de notation** du framework audité. L'audit reprend cette méthode, ainsi que la cible et les seuils définis avec elle : voir [Méthode de notation](../library/frameworks/scoring.md) pour les régler.

| Méthode | Ce que l'auditeur saisit | Score de conformité |
| --- | --- | --- |
| **Statuts de conformité** | Un statut par exigence : **Conforme**, **Partiellement conforme**, **Non conforme** ou **Non applicable**. | Un pourcentage : les exigences conformes plus la moitié des exigences partiellement conformes, divisées par les exigences applicables. |
| **CyberFundamentals (CyFun)** | Deux notes de 1 à 5 : **Documentation** et **Implémentation**. | La moyenne des deux notes, arrondie à 0,5, donne la note de l'exigence. Le score est la moyenne de ces notes, sur 5. |
| **Niveau de maturité** | Une note de **Maturité**, de 0 à 5. | La moyenne des notes, sur 5. |
| **Taux de couverture** | Une note de **Couverture**, de 0 à 100 %. | La moyenne des notes, sur 100. |

Les exigences non applicables ne comptent pas dans le score.

### Cible et verdict

Pour une méthode notée, le framework peut définir un **Score cible**, un **Minimum des mesures clés** et un **Minimum par catégorie**. L'audit affiche alors **Cible {n} atteinte** ou **Cible {n} non atteinte**. Survolez le badge pour lire les raisons de l'échec :

* **Score moyen sous la cible** ;
* **Mesures clés sous leur minimum** ;
* **Catégories sous leur minimum** ;
* **Des exigences applicables ne sont pas encore notées**.

La méthode par statuts n'a ni cible ni verdict.

### Non-conformités

Dastra qualifie les non-conformités automatiquement, à mesure que les auditeurs évaluent :

* avec la méthode par statuts, une exigence **Non conforme** est une non-conformité. Une exigence **Partiellement conforme** n'en est pas une ;
* avec une méthode notée, une exigence dont la note est sous le **Score cible** est une non-conformité. Pour une **Mesure clé**, c'est le **Minimum des mesures clés** qui s'applique, ou la cible si ce minimum n'est pas défini. Sans **Score cible**, seules les mesures clés sous le **Minimum des mesures clés** sont des non-conformités. Sans cible ni minimum, aucune exigence n'en est une.

Une non-conformité est majeure lorsque l'exigence est une mesure clé, mineure dans les autres cas. Les mesures clés portent le badge **Clé** dans l'arborescence et l'encart **Mesure clé** sur l'exigence.

Les badges **{n} majeures** et **{n} mineures** s'affichent dans l'en-tête de l'évaluation et dans le récapitulatif. Dans l'évaluation, cliquer sur un badge filtre l'arborescence.

## Évaluer les exigences

Vous passez en revue chaque exigence du framework sans quitter la page d'audit.

| Zone | Contenu |
| --- | --- |
| Barre de navigation | **Retour** et **Suivant** parcourent les exigences. Une flèche mène à la prochaine exigence non évaluée. Un compteur indique la position (par exemple 1/31). |
| Volet de gauche | L'arborescence du framework, avec le filtre d'état en haut (voir ci-dessous). |
| Zone centrale | L'objectif de l'exigence, puis les contrôles associés avec leurs tests. Cliquez sur un contrôle, un test ou une preuve pour l'ouvrir dans un panneau latéral, sans quitter l'évaluation. Chaque test affiche ses preuves : fichiers (aperçu et téléchargement), liens et, pour un test automatisé, **Résultats du test automatisé**. Un test sans preuve porte la mention **Ce test ne contient pas de preuves**. |
| Volet de droite | L'en-tête de l'audit, puis les onglets **Évaluation**, **Historique**, **Audit** et **Framework**. |

<figure><img src="../../../.gitbook/assets/compliance-audits-1.png" alt="Évaluation d'un audit avec l'arborescence du framework, les contrôles et tests, l'en-tête de l'audit et le formulaire d'évaluation"><figcaption></figcaption></figure>

### En-tête de l'audit

Au-dessus des onglets, l'en-tête réunit :

* le bouton **Finaliser l'audit**, actif quand toutes les exigences sont évaluées, avec le nombre d'exigences restantes (voir [Finaliser l'audit](#finaliser-laudit)) ;
* les boutons de tâches et de commentaires, et, dès qu'un test est signalé, un bouton drapeau **Constats de test** qui ouvre la liste des signalements sans quitter l'évaluation ;
* le **Score de conformité** (`x / échelle` pour une méthode notée, pourcentage sinon) et la cible, avec une infobulle qui détaille le calcul ;
* le nombre d'exigences évaluées (« {assessed}/{total} exigences évaluées », puis **Toutes les exigences évaluées**) et une barre de répartition ;
* le total du **Budget de remédiation** et les badges de non-conformités.

<figure><img src="../../../.gitbook/assets/compliance-audits-3.png" alt="En-tête de l'évaluation avec le score, la cible, la progression, le budget de remédiation et les badges de non-conformités" width="402"><figcaption></figcaption></figure>

### Filtrer les exigences

Le filtre d'état de l'arborescence, **Tout (n)**, propose **À évaluer**, **Commentaire seul**, **Évaluées**, **Non-conformités majeures**, **Non-conformités mineures** et **Non applicable**. Chaque entrée indique le nombre d'exigences concernées.

<figure><img src="../../../.gitbook/assets/compliance-audits-5.png" alt="Filtre d'état de l'arborescence avec le nombre d'exigences par état" width="320"><figcaption></figcaption></figure>

### Saisir l'évaluation

Après avoir analysé les preuves, remplissez l'onglet **Évaluation**. Le formulaire s'enregistre automatiquement : un indicateur confirme l'enregistrement et affiche le nom de l'auditeur. Il reste modifiable après la décision.

1. Saisissez un **Commentaire** (5 000 caractères au maximum) pour justifier votre avis. Enregistré sans statut, il place l'exigence dans l'état **Commentaire seul**.
2. Ouvrez au besoin **Budget de remédiation** et renseignez **Effort (jours-homme)**, **Coût de mise en place** et **Coût récurrent**, dans la devise de l'audit. Le bloc s'ouvre de lui-même quand l'exigence demande une remédiation.
3. Décidez de l'exigence, selon la méthode du framework :

{% tabs %}
{% tab title="Méthode par statuts" %}
Choisissez l'un des statuts :

| Statut | Signification |
| --- | --- |
| **Conforme** | Les preuves fournies satisfont entièrement l'exigence. |
| **Partiellement conforme** | Des preuves existent mais elles sont insuffisantes ou incomplètes. |
| **Non conforme** | Aucune preuve, ou contrôle jugé inefficace. |
| **Non applicable** | L'exigence ne concerne pas le périmètre de l'audit. |
{% endtab %}

{% tab title="Méthode notée" %}
Notez chaque dimension : un bouton par niveau pour **Documentation**, **Implémentation** ou **Maturité**, un curseur pour **Couverture**. Quand toutes les dimensions sont notées, l'exigence passe à l'état **Noté**. Le bouton **Non applicable** exclut l'exigence du score.

<figure><img src="../../../.gitbook/assets/compliance-audits-4.png" alt="Formulaire d'évaluation d'une exigence notée avec les niveaux de documentation et d'implémentation et le budget de remédiation" width="402"><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

Quand l'exigence est décidée, deux boutons apparaissent sous le formulaire : une corbeille, **Supprimer l'évaluation**, et **Passer à la suivante**, qui mène à la prochaine exigence à évaluer. Le raccourci Ctrl+Entrée (Cmd+Entrée sur Mac) fait de même.

L'onglet **Historique** montre les évaluations de la même exigence dans les audits du même projet. L'onglet **Audit** rappelle les informations de l'audit, dont la **Devise du budget**, et l'onglet **Framework** celles du framework.

### Signaler une erreur sur un test

Lorsque les preuves d'un test ne conviennent pas, signalez-le au propriétaire du test sans bloquer l'évaluation.

{% columns %}
{% column %}
1. Dans la zone centrale, repérez le test et cliquez sur **Signaler erreur**.
2. Choisissez la **Sévérité** : **Bas**, **Moyen** (valeur par défaut) ou **Élevé**.
3. Dans **Expliquez le problème avec les preuves fournies**, décrivez ce qui ne va pas. Le commentaire est facultatif, mais il aide le propriétaire du test à améliorer ses preuves.
4. Cliquez sur **Créer le rapport d'erreur**.
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/compliance-audit-findings-1.png" alt="Fenêtre Signaler erreur avec la sévérité et le commentaire" width="420"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Le bouton est alors remplacé par un drapeau coloré selon la sévérité. Survolez-le pour lire le commentaire ou supprimer le signalement. Un test ne peut porter qu'un signalement par audit.

Les signalements sont réunis dans l'onglet **Tests en erreur** du récapitulatif de l'audit, avec la référence, le test, son statut et sa sévérité. Filtrez par **Sévérité**, puis cochez des tests pour :

* **Invalider les tests** : les tests signalés repassent au statut **A faire**. Dastra vous demande alors si vous voulez relancer une campagne de tests pour notifier leurs propriétaires, qui mettent ainsi leurs preuves à jour avant le prochain audit ;
* **Lancement d'une campagne de tests** : crée directement une campagne avec les tests cochés (voir [Surveillance de la conformité](monitoring.md)).

<figure><img src="../../../.gitbook/assets/compliance-audit-findings-2.png" alt="Onglet Tests en erreur avec les tests signalés, leur sévérité et les boutons Invalider les tests et Lancement d'une campagne de tests" width="600"><figcaption></figcaption></figure>

## Finaliser l'audit

Quand toutes les exigences sont évaluées, le bouton **Finaliser l'audit** de l'en-tête de l'évaluation devient disponible. Il ouvre une fenêtre où vous saisissez l'**Appréciation finale de l'audit** (obligatoire, 1 000 caractères au maximum). Cette synthèse donne un avis global sur le niveau de maturité du périmètre audité, souligne les points de vigilance ou les réussites, et peut inclure des documents de synthèse joints depuis le gestionnaire de fichiers.

Cliquez sur **Valider** pour clôturer l'audit.

{% hint style="warning" %}
Une fois l'audit finalisé, les évaluations individuelles ne sont plus modifiables, tant que vous ne rouvrez pas l'audit avec **Réouvrir l'audit**.
{% endhint %}

## Exploiter les résultats

L'audit finalisé alimente le suivi de conformité :

* le pourcentage de conformité par framework s'affiche sur la vue d'ensemble du projet et dans **Conformité** > **Statistiques**. Pour une méthode notée, la carte du framework et la liste des audits affichent le score `x / échelle` ;
* l'**Appréciation finale de l'audit** apparaît en tête du récapitulatif de l'audit ;
* les exigences non conformes ou partiellement conformes peuvent être suivies par des tâches, créées depuis le bouton de tâches de l'audit, avant le prochain cycle de surveillance.

<figure><img src="../../../.gitbook/assets/compliance-project-audit-results-overview.png" alt="Pourcentage de conformité par audit sur le tableau de bord"><figcaption></figcaption></figure>

### Exporter l'audit

Le menu du bouton **Compléter l'audit** et le menu **⋯** de la liste des audits proposent **Exporter**. Choisissez le format : XLSX, PDF, DOCX, JSON, HTML ou Markdown.

Pour les formats PDF, DOCX, HTML et Markdown, trois options règlent le contenu du rapport :

* **Inclure les contrôles et tests**, activé par défaut ;
* **Inclure le plan d'action (tâches associées)**, désactivé par défaut. Cette option demande le droit de lecture sur les tâches ;
* **Inclure le budget**, activé par défaut.

Le rapport comprend les sections **Synthèse**, **Non-conformités** (majeures, puis mineures), **Plan d'action**, **Score par catégorie**, **Auditeurs**, **Appréciation finale de l'audit**, **Évaluation des exigences** et **Score par fonction**. Les sections qui ne s'appliquent pas à la méthode de notation ou à l'audit sont omises.

L'export Excel d'un audit noté contient une colonne par dimension de notation, avec la note de chaque exigence, ainsi que les colonnes du budget de remédiation.
