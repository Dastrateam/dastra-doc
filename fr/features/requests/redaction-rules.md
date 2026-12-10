---
description: >-
  Enregistrez des règles de caviardage partagées par l'espace de travail pour
  appliquer les mêmes consignes à tous les documents occultés par IA.
---

# Règles de caviardage par IA

Une règle de caviardage enregistre des consignes que vous devriez sinon ressaisir à chaque document. Les règles appartiennent à l'espace de travail : tous ses utilisateurs autorisés à lancer l'occultation automatique par IA les voient et les appliquent, et chaque document est ainsi occulté selon les mêmes consignes. Elles ne concernent que l'occultation automatique par IA, pas les zones tracées à la main. Elles s'utilisent depuis le volet décrit dans [Caviardage des documents](redaction.md).

Une règle comprend :

* un **Nom**, de 100 caractères au plus, unique dans l'espace de travail sans tenir compte des majuscules ;
* une **Instruction personnalisée**, de 600 caractères au plus ;
* des **Expressions supplémentaires à occulter**, 20 au plus ;
* le réglage **Appliquer par défaut**, réservé aux utilisateurs qui ont la permission **Configuration avancée**.

Une règle contient au moins une instruction ou une expression. Un espace de travail contient 50 règles au plus.

## Choisir les règles d'une occultation

La section **Règles de caviardage** du volet liste les règles retenues pour la prochaine analyse, avec le badge **par défaut** sur celles qui sont appliquées par défaut.

* À chaque ouverture d'un document, les règles marquées **Appliquer par défaut** sont retenues. Vous pouvez en retirer une pour le document ouvert : elle revient à l'ouverture suivante.
* Pour ajouter une règle, cliquez sur **Ajouter des règles** (icône plus), puis choisissez la règle dans la liste, qui indique son créateur. Le bouton est inactif quand toutes les règles sont déjà retenues.
* Cliquez sur le nom d'une règle retenue pour afficher son instruction, ses expressions et son créateur.
* **Retirer la règle** (croix) la retire de cette occultation, sans la supprimer.
* Les règles que vous ajoutez sont mémorisées pour vous, dans ce navigateur et pour cet espace de travail : elles sont de nouveau retenues, en plus des règles par défaut, à l'ouverture des documents suivants. Une règle que vous créez depuis le volet est aussi mémorisée. Retirer une règle que vous aviez ajoutée l'oublie.
* **Réinitialiser** ne retient plus que les règles par défaut, y compris celles que vous aviez retirées, oublie les règles mémorisées et vide les champs **Instruction personnalisée** et **Expressions supplémentaires à occulter**. Il ne change ni la case **Exclure les informations de la personne concernée de l'occultation** ni les zones du document.

Sans règle retenue, l'analyse s'appuie sur les seules consignes propres au document. Si l'espace de travail n'a encore aucune règle, la section l'indique : créez-en une pour commencer.

## Créer une règle depuis le volet

1. Saisissez les consignes dans **Instruction personnalisée** et **Expressions supplémentaires à occulter**, lancez l'analyse et ajustez-les jusqu'à obtenir le résultat voulu.
2. Cliquez sur **Enregistrer la règle**. Le bouton reste inactif tant que les deux champs sont vides, et quand l'espace de travail contient déjà 50 règles.
3. Dans la fenêtre **Nouvelle règle de caviardage**, préremplie avec vos consignes, saisissez le **Nom** de la règle. Corrigez au besoin l'instruction et les expressions. Si vous avez la permission **Configuration avancée**, cochez **Appliquer par défaut** pour que la règle soit retenue pour tous les utilisateurs à chaque occultation.
4. Cliquez sur **Enregistrer**.

La notification « La règle a été créée. » s'affiche. La règle est retenue pour l'occultation en cours et mémorisée pour vos documents suivants, les deux champs du volet sont vidés et les zones déjà posées ne changent pas. Si le nom est déjà pris, ou si l'instruction et les expressions sont toutes deux vides, la fenêtre reste ouverte et signale l'erreur sous le champ concerné.

<figure><img src="../../.gitbook/assets/requests-redaction-3.png" alt="La fenêtre Nouvelle règle de caviardage avec le nom, l'instruction, les expressions et la case Appliquer par défaut" width="500"><figcaption><p>La fenêtre de création d'une règle</p></figcaption></figure>

## Modifier ou supprimer une règle

Dans le volet, cliquez sur **Modifier la règle** (crayon) à droite d'une règle retenue. La fenêtre **Modifier la règle** affiche le créateur de la règle. Une modification s'applique aux prochaines occultations de tous les utilisateurs de l'espace de travail.

Pour supprimer la règle, cliquez sur **Supprimer la règle** en bas de cette fenêtre, puis confirmez. La règle n'est plus proposée lors des prochaines occultations ; les fichiers déjà occultés restent inchangés.

Les droits dépendent de votre rôle :

| | Utilisateur autorisé à lancer l'occultation par IA | Même utilisateur qui a aussi la permission **Configuration avancée** |
| --- | --- | --- |
| Voir et appliquer toutes les règles | Oui | Oui |
| Créer une règle | Oui | Oui |
| Modifier ou supprimer une règle | Ses propres règles | Toutes les règles |
| Cocher **Appliquer par défaut** | Non, la case n'apparaît pas | Oui |

Les propriétaires de l'organisation disposent de ces droits dans tous les espaces de travail. Un bouton correspondant à une action non autorisée n'est pas affiché.

## Gérer la bibliothèque dans les paramètres

Les utilisateurs qui ont la permission **Configuration avancée** retrouvent toutes les règles dans les paramètres de l'espace de travail : section **Processus**, **Demandes d'exercice de droit**, section **Règles de caviardage par IA**. La section n'apparaît que si votre offre inclut l'occultation de fichier et l'occultation automatique par IA. Dans le volet, l'icône d'aide de la section **Règles de caviardage** propose, si vous avez cette permission, le lien **Gérer les règles de caviardage**, qui ouvre cette section dans un nouvel onglet.

En haut de la section, le nombre de règles est rappelé avec la limite, par exemple « 3 règles sur 50 », à côté du bouton **Ajouter une règle**. Chaque ligne affiche :

* le nom de la règle, avec le badge **Appliquer par défaut** le cas échéant ;
* l'aperçu de l'instruction, ou **Aucune instruction** ;
* le créateur, avec la mention **Créé par** ;
* le nombre d'expressions ;
* les boutons **Modifier** et **Supprimer**.

Les règles sont triées par nom. Quand aucune règle n'existe, le bouton **Créer une première règle** ouvre la fenêtre de création. À 50 règles, les boutons de création sont inactifs : supprimez une règle pour en ajouter une.

<figure><img src="../../.gitbook/assets/requests-redaction-4.png" alt="La section Règles de caviardage par IA des paramètres des demandes, avec la liste des règles, leurs badges et leurs boutons" width="485"><figcaption><p>La bibliothèque de règles dans les paramètres des demandes</p></figcaption></figure>

## Ce que l'IA prend en compte

* Les expressions de toutes les règles retenues et celles du document sont recherchées dans le texte, et chaque occurrence trouvée devient une zone proposée. Une expression présente dans plusieurs règles, ou à la fois dans une règle et dans les champs du document, n'est recherchée qu'une fois, quelle que soit la casse : elle ne produit pas de zone en double.
* Les instructions des règles retenues, puis celle du document, sont transmises ensemble à l'IA. Les limites de caractères et d'expressions s'appliquent à chaque règle et aux champs du document séparément, pas à leur total.
* Une règle modifiée s'applique dès l'analyse suivante, pour tous les utilisateurs.
* Le journal d'audit enregistre la création, la modification et la suppression d'une règle avec son nom, jamais son instruction ni ses expressions, qui peuvent contenir des données personnelles. Elles restent visibles des utilisateurs autorisés à lancer l'occultation par IA.
