---
description: >-
  Envoyez tous les e-mails de Dastra avec votre propre service de messagerie et
  votre domaine : Office 365, Gmail ou serveur SMTP.
---

# Configuration du SMTP

Cette page explique comment envoyer les e-mails de Dastra avec votre propre service de messagerie : Office 365, Gmail ou serveur SMTP. Elle s'adresse aux propriétaires de l'organisation.

## Principe de fonctionnement

Par défaut, Dastra envoie ses e-mails avec son propre service SMTP, depuis l'adresse `no-reply@dastra.eu`.

### E-mails concernés

Le réglage s'applique à tous les e-mails envoyés par Dastra, par exemple :

* les [notifications](../notifications.md) en temps réel : nouveaux commentaires, nouvelles tâches, nouvelles demandes, etc. ;
* les rappels et les alertes de conformité ;
* les e-mails d'échange dans le cadre d'une [demande d'exercice de droits](../../requests/README.md) ;
* le suivi des incidents et des workflows ;
* les invitations des répondants aux [questionnaires](../../questionnaires/README.md) ;
* les [invitations](../../../getting-started/setup/users.md) de nouveaux utilisateurs.

Une fois votre service configuré, tous ces e-mails passent par lui, pour tous les espaces de travail de l'organisation. Ils partent de l'adresse d'expéditeur que vous avez choisie, et non plus de `no-reply@dastra.eu`.

{% hint style="warning" %}
Personnaliser le SMTP peut rendre la plateforme instable. N'effectuez cette configuration que si vous êtes certain du bon fonctionnement et de la délivrabilité de votre service d'envoi d'e-mails.
{% endhint %}

## Intérêt de personnaliser le SMTP

Dastra assure la disponibilité et la sécurité des envois d'e-mails transactionnels. Selon votre politique interne de sécurité, vous pouvez toutefois avoir besoin de maîtriser vous-même ces envois. Personnaliser le SMTP vous donne la main sur :

* le routage des e-mails, qui suivent vos flux de messagerie ;
* l'adresse d'expéditeur : les e-mails partent de votre domaine, que vos destinataires reconnaissent ;
* l'authentification des e-mails (SPF, DKIM, DMARC), gérée par votre infrastructure comme pour vos autres e-mails ;
* les journaux d'envoi et de délivrabilité, conservés dans vos outils, avec vos propres règles de sécurité et d'archivage.

## Envoyer avec votre domaine

Pour que les e-mails de Dastra partent de votre domaine (par exemple `notifications@votredomaine.com`), faites-les passer par votre propre service de messagerie. Vous avez le choix entre :

* le connecteur **Outlook (MS Office 365)** ou **Gmail (Google workspace)** ;
* votre serveur SMTP.

Aucun enregistrement DNS n'est à ajouter pour Dastra. Les e-mails sont émis par votre service : vos enregistrements SPF, DKIM et DMARC existants s'appliquent, comme pour vos autres e-mails.

| Critère | Outlook (MS Office 365) | Gmail (Google workspace) | Serveur SMTP |
| --- | --- | --- | --- |
| Ce que fournit votre équipe IT | Un compte autorisé à envoyer avec l'adresse choisie, connecté par OAuth 2.0 | Un compte autorisé à envoyer avec l'adresse choisie, connecté par OAuth 2.0 | Le nom et le port du serveur, un utilisateur et son mot de passe, une adresse d'expéditeur validée |
| Modification DNS pour Dastra | Non | Non | Non |
| SPF, DKIM et DMARC | Gérés par votre infrastructure | Gérés par votre infrastructure | Gérés par votre infrastructure |

## Délivrabilité et journaux d'envoi

Avec votre propre service, votre infrastructure porte la responsabilité de la bonne délivrabilité. Assurez-vous que :

* vos enregistrements SPF, DKIM et DMARC sont correctement configurés ;
* votre réputation d'expéditeur est bonne ;
* votre domaine et votre adresse IP ne figurent pas sur une liste de spam.

Vous maîtrisez aussi vos journaux d'envoi. Les équipes de Dastra ne voient plus les informations de remise, de refus ou de blocage des e-mails.

## Accès et prérequis

La page se trouve dans **Paramètres de l'organisation** > **SMTP personnalisé**. Elle est réservée aux propriétaires de l'organisation et au plan Enterprise (fonctionnalité de sécurité avancée).

Vous avez deux possibilités :

* connecter un fournisseur (**Outlook (MS Office 365)** ou **Gmail (Google workspace)**) : voir [Intégration des fournisseurs externes](office-365-gmail.md) ;
* renseigner les paramètres de votre serveur SMTP, décrits ci-dessous.

Pour un serveur SMTP, munissez-vous des éléments suivants :

* le nom du serveur SMTP (par exemple `smtp.yourservice.com`) ;
* le port du serveur SMTP (25 par défaut) ;
* le nom d'utilisateur et le mot de passe du serveur ;
* une adresse e-mail d'expéditeur valide (par exemple `noreply@yourservice.com`) : votre fournisseur SMTP doit l'avoir validée ;
* un alias d'expéditeur, c'est-à-dire le nom affiché comme expéditeur (par exemple `Équipe conformité`).

{% hint style="warning" %}
Dastra impose une connexion sécurisée par TLS, en version 1.2 au minimum. Votre serveur SMTP doit la proposer.
{% endhint %}

## Configuration

1. Ouvrez [la page de configuration du SMTP](https://app.dastra.eu/general-settings/smtp).
2. Dans la section **SMTP Personnalisé**, renseignez **Nom du serveur SMTP (TLS obligatoire)**, **Port du serveur SMTP**, **Nom d'utilisateur du serveur SMTP**, **Mot de passe du serveur SMTP**, **Email du sender** et **Alias du sender**.
3. Cliquez sur **Enregistrer**.

<figure><img src="../../../.gitbook/assets/settings-smtp-config-form.png" alt="Formulaire de configuration du serveur SMTP avec les champs serveur, port, utilisateur, mot de passe, e-mail et alias de l'expéditeur"><figcaption><p>Le formulaire de configuration du serveur SMTP</p></figcaption></figure>

À l'enregistrement, Dastra se connecte à votre serveur et envoie un message de test à l'adresse e-mail de votre compte. Si la connexion échoue, la configuration n'est pas enregistrée et le message d'erreur du serveur s'affiche.

Quand un fournisseur est connecté, le formulaire SMTP personnalisé est désactivé. Cliquez d'abord sur **Supprimer l'intégration** pour utiliser votre propre serveur.

## Tests

Une fois la configuration enregistrée, le bouton **Tester** apparaît. Cliquez dessus et confirmez : Dastra envoie un message de test à l'adresse e-mail de votre compte personnel.

Vous pouvez aussi vérifier que les e-mails de notification proviennent bien de votre serveur. Créez par exemple un commentaire dans un traitement et regardez si vous recevez la notification dans votre boîte aux lettres.

* **Vous ne recevez pas d'e-mail** : soit la notification n'a pas été déclenchée, soit la configuration du SMTP est en cause.
* **Vous recevez un e-mail** : vérifiez que votre serveur SMTP et votre expéditeur figurent dans le détail du message.

{% hint style="info" %}
[Comment afficher le détail d'un e-mail dans Gmail](https://support.google.com/mail/answer/29436?hl=fr).

[Comment afficher le détail d'un e-mail dans Outlook](https://support.microsoft.com/fr-fr/office/afficher-les-en-t%C3%AAtes-de-message-internet-dans-outlook-cd039382-dc6e-4264-ac74-c048563d212c)
{% endhint %}
