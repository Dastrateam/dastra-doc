---
description: >-
  Gérez les notifications dans Dastra : centre de notifications dans
  l'application, notifications par e-mail et permission « Notification » des
  rôles.
---

# Notifications

## Vue d'ensemble

Dans Dastra, les notifications vous tiennent informé des activités importantes liées à vos traitements, questionnaires, tâches ou demandes d'exercice de droits.

Il existe **deux types de notifications**, indépendants l'un de l'autre :

1. **Le panneau de notifications**, ouvert par l'icône de notifications en haut à droite de l'écran. Il affiche l'activité récente de l'espace de travail dans l'application.
2. **Les notifications par e-mail**. Chaque utilisateur choisit les événements qu'il reçoit dans la page **Centre de notifications**, et son rôle détermine les modules pour lesquels ces e-mails sont envoyés.

{% hint style="warning" %}
Malgré son nom, la page **Centre de notifications** du menu de votre avatar ne règle pas le panneau de notifications de l'application. Les événements que vous y activez ou désactivez ne concernent que les e-mails.
{% endhint %}

## Panneau de notifications dans l'application

Le panneau de notifications regroupe les alertes visibles via l'icône de notifications, en haut à droite de l'écran. Il comporte deux onglets : **Notifications** et **Tâches assignées**.

* Il est accessible à tous les utilisateurs de l'espace de travail.
* Il n'est pas personnalisable : il est commun à l'ensemble de l'espace de travail.
* Il ne dépend ni de la permission **Notification** des rôles ni de vos préférences d'e-mail.
* Il contient les notifications générales sur les activités récentes : création, modification ou suppression d'éléments.
* Le bouton **Rafraîchir** recharge la liste, **Afficher plus** ouvre la page d'historique, et l'interrupteur **Mon activité** limite la liste à vos propres actions.

<figure><img src="../../.gitbook/assets/settings-notifications-1.png" alt="Panneau de notifications avec les onglets Notifications et Tâches assignées"><figcaption><p>Le panneau de notifications</p></figcaption></figure>

{% hint style="info" %}
Exemple : « Le traitement Gestion du recrutement a été modifié ».
{% endhint %}

## Notifications par e-mail

Un e-mail d'activité dépend de deux réglages : la permission **Notification** de votre rôle, définie par un administrateur, et vos préférences personnelles, que vous gérez depuis votre profil.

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

Ces deux réglages agissent à des niveaux différents :

* La permission **Notification** du rôle se règle par module. Un administrateur la coche ou non dans **Configuration de l'organisation** > **Rôles et permissions**. Elle ouvre ou ferme les e-mails de ce module pour tous les utilisateurs qui ont ce rôle.
* Vos préférences se règlent par événement. Chaque utilisateur active ou désactive chaque événement dans la page **Centre de notifications**.

Vous recevez un e-mail uniquement lorsque les deux sont activés :

| Case **Notification** du module dans votre rôle | Événement dans vos préférences | Résultat                                                                                   |
| ----------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------ |
| Cochée                                          | Activé                         | Vous recevez un e-mail compilé, environ une heure après la dernière activité sur le module. |
| Cochée                                          | Désactivé                      | Aucun e-mail pour cet événement.                                                           |
| Non cochée                                      | Activé                         | Aucun e-mail sur ce module, bien que l'interrupteur soit activé dans vos préférences.      |
| Non cochée                                      | Désactivé                      | Aucun e-mail.                                                                              |

Les deux réglages ne sont pas liés. Cocher la case **Notification** dans un rôle n'active aucun événement dans les préférences des utilisateurs, et la décocher n'en désactive aucun. La page **Centre de notifications** affiche tous les interrupteurs, quel que soit votre rôle : un interrupteur activé ne garantit donc pas l'envoi d'un e-mail.

{% hint style="info" %}
Exemple : votre rôle a la case **Notification** cochée pour le module Tâches, mais pas pour le module Traitements. Vous recevez les e-mails des événements de tâche que vous avez activés. Vous ne recevez aucun e-mail sur les traitements, même si tous les événements de la catégorie Traitement de données sont activés dans vos préférences.
{% endhint %}

Les [notifications automatiques](#notifications-automatiques) font exception : elles sont envoyées même si l'événement est désactivé dans vos préférences.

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

Certaines notifications sont **systémiques** : Dastra les envoie par e-mail même si vous avez désactivé l'événement ou la catégorie correspondante dans vos préférences. Elles concernent des actions qui vous sont directement adressées :

* Invitation à un **questionnaire**
* **Assignation** à une tâche ou à une demande
* Invitation à compléter le **registre des traitements**
* Envoi immédiat d'une **invitation planifiée** (si l'option est activée)

Les mentions (@nom) dans un commentaire ou une tâche ne sont pas systémiques. Elles suivent la règle du rôle et de vos préférences, comme les autres événements des catégories Commentaire et Tâche.

## Bonnes pratiques

* Activez les e-mails pour les activités nécessitant une action de votre part (questionnaires, demandes, violations de données).
* Consultez régulièrement le panneau de notifications pour le suivi global de l'espace de travail.
* Vérifiez votre dossier « Notifications » dans votre boîte mail si vous pensez ne plus recevoir certains messages.
* Pour un DPO : activez toutes les catégories et vérifiez que son rôle a la case **Notification** cochée sur les modules qu'il suit.
* Pour un contributeur : privilégiez les tâches, les commentaires et les questionnaires.

## FAQ

### Je ne reçois plus mes notifications, que faire ?

Vérifiez ces points dans l'ordre :

1. Votre rôle : demandez à un administrateur si la case **Notification** est cochée pour le module concerné dans votre rôle (**Configuration de l'organisation** > **Rôles et permissions**). Sans elle, vous ne recevez aucun e-mail sur ce module, même si l'événement est activé dans vos préférences.
2. Vos préférences : dans **Centre de notifications**, depuis le menu de votre avatar, vérifiez que l'événement est activé.
3. L'auteur de l'action : par défaut, vous ne recevez pas de notification pour les actions que vous effectuez vous-même.
4. Le délai d'envoi : l'e-mail est compilé et envoyé environ une heure après la dernière activité sur le module.
5. Votre messagerie : assurez-vous que les e-mails de Dastra ne sont pas redirigés vers le dossier « Promotions » ou « Spam ».

### Puis-je recevoir un résumé mensuel ?

Oui, vous pouvez recevoir un résumé mensuel des activités de votre espace de travail. Dans **Centre de notifications**, activez l'événement **Préférences : inscription au rapport mensuel** de la catégorie **Rapports d'analyse**.

## Voir aussi

* [Paramétrer votre profil utilisateur](../../getting-started/setup/profile.md)
* [Configurer les rôles et permissions](roles.md)
* [Suivre vos questionnaires](../questionnaires/README.md)
