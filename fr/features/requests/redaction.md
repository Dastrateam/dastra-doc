---
description: >-
  Caviardez les documents joints à une demande d'exercice de droits directement
  depuis Dastra, avec ou sans assistance IA.
---

# Caviardage des documents

Lors du traitement d'une demande d'exercice de droits, vous devez souvent transmettre des documents au demandeur : copie d'identité, contrat, historique de compte, dossier client. Ces documents contiennent presque toujours des informations confidentielles qui ne doivent pas être communiquées : données relatives à des tiers, données contractuelles internes, références nominatives.

Dastra intègre un outil de caviardage dans la demande. L'interface l'appelle **Occultation de fichier**.

***

## Comment accéder à l'occultation

L'outil s'ouvre depuis les pièces jointes de la demande. Il accepte les fichiers PDF, PNG et JPEG, et dépend de votre offre : le bouton n'apparaît pas si l'occultation n'y est pas incluse.

1. Dans le menu **Demandes**, ouvrez **Registre des demandes**, puis la demande à traiter.
2. Dans la section **Exécution de la demande**, ouvrez l'onglet **Pièces jointes**. Importez le document si nécessaire.
3. Sur la ligne du fichier, cliquez sur l'icône **Occultation des données**. Vous pouvez aussi ouvrir l'aperçu du fichier, puis cliquer sur **Occultation des données**.

L'éditeur **Occultation de fichier** s'ouvre sur le document.

<figure><img src="../../.gitbook/assets/dsr-request-processing-attachments.png" alt="Onglet Pièces jointes d'une demande, avec les icônes d'aperçu, d'occultation, de téléchargement et de suppression sur la ligne du fichier"><figcaption><p>Les pièces jointes de la demande, avec l'icône d'occultation sur chaque fichier compatible</p></figcaption></figure>

***

## Occulter manuellement

Tracez à la souris les zones à masquer sur chaque page. L'éditeur affiche le nombre d'occultations posées et propose ces actions :

* **Retirer l'occultation** supprime une zone.
* **Annuler la dernière occultation** revient en arrière d'une zone.
* **Effacer les occultations de la page** et **Effacer toutes les occultations** repartent d'une page blanche.
* Les boutons de zoom et de changement de page facilitent la lecture des documents longs.

<figure><img src="../../.gitbook/assets/caviardage-manuel.gif" alt="Sélection manuelle des zones à masquer sur un document"><figcaption><p>Tracez les zones à occulter directement sur le document</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/requests-redaction-1.png" alt="L'éditeur Occultation de fichier avec le document, les zones occultées en noir et la barre d'outils"><figcaption><p>L'éditeur Occultation de fichier</p></figcaption></figure>

***

## Passer d'un document à l'autre

Quand la demande contient plusieurs fichiers PDF, PNG ou JPEG, l'éditeur affiche à gauche de la barre d'outils les boutons **Document précédent** et **Document suivant** (flèches) et la liste **Document à occulter**, qui numérote les documents et où vous cherchez un document par son nom. Ces contrôles n'apparaissent pas quand la demande ne contient qu'un seul fichier à occulter, et ils sont inactifs pendant le chargement, l'analyse par IA et l'enregistrement.

Si le document ouvert porte des occultations non enregistrées, Dastra demande de confirmer avec le message « Vos occultations sur ce document n'ont pas été enregistrées et seront perdues. Ouvrir l'autre document quand même ? ». Chaque document s'ouvre sans occultation, avec un volet **Occultation automatique par IA** revenu à son état de départ.

<figure><img src="../../.gitbook/assets/requests-redaction-5.png" alt="La barre d'outils de l'éditeur avec les boutons Document précédent et Document suivant et la liste Document à occulter ouverte, qui numérote trois documents" width="500"><figcaption><p>Les contrôles pour changer de document</p></figcaption></figure>

***

## Occulter avec l'IA

Dans l'éditeur, cliquez sur **Caviarder auto.** pour ouvrir le volet **Occultation automatique par IA**, à droite du document. L'IA analyse le document, repère les données personnelles de tiers (noms, adresses, coordonnées, numéros d'identification) et place des zones d'occultation. Aucune donnée n'est conservée au-delà de la session. Le texte du document, extrait par reconnaissance de caractères (OCR), est envoyé au modèle d'IA par blocs : il contient par nature des données personnelles. Dastra ne journalise ni ce texte ni les valeurs détectées, et les zones proposées ne sont pas enregistrées avant votre validation. Le détail figure dans [Quelles données sont transmises au modèle](../general/ai-assistant/how-it-works.md#quelles-donnees-sont-transmises-au-modele).

{% hint style="warning" %}
**Offre Bleu.** La reconnaissance de caractères et l'analyse du texte sont réalisées par Mistral AI, et non par Azure.
{% endhint %}

Le volet reste ouvert à côté du document : vous pouvez changer de page, zoomer, tracer ou retirer des zones pendant que vous réglez l'analyse. Il propose, de haut en bas :

* **Exclure les informations de la personne concernée de l'occultation** : cochée par défaut, pour que les données du demandeur restent lisibles.
* **Règles de caviardage** : les règles retenues pour cette analyse. Voir [Règles de caviardage par IA](redaction-rules.md).
* **Pour cette occultation uniquement**, avec les deux champs propres au document :
  * **Instruction personnalisée** : une consigne complémentaire, par exemple occulter aussi tous les noms d'entreprise.
  * **Expressions supplémentaires à occulter** : jusqu'à 20 expressions à masquer partout où elles apparaissent. Saisissez une expression, puis appuyez sur Entrée.
* **Enregistrer la règle**, sous ces deux champs, qui en fait une règle réutilisable.

Cliquez ensuite sur **Caviarder auto.**, en bas du volet. Le volet reste ouvert pendant l'analyse, et ses champs sont inactifs jusqu'à la fin. Une notification annonce le nombre de zones proposées, par exemple « 3 zones d'occultation proposées. Vérifiez-les avant d'enregistrer. » Si l'IA ne trouve aucune donnée de tiers supplémentaire, elle l'indique aussi. Le bouton **Caviarder auto.** n'apparaît que si l'occultation par IA est incluse dans votre offre.

<figure><img src="../../.gitbook/assets/requests-redaction-2.png" alt="L'éditeur Occultation de fichier avec le volet Occultation automatique par IA ouvert à droite du document : règles de caviardage retenues, instruction personnalisée et expression propres à cette occultation"><figcaption><p>Le volet Occultation automatique par IA, à côté du document</p></figcaption></figure>

Les zones proposées s'ajoutent à celles déjà présentes sur le document : supprimez celles qui sont détectées à tort et ajoutez celles que l'IA a manquées. Pour ajuster une consigne, modifiez le volet puis cliquez de nouveau sur **Caviarder auto.** : les nouvelles zones s'ajoutent aux précédentes. Pour repartir d'un document vierge avant un nouvel essai, cliquez d'abord sur **Effacer toutes les occultations**.

Fermez le volet avec **Fermer le volet** (croix), ou en cliquant de nouveau sur **Caviarder auto.** dans la barre d'outils. Tant que l'éditeur reste ouvert sur ce document, le volet garde ses réglages. À chaque ouverture d'un document, y compris le même après fermeture de l'éditeur, le volet revient à son état de départ : règles par défaut et règles mémorisées, champs vides.

<figure><img src="../../.gitbook/assets/caviardage-analyse-ia.gif" alt="Analyse IA d'un document et détection automatique des zones contenant des identifiants de tiers"><figcaption><p>L'IA analyse le document et place les zones d'occultation à valider</p></figcaption></figure>

{% hint style="warning" %}
Le résultat de l'IA est une proposition de départ, pas une décision finale. Une personne qualifiée doit revoir et valider chaque zone avant la transmission.
{% endhint %}

***

## Règles de caviardage par IA

Pour ne pas ressaisir les mêmes consignes à chaque document, enregistrez-les sous forme de règles de caviardage, partagées par tous les utilisateurs de l'espace de travail. Les règles retenues figurent dans la section **Règles de caviardage** du volet. Leur création, leurs droits et leur gestion dans les paramètres sont décrits dans [Règles de caviardage par IA](redaction-rules.md).

***

## Enregistrer le fichier occulté

Une fois la revue terminée, cliquez sur **Enregistrer le fichier occulté**. Le bouton reste inactif tant qu'aucune zone n'est posée. Le commutateur **Supprimer le fichier original**, activé par défaut, détermine ce que devient l'original :

* Activé : le fichier occulté remplace définitivement l'original, qui est supprimé.
* Désactivé : le fichier occulté est ajouté comme nouvelle pièce jointe, nommée avec le suffixe `-redacted`, et l'original est conservé.

Dastra vous demande de confirmer avant d'enregistrer. Les pages sont aplaties en images : le texte masqué n'existe plus dans le fichier produit et il est impossible de l'extraire. Un fichier occulté porte l'indicateur **Données caviardées**, avec le nombre de zones occultées.

Le fichier occulté ne peut pas dépasser 50 Mo. Au-delà, Dastra n'enregistre rien et affiche « Le fichier occulté dépasserait 50 Mo et ne peut pas être enregistré. Découpez le document en fichiers plus petits avant de l'occulter. » Pour découper un PDF volumineux, voir [Pièces jointes](process.md#pieces-jointes).

{% hint style="info" %}
Un simple rectangle opaque posé sur un PDF non aplati peut être contourné et ne constitue pas un caviardage conforme. L'aplatissement en image est la méthode recommandée par les autorités de protection des données.
{% endhint %}

***

## Bonnes pratiques

* Relisez le document occulté avant l'envoi pour vérifier qu'aucune information confidentielle n'est visible.
* Désactivez **Supprimer le fichier original** pour conserver l'original dans la demande, par exemple pour votre dossier de conformité, sauf si votre politique interne impose sa suppression.
* Pour les documents volumineux ou complexes (contrats de plusieurs pages, relevés de compte), combinez la détection par IA avec une relecture manuelle page par page.
