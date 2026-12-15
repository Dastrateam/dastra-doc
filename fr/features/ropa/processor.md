---
description: Apprenez à utiliser le registre "Sous-traitant" de Dastra.
---

# Registre "Sous-traitant"

## Introduction

L'article 30 du RGPD prévoit des obligations spécifiques pour le _registre du responsable de traitement_ de données personnelles et pour le _registre du sous-traitant_. Si votre organisme agit à la fois en tant que sous-traitant et en tant que responsable de traitement, votre registre doit donc clairement distinguer les deux catégories d'activités.

**En pratique, dans cette hypothèse, la CNIL vous recommande de tenir 2 registres :**

1. un pour les traitements de données personnelles dont vous êtes vous-même responsable,
2. un autre pour les traitements que vous opérez, en tant que sous-traitant, pour le compte de vos clients.

La suite de cette page traite uniquement du registre "Sous-traitant".

## Le registre "Sous-traitant"

Chaque sous-traitant doit tenir un registre moins étendu.&#x20;

Ce registre contient :&#x20;

* les **coordonnées du sous-traitant**, de son représentant le cas échéant et de son DPO&#x20;
* les **coordonnées de tous les responsables de traitement pour le compte desquels le sous-traitant agit** (en général, les clients)&#x20;
* les **catégories de données** traitées&#x20;
* les **destinataires**&#x20;
* les **transferts** hors EEE&#x20;
* les **mesures de sécurité**

Dans Dastra, un traitement créé en tant que sous-traitant est documenté en 12 sections : **Général**, **Parties prenantes**, **Finalités**, **Actifs**, **Données**, **Clients**, **Personnes concernées**, **Droits des personnes**, **Destinataires**, **Mesures**, **Documentation** et **Récapitulatif**.

Par rapport à un traitement en tant que responsable de traitement, la section **Clients** vous permet de déclarer les responsables de traitement pour le compte desquels vous agissez (en général, vos clients), et il n'y a pas de section **Analyse d'impact**.

<figure><img src="../../.gitbook/assets/ropa-processor-1.png" alt="Navigation entre les sections d'un traitement en tant que sous-traitant"><figcaption><p>Les différentes sections d'un traitement "sous-traitant" dans Dastra</p></figcaption></figure>

## La section Clients

La section **Clients** liste les responsables de traitement pour le compte desquels vous traitez les données, en général vos clients. Vous devez signer un contrat avec chacun d'eux, qui comprend les clauses prévues à l'article 28 du RGPD.

<figure><img src="../../.gitbook/assets/ropa-processor-2.png" alt="Section Clients d'un traitement en tant que sous-traitant avec le bouton Ajouter client/RT"><figcaption><p>La section Clients d'un traitement en tant que sous-traitant</p></figcaption></figure>

Pour déclarer un client :

1. Cliquez sur **Ajouter client/RT**.
2. Choisissez **Répertoire des acteurs (recommandé)** pour sélectionner un acteur de votre référentiel, ou **Sélectionner une unité organisationnelle**. Seules les entités peuvent être choisies comme clients (voir [Sélectionner des entités](#selectionner-des-entites)).
3. Si vous le souhaitez, décrivez vos opérations dans **Décrire les opérations effectuées sur les données**.
4. Si le client est aussi destinataire des données, activez **Le client/responsable du traitement est-il destinataire des données ?**. Sous **A quelles données a-t-il accès ?**, choisissez **Accès à toutes les données (par défaut)** ou **Accès à certains jeux de données** et cochez les jeux de données concernés.
5. Validez.

Pour ajouter plusieurs clients à la fois, cliquez sur la flèche à droite de **Ajouter client/RT**, puis choisissez **Ajouter acteurs en masse** pour sélectionner plusieurs acteurs, ou **Ajouter unités org. en masse** pour sélectionner plusieurs unités organisationnelles.

Le menu **...** en bout de ligne propose **Modifier** le client, **Envoyer un e-mail** (voir [Envoyer un e-mail aux clients](#envoyer-un-e-mail-aux-clients)), **Modifier l'acteur** et **Supprimer**. Lorsque votre espace de travail utilise le module Contrats, **Générer DPA** crée l'accord de sous-traitance du client. Pour supprimer plusieurs clients, cochez-les puis cliquez sur **Supprimer**.

Pour transmettre à un client uniquement ses propres données, utilisez l'option **Exporter pour un client** de la fenêtre d'export : le fichier exclut alors les autres clients (voir [Exporter / importer le registre](export-import.md)).

### Sélectionner des entités

Seules les entités peuvent être des clients, car un département n'a pas de personnalité juridique. Dans l'arbre des unités organisationnelles, les départements restent visibles mais vous ne pouvez pas les sélectionner.

Dans la fenêtre **Ajouter unités org. en masse**, vous pouvez cocher plusieurs entités d'un coup :

1. Passez la souris sur une entité qui en contient d'autres.
2. Cliquez sur **Sélectionner les entités filles (n)**. Dastra coche toutes les entités qu'elle contient, à tous les niveaux, sans cocher l'entité elle-même. Le nombre entre parenthèses est celui de ces entités.
3. Décochez les entités que vous ne voulez pas, ou cochez-en d'autres : chaque case reste modifiable.

Lorsque toutes les entités filles sont cochées, le bouton devient **Désélectionner les entités filles (n)**. Les entités déjà déclarées comme clients sont cochées et verrouillées.

<figure><img src="../../.gitbook/assets/ropa-processor-4.png" alt="Fenêtre Ajouter unités org. en masse avec le bouton Sélectionner les entités filles affiché au survol d'une entité" width="1140"><figcaption><p>Sélection des entités filles dans l'arbre des unités organisationnelles</p></figcaption></figure>

### Envoyer un e-mail aux clients

Vous pouvez écrire à vos clients sans quitter le traitement. Ouvrez la fenêtre **Envoyer un e-mail** de l'une de ces façons :

* **Un client** : dans le menu **...** de sa ligne, cliquez sur **Envoyer un e-mail**. L'entrée est inactive pour un client saisi sans acteur ni unité organisationnelle.
* **Tous les clients** : cliquez sur le bouton en forme d'enveloppe à droite de **Ajouter client/RT** (info-bulle **Envoyer un e-mail à ces personnes**). La fenêtre propose tous les clients du traitement ; retirez ensuite ceux qui ne doivent pas recevoir l'e-mail.
* **Depuis n'importe quelle section** : cliquez sur la flèche à droite de **Enregistrer**, puis sur **Envoyer un e-mail**. Vous ajoutez alors vous-même les destinataires.

La même fenêtre est disponible dans les sections **Parties prenantes** et **Destinataires**.

Dans la fenêtre :

1. Vérifiez les destinataires dans **À**. Chacun est une pastille que vous retirez avec l'icône corbeille. Utilisez **Ajouter un utilisateur** ou **Ajouter un acteur** pour en ajouter. Un acteur ou un utilisateur reçoit l'e-mail à son adresse, une unité organisationnelle le reçoit par son responsable.
2. Si un message **n destinataire(s) ne recevront pas l'e-mail** s'affiche, cliquez sur ce message. La raison est indiquée pour chaque destinataire (voir le tableau ci-dessous).
3. Saisissez l'**Objet** (180 caractères au plus) et le **Message**. Pour partir d'un modèle de document, cliquez sur **Sélectionner un modèle** dans la barre d'outils de l'éditeur.
4. Dans **Section**, choisissez la section du traitement vers laquelle pointe le lien de l'e-mail. Par défaut, c'est la section dans laquelle vous étiez ; avec **Toutes les sections**, le lien ouvre le **Récapitulatif** du traitement. Les utilisateurs reçoivent ce lien. Les acteurs reçoivent l'e-mail sans lien, car ils n'ont pas accès au traitement.
5. Cliquez sur **Envoyer à n destinataire(s)**.

Les raisons possibles sont :

| Raison | Signification |
| --- | --- |
| **Aucune adresse e-mail** | L'acteur n'a pas d'adresse. Saisissez-la sous son nom, dans la fenêtre : elle est enregistrée sur l'acteur et réutilisée. Sans droit de modification des acteurs, demandez à une personne autorisée de l'ajouter. |
| **Aucun responsable** | L'unité organisationnelle n'a pas de responsable membre de l'espace de travail. |
| **Adresse e-mail non vérifiée** | L'utilisateur, ou le responsable de l'unité, n'a pas vérifié son adresse. |
| **Même adresse qu'un autre destinataire** | Une adresse ne reçoit qu'un seul e-mail. Le destinataire devient joignable si vous retirez l'autre. |

<figure><img src="../../.gitbook/assets/ropa-processor-3.png" alt="Fenêtre Envoyer un e-mail avec les destinataires, un destinataire signalé et les champs Objet, Message et Section" width="1000"><figcaption><p>La fenêtre Envoyer un e-mail depuis la section Clients</p></figcaption></figure>

Une barre de progression (**E-mails envoyés : x/y**) suit l'envoi. À la fin, la fenêtre indique le nombre d'e-mails envoyés et en échec ; cliquez sur **Fermer**. Si vous fermez la fenêtre avant l'envoi, votre message est conservé tant que le traitement reste ouvert.

Un e-mail est envoyé à 100 destinataires au plus, et vous ne pouvez lancer un nouvel envoi qu'une fois le précédent terminé. Sur 24 heures glissantes, un utilisateur peut écrire à 300 destinataires au plus et une organisation à 1 000. Si vous atteignez une limite, Dastra refuse l'envoi et vous invite à réessayer plus tard.

Chaque envoi est consigné dans l'**Historique d'activités** du traitement : l'auteur, l'objet, le nombre de destinataires et le nombre d'envois réussis et en échec. Les adresses et le texte du message n'y figurent pas.

***

{% hint style="info" %}
Vous pouvez changer le type d'un traitement (passer d'un traitement créé en tant que responsable de traitement à un traitement créé en tant que sous-traitant, et inversement).\
[La procédure est disponible ici](faq.md#comment-changer-le-type-dun-traitement-passer-dun-traitement-cree-en-tant-que-responsable-de-traitem)

Quand vous repassez un traitement de sous-traitant en responsable de traitement, les clients qui lui sont liés sont retirés.
{% endhint %}

## Pour aller plus loin

{% content-ref url="controller.md" %}
[le-registre-responsable-de-traitement.md](controller.md)
{% endcontent-ref %}
