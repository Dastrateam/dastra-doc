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

1. **Le centre de notifications**, ouvert par l'icône en forme de cloche en haut à droite de l'écran. Il affiche toutes les notifications d'activité de l'espace de travail dans l'application.
2. **Les notifications par e-mail**. Chaque utilisateur choisit les événements qu'il reçoit dans la page **Centre de notifications**. Indépendamment de ce choix, son rôle peut lui envoyer un résumé de l'activité de chaque module.

{% hint style="warning" %}
La page **Centre de notifications** du menu de votre avatar ne règle que les e-mails. La cloche affiche toujours toutes les notifications d'activité, quels que soient les événements que vous activez ou désactivez dans cette page.
{% endhint %}

## Centre de notifications dans l'application

Le centre de notifications regroupe toutes les notifications d'activité, visibles via l'icône en forme de cloche, en haut à droite de l'écran. Il comporte deux onglets : **Notifications** et **Tâches assignées**.

* Il est accessible à tous les utilisateurs de l'espace de travail.
* Il n'est pas personnalisable : il est commun à l'ensemble de l'espace de travail.
* Il ne dépend ni de la permission **Notification** des rôles ni de vos préférences d'e-mail.
* Il contient les notifications générales sur les activités récentes : création, modification ou suppression d'éléments.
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

Ces deux réglages sont indépendants et déclenchent chacun leurs propres e-mails :

* La permission **Notification** du rôle se règle par module. Un administrateur la coche ou non dans **Configuration de l'organisation** > **Rôles et permissions**. Lorsqu'elle est cochée, les utilisateurs qui ont ce rôle reçoivent d'office un e-mail de résumé de l'activité du module, compilé environ une heure après la dernière activité. Leurs préférences n'ont aucun effet sur ce résumé.
* Vos préférences se règlent par événement, dans la page **Centre de notifications**. Chaque événement activé vous envoie un e-mail, que la case **Notification** du module soit cochée ou non dans votre rôle.

| Case **Notification** du module dans votre rôle | Événement dans vos préférences | E-mails reçus                                              |
| ----------------------------------------------- | ------------------------------ | ---------------------------------------------------------- |
| Cochée                                          | Activé                         | Le résumé d'activité du module et l'e-mail de l'événement. |
| Cochée                                          | Désactivé                      | Le résumé d'activité du module uniquement.                 |
| Non cochée                                      | Activé                         | L'e-mail de l'événement uniquement.                        |
| Non cochée                                      | Désactivé                      | Aucun e-mail, sauf les notifications automatiques.         |

Les deux réglages ne sont pas liés. Cocher ou décocher la case **Notification** dans un rôle ne modifie pas les préférences des utilisateurs. La page **Centre de notifications** affiche tous les interrupteurs, quel que soit votre rôle.

{% hint style="info" %}
Exemple : votre rôle a la case **Notification** cochée pour le module Tâches, mais pas pour le module Traitements, et vous avez désactivé tous les événements de tâche. Vous recevez quand même le résumé d'activité des tâches. Pour les traitements, vous recevez uniquement les e-mails des événements activés dans la catégorie Traitement de données.
{% endhint %}

Les [notifications automatiques](#notifications-automatiques) sont envoyées même si l'événement est désactivé dans vos préférences.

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

Certaines notifications sont **systémiques** : Dastra les envoie par e-mail même si vous avez désactivé l'événement ou la catégorie correspondante dans vos préférences. Elles concernent votre compte, les actions qui vous sont directement adressées et les alertes sur le service :

* Votre compte : invitation, vérification de l'adresse e-mail, mot de passe
* Invitation à répondre à un **questionnaire** ou à une **campagne de tests**
* Demande d'approbation
* Message lié à une **demande d'exercice de droits**
* Lien de partage
* E-mail envoyé par l'action d'envoi d'e-mail d'une **règle de workflow**
* Alerte d'erreur d'une **intégration** ou d'un **webhook**
* Fin d'abonnement

Les mentions (@nom) et les assignations ne sont pas systémiques. Elles dépendent de vos préférences, comme les autres événements des catégories Commentaire, Tâche et Demande.

## Bonnes pratiques

* Activez les e-mails pour les activités nécessitant une action de votre part (questionnaires, demandes, violations de données).
* Consultez régulièrement le centre de notifications pour le suivi global de l'espace de travail.
* Vérifiez votre dossier « Notifications » dans votre boîte mail si vous pensez ne plus recevoir certains messages.
* Pour un DPO : activez toutes les catégories et vérifiez que son rôle a la case **Notification** cochée sur les modules qu'il suit.
* Pour un contributeur : privilégiez les tâches, les commentaires et les questionnaires.

## FAQ

### Je ne reçois plus mes notifications, que faire ?

Vérifiez ces points dans l'ordre :

1. Vos préférences : dans **Centre de notifications**, depuis le menu de votre avatar, vérifiez que l'événement est activé.
2. Le résumé d'activité : si vous attendez le résumé d'un module, demandez à un administrateur si la case **Notification** de ce module est cochée dans votre rôle (**Configuration de l'organisation** > **Rôles et permissions**). Le résumé est envoyé environ une heure après la dernière activité sur le module.
3. L'auteur de l'action : par défaut, vous ne recevez pas de notification pour les actions que vous effectuez vous-même.
4. Votre messagerie : assurez-vous que les e-mails de Dastra ne sont pas redirigés vers le dossier « Promotions » ou « Spam ».

### Puis-je recevoir un résumé mensuel ?

Oui, vous pouvez recevoir un résumé mensuel des activités de votre espace de travail. Dans **Centre de notifications**, activez l'événement **Préférences : inscription au rapport mensuel** de la catégorie **Rapports d'analyse**.

## Voir aussi

* [Paramétrer votre profil utilisateur](../../getting-started/setup/profile.md)
* [Configurer les rôles et permissions](roles.md)
* [Suivre vos questionnaires](../questionnaires/README.md)
