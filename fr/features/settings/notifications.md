---
description: >-
  Gérez les notifications dans Dastra : centre de notifications dans
  l'application, notifications par e-mail et permission « Notification » des
  rôles.
---

# Notifications

## Vue d'ensemble

Dans Dastra, les notifications vous tiennent informé des activités importantes liées à vos traitements, questionnaires, tâches ou demandes d'exercice de droits.

Il existe **deux types de notifications** :

1. **Le centre de notifications**, ouvert par l'icône en forme de cloche en haut à droite de l'écran. Il affiche les notifications d'activité dans l'application.
2. **Les notifications par e-mail**. Vous choisissez les événements que vous recevez dans la page **Centre de notifications** du menu de votre avatar.

Pour les événements d'un module, la permission **Notification** de votre rôle s'applique aux deux : sans elle, vous ne recevez ces notifications ni dans la cloche ni par e-mail. Seuls les propriétaires de l'organisation voient toute l'activité dans la cloche.

{% hint style="warning" %}
La page **Centre de notifications** du menu de votre avatar ne règle que les e-mails. Les événements que vous y activez ou désactivez ne changent pas ce qu'affiche la cloche.
{% endhint %}

## Centre de notifications dans l'application

Le centre de notifications regroupe les notifications d'activité, visibles via l'icône en forme de cloche, en haut à droite de l'écran. Il comporte deux onglets : **Notifications** et **Tâches assignées**.

* Il est accessible à tous les utilisateurs de l'espace de travail.
* Les propriétaires de l'organisation y voient toute l'activité de l'espace de travail.
* Les autres utilisateurs y voient leurs propres actions et les notifications dont ils sont destinataires, selon les règles décrites dans [Le rôle et vos préférences](#le-role-et-vos-preferences).
* Vos préférences d'e-mail n'ont aucun effet sur son contenu.
* Il contient les notifications sur les activités récentes : création, modification ou suppression d'éléments.
* Le bouton **Rafraîchir** recharge la liste, **Afficher plus** ouvre la page d'historique, et l'interrupteur **Mon activité** limite la liste à vos propres actions.

<figure><img src="../../.gitbook/assets/settings-notifications-1.png" alt="Panneau du centre de notifications avec les onglets Notifications et Tâches assignées"><figcaption><p>Le centre de notifications</p></figcaption></figure>

{% hint style="info" %}
Exemple : « Le traitement Gestion du recrutement a été modifié ».
{% endhint %}

## Notifications par e-mail

Dastra envoie des e-mails d'activité selon deux réglages : la permission **Notification** de votre rôle, définie par un administrateur, et vos préférences personnelles, que vous gérez depuis votre profil.

### Comment personnaliser vos notifications

1. Cliquez sur votre **avatar** en haut à droite de Dastra.
2. Sélectionnez **Centre de notifications**.
3. Activez ou désactivez les événements selon vos besoins. Chaque modification est enregistrée aussitôt.

<figure><img src="../../.gitbook/assets/settings-notifications-2.png" alt="Menu de l'avatar avec l'entrée Centre de notifications"><figcaption><p>L'entrée « Centre de notifications » du menu de l'avatar</p></figcaption></figure>

La page propose trois blocs : **Notifications push** (notifications de bureau, même lorsque votre navigateur est fermé), **Marketing** (inscription à la newsletter et communication commerciale) et **Notifications d'activité**, qui regroupe les événements par e-mail. L'interrupteur situé en tête de ce dernier bloc active ou désactive tous les événements d'un coup.

{% hint style="info" %}
Les notifications par e-mail sont idéales pour être alerté des actions nécessitant une réponse rapide (questionnaires, demandes, violations de données, etc.).
{% endhint %}

### Le rôle et vos préférences

Les deux réglages s'additionnent :

* La permission **Notification** du rôle se règle par module. Un administrateur la coche ou non dans **Configuration de l'organisation** > **Rôles et permissions**.
* Vos préférences se règlent par événement, dans la page **Centre de notifications**.

| Type d'événement                                                         | Condition pour recevoir l'e-mail                                                                   |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| Événement d'un module (création, modification, changement d'état, etc.) | Case **Notification** du module cochée dans votre rôle, et événement activé dans vos préférences |
| Mention, commentaire, assignation à une tâche ou à une demande           | Événement activé dans vos préférences, quel que soit votre rôle                                    |

Sans la case **Notification**, vous ne recevez aucun e-mail sur les événements du module, même s'ils sont activés dans vos préférences. Ces événements n'apparaissent pas non plus dans votre cloche, sauf si vous êtes propriétaire de l'organisation. Pour les modules qui ont un périmètre, vous devez aussi avoir accès au périmètre concerné. La page **Centre de notifications** affiche pourtant tous les interrupteurs, quel que soit votre rôle.

Les mentions, les commentaires et les assignations désignent directement leurs destinataires : seules vos préférences comptent.

{% hint style="info" %}
Exemple : votre rôle a la case **Notification** cochée pour le module Tâches, mais pas pour le module Traitements. Vous recevez les e-mails des événements de tâche activés dans vos préférences. Vous ne recevez aucun e-mail de création ou de modification de traitement, même si ces événements sont activés. Si quelqu'un vous mentionne dans un commentaire sur un traitement, vous recevez l'e-mail, à condition que l'événement de mention soit activé.
{% endhint %}

La plupart des e-mails sont envoyés dans l'heure, sous forme de résumé. À chaque heure pile, Dastra regroupe dans un seul e-mail les événements en attente pour vous, sans ceux que vous avez désactivés. Si tous les événements en attente sont désactivés, aucun e-mail n'est envoyé. Certains événements, comme les commentaires et les mentions, sont envoyés immédiatement, un e-mail par événement, selon vos préférences.

Les [notifications automatiques](#notifications-automatiques) sont envoyées quelles que soient vos préférences.

### Catégories de notifications

Les notifications par e-mail sont organisées par **catégories**, une par type d'objet. Chaque catégorie contient plusieurs événements activables individuellement.

| Catégorie                       | Événements proposés                                                                                                               |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Traitement de données           | Création, modification, changement de statut, publication, archivage, suppression, relations, invitation, revue                    |
| Demande                         | Création, modification, changement de statut, nouveau message, assignation, validation de l'identité, suspension, anonymisation   |
| Violation de données            | Création, modification, changement d'état, archivage, invitation                                                                  |
| Tâche                           | Création, modification, changement de statut, mention, assignation, archivage, suppression                                        |
| Commentaire                     | Nouveau message, nouvelle mention                                                                                                 |
| Widget de consentement des cookies | Création d'un widget                                                                                                           |
| Soumission de questionnaire     | Réponse refusée, validée ou finalisée, invitation, annotations, plan d'actions généré, réponse en attente de validation           |
| Modèle de questionnaire         | Création, modification, suppression                                                                                               |
| Trust Center                    | Création, mise à jour                                                                                                             |
| Rapports d'analyse              | Inscription au rapport mensuel                                                                                                    |
| Relations génériques            | Création, suppression d'une relation                                                                                              |
| Evaluation de risque            | Création, modification, changement d'état                                                                                         |
| Point de contrôle               | Création, modification, revue                                                                                                     |
| Acteur                          | Import, création, modification, changement de statut, suppression, revue                                                          |
| Jeu de données                  | Import                                                                                                                            |
| Actif                           | Import, création, modification, changement de statut, suppression, revue                                                          |
| Catégorie de personne concernée | Import, création, modification, changement de statut, suppression                                                                 |
| Données                         | Import, création, modification, changement de statut, suppression                                                                 |
| Mesure de sécurité              | Import, création, modification, changement de statut, suppression                                                                 |
| Team                            | Ajout ou retrait d'un utilisateur, création, modification, suppression                                                            |
| Unité organisationnelle         | Ajout ou retrait d'une équipe, modification, suppression                                                                          |
| Contrat                         | Création, modification, changement de statut, suppression, revue, signature électronique, assignation, expiration                 |
| Système d'IA                    | Création, modification, changement d'étape, suppression, revue, invitation à compléter                                            |
| Projet de conformité            | Création, archivage, changement de statut                                                                                         |
| Audit de conformité             | Création, archivage, finalisation                                                                                                 |
| Campagne de tests               | Création, finalisation                                                                                                            |
| Reporting personnalisé          | Création, modification, mise à la corbeille, restauration, suppression définitive                                                 |

Par exemple, pour les traitements, vous pouvez activer ou non la modification, le changement de statut ou la suppression d'une relation :

<figure><img src="../../.gitbook/assets/settings-notifications-3.png" alt="Événements de la catégorie Traitement de données, chacun avec son interrupteur"><figcaption><p>Les événements de la catégorie Traitement de données</p></figcaption></figure>

Pour les questionnaires, vous pouvez choisir de recevoir un e-mail lorsqu'une réponse est refusée ou validée, lors d'une invitation à répondre ou lorsqu'une annotation est ajoutée :

<figure><img src="../../.gitbook/assets/settings-notifications-4.png" alt="Événements de la catégorie Soumission de questionnaire, chacun avec son interrupteur"><figcaption><p>Les événements de la catégorie Soumission de questionnaire</p></figcaption></figure>

## Notifications automatiques

Certaines notifications sont **systémiques** : Dastra les envoie par e-mail quelles que soient vos préférences de notification.

**Votre compte**

* Invitation à rejoindre l'organisation
* Vérification de l'adresse e-mail et changement d'adresse
* Réinitialisation du mot de passe
* Code de connexion à usage unique
* Message de bienvenue à la création d'un compte d'essai

**Questionnaires**

* Invitation à répondre à un questionnaire
* Demande de validation, envoyée aux validateurs quand une réponse est soumise (sauf pour un questionnaire sans validation), puis relancée auprès de ceux qui n'ont pas encore validé
* Questionnaire validé, envoyé aux participants si la personne qui valide choisit d'envoyer la notification

**Conformité**

* Campagne de tests : invitation, relance et expiration
* Audit de conformité : invitation, relance et expiration

**Trust Center**

* Demande de téléchargement d'un document, envoyée aux utilisateurs désignés sur le Trust Center ou, à défaut, aux propriétaires de l'organisation

**Envois faits par un utilisateur ou une règle**

* Lien de partage envoyé par e-mail
* E-mail envoyé par l'action d'envoi d'e-mail d'une règle de workflow
* Message envoyé depuis la fiche d'un traitement, d'une violation de données ou d'un système d'IA aux personnes qui y sont rattachées

**Alertes**

* Erreurs répétées d'une intégration (trois erreurs de suite) et intégration désactivée, envoyées aux propriétaires de l'organisation
* Erreur d'un webhook, envoyée à l'adresse de rapport configurée sur le webhook
* Résultat de synchronisation Filerskeepers ou ServiceNow, envoyé aux utilisateurs choisis dans l'intégration
* Échéance d'un contrat, 7 jours puis 1 jour avant, envoyée aux utilisateurs du contrat
* Demande d'exercice de droits : échec de remise d'un message au demandeur, envoyé à l'opérateur, et sollicitation des responsables d'actifs concernés par la demande
* Fin d'abonnement, envoyée aux propriétaires de l'organisation

Les autres e-mails suivent vos préférences, notamment les mentions, les commentaires, les assignations, les nouveaux messages d'un demandeur, l'alerte d'expiration d'un contrat ou d'une violation de données le jour de l'échéance, et le rapport mensuel.

## Bonnes pratiques

* Activez les e-mails pour les activités nécessitant une action de votre part (questionnaires, demandes, violations de données).
* Consultez régulièrement le centre de notifications pour suivre l'activité qui vous concerne.
* Vérifiez votre dossier « Notifications » dans votre boîte mail si vous pensez ne plus recevoir certains messages.
* Pour un DPO : activez toutes les catégories et vérifiez que son rôle a la case **Notification** cochée sur les modules qu'il suit.
* Pour un contributeur : privilégiez les tâches, les commentaires et les questionnaires.

## FAQ

### Je ne reçois plus mes notifications, que faire ?

Vérifiez ces points dans l'ordre :

1. Vos préférences : dans **Centre de notifications**, depuis le menu de votre avatar, vérifiez que l'événement est activé.
2. Votre rôle : pour les événements d'un module (création, modification, changement d'état, etc.), demandez à un administrateur si la case **Notification** de ce module est cochée dans votre rôle (**Configuration de l'organisation** > **Rôles et permissions**). Sans elle, vous ne recevez ni l'e-mail ni la notification dans la cloche.
3. Le délai d'envoi : la plupart des e-mails sont regroupés dans un résumé envoyé à chaque heure pile.
4. L'auteur de l'action : par défaut, vous ne recevez pas de notification pour les actions que vous effectuez vous-même.
5. Votre messagerie : assurez-vous que les e-mails de Dastra ne sont pas redirigés vers le dossier « Promotions » ou « Spam ».

### Puis-je recevoir un résumé mensuel ?

Oui, vous pouvez recevoir un résumé mensuel des activités de votre espace de travail. Dans **Centre de notifications**, activez l'événement **Préférences : inscription au rapport mensuel** de la catégorie **Rapports d'analyse**.

## Voir aussi

* [Paramétrer votre profil utilisateur](../../getting-started/setup/profile.md)
* [Configurer les rôles et permissions](roles.md)
* [Suivre vos questionnaires](../questionnaires/README.md)
