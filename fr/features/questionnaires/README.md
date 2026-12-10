---
description: Apprenez à réaliser des questionnaires et des AIPD avec Dastra.
---

# Questionnaires

Le module Questionnaires de Dastra vous permet de collecter toutes les informations nécessaires au pilotage de votre conformité : AIPD, questionnaires des sous-traitants, questionnaires de conformité, analyses d'impact sur les transferts, et bien d'autres.

Pour accéder au module, ouvrez **Questionnaires** dans le menu de gauche. Le menu propose trois entrées :

* **Modèles de questionnaires** : les modèles que vous créez, importez ou installez depuis la bibliothèque ;
* **Tous les questionnaires** : les réponses à tous les questionnaires planifiés dans l'espace de travail ;
* **Mes réponses aux questionnaires** : les questionnaires qui vous sont destinés, comme répondant ou comme approbateur.

## Répondre à un questionnaire qui vous est adressé

Si vous êtes répondant ou approbateur, ouvrez **Questionnaires** > **Mes réponses aux questionnaires**. La liste n'affiche que les questionnaires qui vous sont adressés, avec leur échéance, leurs répondants, leur statut et leur taux de complétion. Un questionnaire qui a dépassé son échéance porte le badge **Expiré**.

1. Utilisez les onglets au-dessus de la liste pour filtrer par statut : **Tout**, **En attente de validation**, **Validé** ou **Expiré**.
2. Cliquez sur une ligne pour ouvrir le questionnaire et y répondre.
3. Lorsque vous avez répondu à toutes les questions obligatoires, finalisez le questionnaire. Il part alors chez ses approbateurs : consultez [Valider un questionnaire](validate.md).

Le menu d'une ligne propose aussi **Partager**, **Exporter** et **Annuler le questionnaire**, selon vos permissions. Les questionnaires que vous mettez à la corbeille apparaissent lorsque vous activez **Voir la corbeille**, comme décrit dans [Supprimer un questionnaire ou un modèle](delete.md).

### Parcourir le questionnaire

La page de réponse s'adapte à la largeur de la fenêtre de votre navigateur, selon quatre dispositions : smartphone (moins de 768 px), tablette (de 768 à 991 px), portable (de 992 à 1 437 px) et grand écran (1 438 px et plus). Elle se présente de la même façon pour les répondants internes et externes. Les questions de la section en cours s'affichent juste sous la barre d'outils, sans bloc d'informations à faire défiler au préalable.

<figure><img src="../../.gitbook/assets/questionnaires-answer-1.png" alt="Page de réponse d'un questionnaire sur un écran de portable, avec la barre d'outils, les avatars d'un autre répondant, la colonne des sections et les questions"><figcaption><p>La page de réponse sur un écran de portable, avec un autre répondant présent</p></figcaption></figure>

{% columns %}
{% column %}
* **Barre d'outils** : elle reste visible en haut de la page quand vous faites défiler les questions. Sur un portable ou un grand écran, elle affiche à gauche la barre de progression, avec le nombre de réponses obligatoires manquantes. À droite, elle présente l'état de l'enregistrement automatique, les autres personnes présentes, le bouton **Détails** et le bouton de finalisation.
* **Sections** : sur un portable ou un grand écran, la colonne des sections reste à gauche des questions. Sur une tablette ou un smartphone, elle laisse la place à un sélecteur de section, à gauche de la barre d'outils. Il affiche la position de la section en cours sur le nombre de sections (par exemple 3/12) et son libellé. Un clic ouvre le sommaire complet, où vous choisissez une section ou une question.
* **Navigation flottante** : en bas des questions, une barre propose **Retour** et **Suivant** pour passer d'une section à l'autre. La position de la section (par exemple 3/12) ouvre la liste des sections, et le bouton **Finaliser** se trouve à côté.
* **Détails du questionnaire** : le bouton **Détails** ouvre le panneau **Détails du questionnaire**, fermé par défaut. Il regroupe les informations secondaires : statut et nombre de corrections, objet rattaché, date de création, échéance, approbateurs ou mention **Pas d'étape de validation**, et répondants. Sur un grand écran, il se place à droite des questions et les décale ; en dessous, il s'ouvre en volet par-dessus la page. Sur une tablette ou un smartphone, il contient aussi la progression et l'état de l'enregistrement automatique.
{% endcolumn %}

{% column %}
<figure><img src="../../.gitbook/assets/questionnaires-answer-2.png" alt="Page de réponse d'un questionnaire sur un smartphone, avec le sélecteur de section et la barre de navigation flottante" width="390"><figcaption><p>La page de réponse sur un smartphone</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Les questions s'affichent en mode simplifié. Sous chaque question, des boutons déplient les annotations (pour les utilisateurs internes), les pièces jointes et la justification. La justification est dépliée d'office lorsqu'elle est obligatoire ou déjà saisie, et les pièces jointes et les annotations lorsque la question en comporte déjà.

Le menu du bouton de finalisation propose **Exporter** et **Importer** vos réponses, uniquement lorsque vous voyez toutes les questions du questionnaire. **Exporter** n'apparaît que si le modèle autorise l'export aux répondants. Le bouton de finalisation est désactivé tant qu'une question obligatoire n'a pas de réponse, lorsque l'échéance est dépassée et lorsque la réponse n'accepte plus de réponses ou que vous n'en êtes pas répondant.

### Répondre à plusieurs

Lorsqu'un questionnaire est adressé à plusieurs répondants, utilisateurs Dastra ou répondants externes, chacun voit qui d'autre y travaille en même temps.

* **Qui est présent** : la barre d'outils affiche les avatars des autres personnes présentes dans le questionnaire, trois au maximum, suivis du nombre de personnes supplémentaires. Survolez-les pour afficher **Répondent aussi**, ou cliquez dessus pour ouvrir la liste des personnes actives, avec le nom de chacune et sa section. Le lien **Rejoindre** affiche cette section. Sous le titre d'une section, une ligne nomme les autres personnes qui s'y trouvent, par exemple « Marie est aussi sur cette section ». Les mêmes avatars apparaissent sur la carte de la section dans le sommaire. Un répondant sans nom, invité par e-mail uniquement, apparaît comme **Répondant externe**.
* **Réponses des autres** : les réponses qu'ils enregistrent s'affichent sur votre écran sans recharger la page. Si vous avez une modification non enregistrée sur la même question, elle est conservée et enregistrée après le délai habituel.
* **Finalisation** : lorsqu'un autre répondant finalise le questionnaire, un message vous indique qui l'a fait et que le questionnaire n'accepte plus de réponses. Cliquez sur **Rafraîchir** pour ouvrir la page du questionnaire finalisé.

Seuls le nom et l'avatar des répondants sont partagés avec les autres. Aucune adresse e-mail n'est affichée.

## Créer un modèle

{% content-ref url="templates/README.md" %}
[Créer un modèle de questionnaire](templates/README.md)
{% endcontent-ref %}

Le nombre de modèles dépend de votre abonnement : consultez [Crédits et quotas](../../getting-started/setup/key-concepts.md#credits-et-quotas).

## Planifier un questionnaire

{% content-ref url="schedule.md" %}
[Planifier un questionnaire](schedule.md)
{% endcontent-ref %}

## Piloter les questionnaires

{% content-ref url="monitor.md" %}
[Piloter les questionnaires](monitor.md)
{% endcontent-ref %}

## Valider un questionnaire

{% content-ref url="validate.md" %}
[Valider un questionnaire](validate.md)
{% endcontent-ref %}

## Exporter un rapport

{% content-ref url="export.md" %}
[Exporter un rapport](export.md)
{% endcontent-ref %}

## Types de questionnaires

{% content-ref url="types/README.md" %}
[Types de questionnaires](types/README.md)
{% endcontent-ref %}

## Traduire un questionnaire avec l'IA

{% content-ref url="translate.md" %}
[Traduire un questionnaire avec l'IA](translate.md)
{% endcontent-ref %}

## Supprimer un questionnaire ou un modèle

{% content-ref url="delete.md" %}
[Supprimer un questionnaire ou un modèle](delete.md)
{% endcontent-ref %}

## FAQ

{% content-ref url="faq.md" %}
[Questions fréquentes](faq.md)
{% endcontent-ref %}

## Aller plus loin

{% content-ref url="../risks/README.md" %}
[La gestion des risques](../risks/README.md)
{% endcontent-ref %}
