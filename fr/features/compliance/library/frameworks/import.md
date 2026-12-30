---
description: >-
  Créez un framework à partir d'un modèle Dastra ou importez-le depuis un
  fichier JSON ou Excel, puis adaptez-le en créant une version.
---

# Import et modèles Dastra

Dans **Conformité** > **Bibliothèque** > **Frameworks**, cliquez sur **Créer un framework**. Deux des trois méthodes de la fenêtre créent un framework déjà rempli : **A partir d'un modèle** et **Importer un framework**. La troisième, **À partir de zéro**, crée un framework vierge (voir [Création de framework personnalisé](custom.md)) et dépend de votre offre.

<figure><img src="../../../../.gitbook/assets/compliance-import-1.png" alt="Fenêtre Créer un framework avec les trois méthodes de création" width="700"><figcaption></figcaption></figure>

Un framework créé à partir d'un modèle ou d'un fichier est **publié** d'emblée. Ses chapitres et ses exigences sont verrouillés et le bouton **Modifier** est désactivé : pour les adapter, créez une version (voir [Versions de framework](versions.md)). Le nom, le logo et la description restent modifiables, ainsi que la [méthode de notation](scoring.md) selon votre offre.

Les deux méthodes demandent le droit d'import sur la bibliothèque.

{% hint style="warning" %}
Créer un framework consomme un crédit de framework de votre organisation. Quand le quota est atteint, vous pouvez encore consulter les détails d'un modèle, mais pas le créer tant que vous n'avez pas libéré de place ou augmenté votre quota. Les versions ne consomment pas de crédit.
{% endhint %}

{% tabs %}
{% tab title="À partir d'un modèle" %}
Un modèle Dastra apporte la structure des chapitres, les exigences, les contrôles, les risques et les menaces liés, ainsi que la méthode de notation, les seuils et les mesures clés du framework. Vérifiez-le avant usage : l'application rappelle que les modèles sont purement indicatifs et que Dastra ne garantit ni leur exhaustivité ni leur conformité.

<figure><img src="../../../../.gitbook/assets/compliance-framework-import-template-1.png" alt="Fenêtre Créer un framework avec la bibliothèque de modèles, la source de la bibliothèque et la langue"><figcaption></figcaption></figure>

{% columns %}
{% column %}
1. Cliquez sur **Créer un framework**, puis sur **A partir d'un modèle**.
2. Recherchez un modèle par son nom. Réglez si besoin la **Source de données de la bibliothèque** (par défaut **Modèles créés par Dastra** ; **Bibliothèque partenaire** si votre organisation en a une) et la langue. La liste propose aussi les espaces de travail où vous avez un rôle, tous pour un propriétaire, y compris l'espace courant. Un modèle d'un autre espace se charge avec vos droits dans cet espace.
3. Pour examiner un modèle avant de le choisir, ouvrez ses détails. Le panneau a les onglets **Détails**, **Exigences**, **Contrôles**, **Risques** et **Menaces**. L'onglet **Détails** affiche la méthode de notation en lecture seule.
4. Sélectionnez le modèle. La fenêtre affiche un **Aperçu** : une simulation qui indique, pour chaque élément, s'il sera créé ou mis à jour. Un contrôle, un test, un risque ou une menace de même référence déjà présent dans votre bibliothèque est mis à jour avec le contenu du modèle. Rien n'est encore enregistré.
5. Cliquez sur **Créer**. Le framework est ajouté à votre bibliothèque.
{% endcolumn %}

{% column %}
<figure><img src="../../../../.gitbook/assets/compliance-import-3.png" alt="Aperçu des éléments qui seront créés à partir du modèle de framework"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

<figure><img src="../../../../.gitbook/assets/compliance-import-2.png" alt="Panneau de détails d'un modèle de framework avec les onglets Détails, Exigences, Contrôles, Risques et Menaces"><figcaption></figcaption></figure>

Vous pouvez créer de nouveau un framework à partir du même modèle, même si un framework de ce nom existe déjà dans l'espace de travail pour la même langue. Le nouveau framework reçoit un numéro, par exemple « ISO 27001 (2) ». Les frameworks de la corbeille comptent dans cette numérotation.
{% endtab %}

{% tab title="Importer un fichier" %}
Vous pouvez importer un framework que vous avez préparé ou exporté depuis Dastra. Cette méthode demande un crédit de framework disponible. Le fichier peut contenir la méthode de notation, les seuils et les mesures clés du framework.

1. Cliquez sur **Créer un framework**, puis sur **Importer un framework**. Si la bibliothèque est vide, le bouton **Importer un framework** est aussi proposé directement.
2. Choisissez le format : **JSON** pour un fichier .json, ou **Classeur excel complexe** pour un classeur de plusieurs feuilles.
3. Pour un classeur Excel, cliquez sur **Télécharger le modèle de fichier** : l'import s'en sert pour reconnaître les données. Activez **Utiliser les noms de colonnes ou états natifs (Recommandé pour importer les données)** si votre fichier reprend les noms de colonnes natifs.
4. Envoyez votre fichier, un seul à la fois.
5. Dastra affiche d'abord une simulation, sans rien modifier. Le tableau indique pour chaque élément s'il sera **Créé**, **Mis à jour**, **Ignoré** ou **Simulé**, avec les totaux. Vérifiez-le, puis cliquez sur **Valider** pour importer.

<figure><img src="../../../../.gitbook/assets/compliance-framework-import-file-1.png" alt="Fenêtre d'import d'un framework au format Excel avec le modèle de fichier à télécharger et l'option des colonnes natives" width="700"><figcaption></figcaption></figure>

L'import crée le framework et tous les éléments qu'il contient. Comme pour un modèle, importer de nouveau un fichier dont le nom et la langue existent déjà ajoute un numéro au nouveau framework.
{% endtab %}
{% endtabs %}

## Mettre à jour depuis le modèle d'origine

Quand une version plus récente du modèle d'origine est disponible, la carte du framework affiche le badge **Mise à jour disponible** et sa fiche propose de mettre à jour. La mise à jour crée une nouvelle version publiée, qui devient la version actuelle, sans modifier les versions antérieures ni les projets qui les utilisent. Voir [Versions de framework](versions.md).
