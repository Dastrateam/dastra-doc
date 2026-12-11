---
description: >-
  Comprendre le processus de validation d’un questionnaire dans Dastra :
  approbations des validateurs, validation finale, demande de révision et
  annulation.
---

# Valider un questionnaire

La validation est l’étape de revue qui suit la finalisation d’un questionnaire par ses répondants. Elle permet aux validateurs désignés de contrôler chaque réponse, de demander des corrections si nécessaire, puis d’approuver et de publier le questionnaire.

## Le cycle de vie d’une réponse

1. **En attente de répondants / Démarré** : les répondants complètent le formulaire.
2. **En attente de validation** : dès que tous les répondants **requis** ont cliqué sur **Finaliser**, la réponse bascule dans cet état et les validateurs reçoivent une notification.
3. **Validé** : après approbation de tous les validateurs requis et validation finale.

Trois issues sont possibles depuis l’état « En attente de validation » : **valider**, **demander une révision** (retour aux répondants) ou **annuler** le questionnaire.

{% hint style="info" %}
Si aucun bouton n’est actionnable, vérifiez que la réponse est bien en « En attente de validation ». Toutes les actions de validation sont bloquées dans les autres statuts.
{% endhint %}

## Qui valide ?

Les validateurs sont définis à la planification du questionnaire (voir [Planifier un questionnaire](schedule.md)), dans la section **Approbateurs** :

* **Approbateurs requis** : tous doivent approuver le questionnaire avant qu’il puisse être validé. Au moins un approbateur requis est obligatoire.
* **Approbateurs optionnels** : activez **Ajouter des approbateurs optionnels** pour convier des relecteurs dont l’approbation est suivie mais **n’est pas bloquante**.

<figure><img src="../../.gitbook/assets/questionnaires-validate-1.png" alt="Section Approbateurs du formulaire de planification avec les approbateurs requis et optionnels"><figcaption><p>La section Approbateurs du formulaire de planification</p></figcaption></figure>

Les approbateurs proposés par défaut se définissent dans la configuration du modèle, avec le champ **Responsables du questionnaire** (voir [Créer un modèle de questionnaire](templates/README.md)). Seuls les approbateurs de la réponse peuvent approuver, valider, demander une révision ou annuler la réponse.

{% hint style="info" %}
Vous pouvez désactiver cette étape à la planification avec l’option **Désactiver l’étape d’approbation**, dans la fenêtre de planification comme dans l’action **Planifier une réponse à un questionnaire** d’une [règle de workflow](../settings/workflow-rules.md). La réponse est alors publiée directement dès la finalisation par les répondants, et les approbateurs ne reçoivent aucune demande de revue. Il faut tout de même désigner au moins un approbateur : il reste responsable du questionnaire.
{% endhint %}

## L’écran de revue

Depuis la réponse, cliquez sur **Revoir et valider le questionnaire**. L’écran de revue reprend la mise en page de la page de réponse (voir [Parcourir le questionnaire](README.md#parcourir-le-questionnaire)) : colonne des sections à gauche des questions sur un portable ou un grand écran, sélecteur de section sur une tablette ou un smartphone, et barre de navigation flottante en bas des questions. La barre d’outils reste visible en haut de la page et regroupe les décisions du validateur. Le bouton **Détails** ouvre le panneau **Détails du questionnaire**, qui présente l’état des approbations puis les informations de la réponse.

### Les décisions du validateur

Le validateur dispose de trois décisions :

* **Approuver le questionnaire**, qui devient **Valider le questionnaire** une fois que vous avez approuvé ;
* **Demander révision**, qui devient **Révoquer mon approbation** une fois que vous avez approuvé ;
* **Annuler le questionnaire**.

Sur un grand écran, les trois décisions s’affichent côte à côte dans la barre d’outils. Sur un écran plus étroit, la décision principale est un bouton divisé dont le menu propose les deux autres. Sur un smartphone, ce bouton se trouve dans la barre flottante, à côté de **Retour** et **Suivant**, avec les libellés courts **Approuver** et **Valider**.

Les décisions sont désactivées tant que la réponse n’est pas en attente de validation. La décision principale reste désactivée tant qu’une réponse est refusée ou en attente de correction, quelle que soit sa section : un message d’avertissement en tête de chaque section en donne la raison et vous invite à demander une révision. Une fois que vous avez approuvé, **Valider le questionnaire** affiche un cadenas tant que tous les validateurs requis n’ont pas approuvé ; l’info-bulle indique « Tous les validateurs requis n’ont pas encore approuvé ».

### Qualifier chaque réponse

Chaque question peut recevoir un statut d’évaluation :

* **Pas de statut** : question non qualifiée (statut par défaut, non bloquant)
* **Validé** : la réponse est acceptée
* **Besoin de révision** : la réponse doit être complétée ou corrigée
* **Non validé** : la réponse est rejetée

Un sélecteur situé en haut de chaque section permet d’appliquer le même statut à toutes les questions affichées d’un seul geste.

Dans la navigation par sections à gauche, chaque question est une barre colorée. Dès que vous posez un statut, la barre l'affiche, que la question soit obligatoire ou non :

* vert foncé : **Validé** ;
* jaune : **Besoin de révision** ;
* rouge : **Non validé**.

Une question sans statut garde la couleur de sa réponse : gris si elle n'a pas de réponse, vert si elle a une réponse, orange si elle est obligatoire et sans réponse.

<figure><img src="../../.gitbook/assets/questionnaires-validate-2.png" alt="Navigation par sections de l'écran de revue, avec les cartes de section et les barres de couleur des questions" width="307"><figcaption><p>Le sommaire des sections de l'écran de revue</p></figcaption></figure>

Pour chaque question, vous pouvez également :

* **Ajouter une annotation** : échange interne avec les répondants et les autres validateurs
* **Ajouter une tâche** : alimente directement le plan d’actions
* **Compléter la justification** de la réponse et **joindre une pièce jointe**
* **Qualifier un risque** lorsque la question y est associée

{% hint style="warning" %}
Si au moins une question est marquée « Besoin de révision » ou « Non validé », l’approbation et la validation sont bloquées : utilisez **« Demander révision »** pour renvoyer le questionnaire aux répondants.
{% endhint %}

## Approuver le questionnaire

Chaque validateur donne son approbation individuellement, via le bouton **« Approuver le questionnaire »** :

* Vous pouvez saisir des **commentaires de revue** : ils sont conservés et **repris dans l’export du rapport**.
* Une **notification par e-mail** est envoyée aux validateurs qui n’ont pas encore approuvé.

Dans le panneau **Détails du questionnaire**, le groupe **Approbations requises (n/total)** récapitule l’état de chaque validateur (approuvé avec la date, ou « En attente d’approbation »), ainsi qu’un groupe séparé **Approbations optionnelles (n/total)** le cas échéant. Les commentaires de revue de chaque validateur y sont consultables.

Deux actions complémentaires :

* **Révoquer mon approbation** : retire votre approbation tant que le questionnaire n’est pas validé.
* Si vous êtes le **dernier validateur requis** à approuver, Dastra vous propose immédiatement d’enchaîner sur la validation et la publication.

## Valider et publier

Le bouton **« Valider le questionnaire »** n’est actif que lorsque **tous les approbateurs requis ont approuvé** et qu’aucune question n’est marquée comme à corriger. La fenêtre de validation affiche :

* le rappel du nombre de questions validées sur le total ;
* l’état des approbations ;
* pour un **PIA / AIPD** lié à un traitement, le message « La date du dernier PIA du traitement rattaché sera mise à jour. » : la **Date du dernier PIA** du traitement est mise à jour automatiquement à la validation ;
* l’option d’envoyer une **notification** aux parties prenantes.

La réponse passe alors au statut **« Validé »** avec sa date de publication, et vous êtes redirigé vers son rapport. Vous pouvez ensuite [exporter le rapport](export.md), générer un plan d’actions ou fusionner les réponses avec l’objet lié (voir [Piloter les questionnaires](monitor.md)).

À la validation, chaque répondant, interne ou externe, reçoit un e-mail de notification qui précise le questionnaire, l'espace de travail et la date de validation, avec un lien vers son écran de fin. Sur cet écran, l'action **Exporter en PDF** lui permet de télécharger ses questions et ses réponses, sans compte Dastra. L'export n'est ouvert qu'une fois le questionnaire validé, et chaque répondant n'exporte que le questionnaire auquel il a répondu. Pour valider sans notifier, décochez l'option de notification de la fenêtre de validation.

## Demander une révision

L’action **« Demander révision »** renvoie le questionnaire aux répondants :

* la réponse repasse en « En cours » et une **nouvelle échéance** est calculée à partir du délai du modèle (30 jours par défaut) ;
* **toutes les approbations déjà données sont réinitialisées** ;
* un **tour de correction** est comptabilisé dans l’historique de la réponse ;
* une notification est envoyée à chaque répondant, avec votre message de revue, que vous pouvez rédiger librement ou pré-remplir depuis un modèle d’e-mail.

Lorsque les répondants finalisent à nouveau, le cycle de validation reprend depuis le début.

## Annuler le questionnaire

L’action **« Annuler le questionnaire »** met fin au cycle sans publication. Un commentaire facultatif permet d’expliquer le motif ; il est conservé dans l’historique et visible par les répondants. Les approbations sont réinitialisées et la réponse prend le statut **« Annulé »** : elle n’est plus modifiable et n’est pas compilée dans les résultats.

## Suivre les questionnaires à valider

Pour retrouver les questionnaires qui attendent votre approbation, ouvrez **Mes réponses aux questionnaires** et filtrez sur le statut **En attente de validation**. Le même badge signale ces réponses dans les listes et le reporting.
