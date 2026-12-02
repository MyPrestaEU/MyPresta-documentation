---
title: Éditeur en masse des caractéristiques produit - documentation et manuel utilisateur
sidebar:
  label: Éditeur en masse des caractéristiques produit - documentation et manuel utilisateur
description: Manuel de configuration et de dépannage pour les boutiques qui disposent déjà d'Éditeur en masse des caractéristiques produit.
---

> ⚠️ **Notice:** This is the documentation officielle du module PrestaShop.
> - 🛒 **Vous trouverez la spécification commerciale complète, le journal des modifications et les options d'achat sur la page officielle du produit sur MyPresta.eu :** [Acheter le module Bulk Product Features Editor sur MyPresta.eu](https://mypresta.eu/modules/administration-tools/bulk-product-features-editor.html)
> - 🌐 **Portail de documentation en ligne officiel :** [Lire la documentation interactive sur MyPresta.eu](https://mypresta.eu/docs/fr/back-office-tools/bulk-product-features-editor/)
>
> ---


## 1. Prérequis

Ce module fonctionne directement dans PrestaShop et vous permet de modifier les caractéristiques en masse sans outil externe.

- PrestaShop 1.7.6.0 jusqu'à PrestaShop 9. PrestaShop 1.7, PrestaShop 8 et PrestaShop 9 utilisent ce même paquet et les mêmes écrans d'administration.
- Version de PHP requise par la version de PrestaShop installée, avec prise en charge standard de JSON et l'extension de base de données utilisée par PrestaShop.
- cURL (ou accès distant aux URL activé sur le serveur) est utilisé uniquement dans l'onglet **Updates** lors de la vérification d'une mise à jour du module.
- Aucun autre module n'est requis.
- Aucun compte externe ni aucune clé API ne sont requis.

Les catalogues volumineux sont traités par lots AJAX séquentiels de 100 produits par requête, afin qu'une édition en masse sur plusieurs milliers de produits s'achève sans dépasser le temps d'exécution PHP. Laissez l'onglet **Run** ouvert jusqu'à ce que la barre de progression atteigne 100 %.

## 2. Installation

1. Dans le back-office, ouvrez **Modules**, puis **Gestionnaire de modules**.
2. Téléversez l'archive ZIP du module et cliquez sur **Installer**.
3. Recherchez le module dans le **Gestionnaire de modules** et cliquez sur **Configurer**. La page s'ouvre sur l'onglet **Operation**. La barre supérieure affiche également **Products**, **Run**, **History** et **Updates**.
4. Le module n'ajoute pas d'entrée distincte dans le menu gauche de PrestaShop. Vous l'ouvrez toujours depuis **Modules**, **Gestionnaire de modules**, **Configurer**.
5. L'installation ne vide pas le cache de la boutique. À la fin de chaque exécution en masse ou annulation, le module vide automatiquement le cache Smarty.

Pour désactiver temporairement le module, utilisez l'option de désactivation dans le **Gestionnaire de modules**. Vos jeux d'options enregistrés, modèles de conditions et l'historique d'exécutions restent en base de données et redeviennent accessibles dès la réactivation.

Pour supprimer le module, cliquez sur **Désinstaller** et confirmez. La désinstallation supprime l'historique des exécutions du module, les jeux d'options enregistrés, les modèles de conditions et ses paramètres de configuration. Les caractéristiques produit déjà enregistrées dans votre catalogue restent intactes sur chaque fiche. Une réinstallation repart avec un historique et des listes de modèles vides.

## 3. Configuration et utilisation quotidienne

Note sur la langue de l'interface : les captures d'écran ci-dessous proviennent du back-office en anglais. Dans votre boutique, les libellés des onglets et boutons suivent la langue active de votre back-office PrestaShop.

Le flux de travail suit trois étapes dans le menu supérieur, suivies par l'historique :

1. Dans **Operation**, définissez les changements à appliquer : ajouter des caractéristiques à plusieurs produits (ou créer une nouvelle caractéristique multilingue), remplacer des valeurs de caractéristiques existantes, ou supprimer des caractéristiques complètes, des valeurs précises ou toutes les caractéristiques. Vous pouvez combiner les trois actions en une seule exécution.
2. Dans **Products**, construisez un arbre de conditions de sélection produits pour cibler les articles à modifier, ou laissez l'arbre vide pour cibler l'ensemble du catalogue.
3. Dans **Run**, vérifiez le récapitulatif, lancez un aperçu avant modification ou testez un produit précis sans rien écrire en base de données, puis démarrez le traitement par lots.
4. Dans **History**, consultez les 50 dernières exécutions et cliquez sur **Undo** sur une exécution terminée pour annuler une modification en masse et restaurer les valeurs précédentes produit par produit.

Ouvrez **Modules**, **Gestionnaire de modules**, trouvez le module et cliquez sur **Configurer**. La barre de texte sous la navigation du module décrit l'étape active.

### 3.1. Operation

![Jeux d'options enregistrés](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-saved-sets.webp)

L'onglet **Operation** vous permet d'enregistrer des modèles d'actions réutilisables et de sélectionner une ou plusieurs opérations pour l'exécution en cours. Lorsque plusieurs actions sont combinées dans une même exécution, le module applique d'abord la suppression, puis l'ajout et enfin le remplacement, afin que les valeurs fraîchement ajoutées ou remplacées ne soient jamais supprimées durant la même passe.

![Tuiles d'actions](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-tiles.webp)

Cliquez sur une tuile d'action (**Add features**, **Replace features**, **Remove features**) pour l'activer. Son panneau de réglages s'ouvre directement en dessous.

![Réglages de Add features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-add.webp)

![Créer une nouvelle caractéristique](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-new-feature.webp)

![Réglages de Replace features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-replace.webp)

![Réglages de Remove features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-remove.webp)

| Champ | Au départ | Ce qu'il fait |
|---|---|---|
| **Saved option sets** | Liste vide | Affiche vos jeux d'actions enregistrés avec dates de création et de modification. Utilisez **Load** pour remplir le formulaire, **Rename** pour modifier le nom interne, **Update** pour mettre à jour ce jeu avec les réglages courants ou **Delete** pour le supprimer. |
| **Internal name** | Vide | Libellé utilisé pour enregistrer les actions actuelles comme modèle via **Save as template**. Visible uniquement dans le back-office. |
| **Add features** | Décoché | Ajoute les valeurs de caractéristiques choisies, ou une nouvelle caractéristique multilingue avec ses valeurs, aux produits correspondants. Utilisez **Add another entry** pour combiner plusieurs blocs avec des règles de conflit indépendantes. |
| **Feature values** | Vide | Recherchez par nom de caractéristique ou par valeur pour attribuer des valeurs existantes aux produits. Les valeurs choisies apparaissent sous forme de pastilles supprimables sous le champ. |
| **If the product already has this feature with another value** | Replace it with the new values | **Replace it with the new values** remplace la valeur existante de cette caractéristique sur le produit. **Keep its current value** laisse intacts les produits qui disposent déjà d'une valeur. |
| **Add new feature** | Masqué | Ouvre un bloc permettant de saisir le nom d'une nouvelle caractéristique et une ou plusieurs valeurs dans chaque langue active de la boutique. Toute langue laissée vide reprend la langue par défaut. Utilisez **Add new feature value** pour ajouter d'autres valeurs et **Remove new feature** pour fermer le bloc. |
| **Replace features** | Décoché | Retire les valeurs indiquées dans **Values to take off** et applique **New values to put on** en une étape. Prend en charge plusieurs entrées via **Add another entry** et la création d'une nouvelle caractéristique comme cible de remplacement. |
| **If the product does not have the values to take off** | Add the new values | **Add the new values** attribue les nouvelles valeurs aux produits dépourvus de l'ancienne valeur. **Do nothing** ignore les produits sans l'ancienne valeur. |
| **Remove features** | Décoché | Permet de supprimer des caractéristiques complètes, des valeurs précises ou toutes les caractéristiques des produits correspondants. |
| **Remove all features from the products** | Décoché | Une fois cochée, toutes les caractéristiques sont retirées des produits correspondants et les sélecteurs **Whole features** et **Only these feature values** ne s'appliquent plus. |
| **Whole features** | Vide | Supprime toutes les valeurs appartenant aux caractéristiques sélectionnées sur les produits correspondants. |
| **Only these feature values** | Vide | Supprime uniquement les valeurs sélectionnées tout en conservant les autres valeurs présentes sur le produit. |
| **Save and continue** | Bouton | Enregistre l'étape Operation et passe directement à **Products** lorsque la configuration des actions est complète. |

### 3.2. Products

![Conditions de sélection produits](https://mypresta.eu/docs/images/docs/massfeaturespro-products-conditions.webp)

L'onglet **Products** détermine quels produits reçoivent les modifications de caractéristiques. Vous pouvez combiner des conditions dans des groupes imbriqués AND/OR jusqu'à 6 niveaux de profondeur (jusqu'à 200 conditions au total), réorganiser les éléments par glisser-déposer, vérifier le résumé lisible dans **Products match when**, éditer la structure brute avec **Edit as JSON** et conserver autant de modèles de conditions que souhaité dans **Condition templates**. Laisser le constructeur vide cible tous les produits de la boutique.

| Champ | Au départ | Ce qu'il fait |
|---|---|---|
| **Add condition** | Bouton | Ajoute une ligne de condition au groupe. Choisissez un champ, un opérateur et une valeur. |
| **Add group** | Bouton | Crée un groupe imbriqué de conditions combinables avec les connecteurs **AND** ou **OR**. |
| **Champs de condition** | Price (tax excl.) | Prend en charge 11 champs : **Price (tax excl.)** (lt, lte, eq, gte, gt, neq, between), **Virtual product**, **Active product**, **Product feature** (has, not_has), **Feature value** (in, not_in), **Product tag** (has, not_has), **Product attribute** (in, not_in), **Categories** (in, not_in), **Manufacturers** (in, not_in), **Suppliers** (in, not_in) et **Selected products** (in, not_in). |
| **Products match when** | Aucune condition | Résumé en langage clair de tout l'arbre de conditions afin de vérifier la logique du filtre avant toute modification. |
| **Edit as JSON** | Replié | Ouvre une zone de texte contenant l'arbre de conditions au format JSON pour copier, coller ou ajuster les règles tout en gardant l'aperçu synchronisé. |
| **Condition templates** | Liste vide | Enregistrez un nombre illimité d'ensembles de conditions via **Template name** et **Save as template**. Chaque ligne propose **Load**, **Rename**, **Update** et **Delete**. |
| **Only active products** | Activé | Lorsqu'il est activé, les produits désactivés sont toujours exclus quel que soit l'arbre de conditions. Désactivez-le pour inclure aussi les produits inactifs. |
| **Save and continue** | Bouton | Enregistre les conditions de produits et passe à l'onglet **Run**. |

### 3.3. Run

![Aperçu avant exécution](https://mypresta.eu/docs/images/docs/massfeaturespro-run-preview.webp)

L'onglet **Run** résume le plan enregistré, vérifie que tout est prêt, permet de lancer une simulation sans modifier la base de données, permet de tester un produit précis et démarre l'exécution par lots.

![Vérifier un produit précis](https://mypresta.eu/docs/images/docs/massfeaturespro-run-check-product.webp)

| Élément | Au départ | Ce qu'il fait |
|---|---|---|
| **Summary** | Plan enregistré | Liste chaque action enregistrée dans l'ordre, le résumé des conditions produits et l'état de l'option **Only active products**. |
| **Before you run** | 4 vérifications | Confirme que les actions sont complètes, que les produits sont configurés, qu'au moins un produit correspond et qu'aucune autre exécution n'est en cours. **Run** reste désactivé tant que les quatre voyants ne sont pas verts. |
| **Preview (dry run)** | Bouton | Évalue tous les produits correspondants sans rien écrire. Affiche les compteurs **Matching products**, **Will be changed** et **Already right**, ainsi qu'un tableau des 10 premiers écarts produit. |
| **Check the result for a specific product** | Liste vide | Recherchez n'importe quel produit par nom ou référence pour voir les modifications exactes que les actions enregistrées lui appliqueraient. Les conditions produits ne sont pas vérifiées ici et rien n'est enregistré. |
| **Run** | Bouton | Ouvre une fenêtre de confirmation récapitulant les changements prévus. Un clic sur **Run now** démarre l'exécution par lots (100 produits par requête) avec barre de progression en direct, temps écoulé et compteurs de produits modifiés et ignorés. |

### 3.4. History

![Historique et annulation](https://mypresta.eu/docs/images/docs/massfeaturespro-history-undo.webp)

L'onglet **History** affiche les 50 dernières exécutions de la plus récente à la plus ancienne. Avant de modifier la moindre caractéristique produit dans la boutique, le module enregistre les valeurs précédentes de chaque produit dans son historique. Si la sauvegarde de ces données d'annulation échoue, aucune écriture n'est effectuée pour ce lot.

| Colonne / Action | Ce qu'elle affiche ou fait |
|---|---|
| **# / Date / Operation / Feature and value** | Numéro d'exécution, date et heure de début, type d'opération et résumé lisible des changements de caractéristiques appliqués. |
| **Products / Changed** | Nombre total de produits correspondants et nombre de produits effectivement modifiés (les produits déjà conformes à l'état cible sont ignorés). |
| **Status** | État actuel de l'exécution : running, finished, failed, reverting ou undone. |
| **Report** | Ouvre la carte de rapport dans l'onglet **Run** avec les compteurs finaux **Changed** et **Skipped** ainsi qu'un éventuel message d'erreur. |
| **Undo** | Disponible pour les exécutions terminées ou en échec ayant enregistré des éléments modifiés. Après confirmation, supprime les valeurs ajoutées par cette exécution et restaure les valeurs remplacées ou retirées lot par lot. Les modifications manuelles apportées ensuite à ces produits ne sont pas écrasées. |

### 3.5. Updates

![Mises à jour du module](https://mypresta.eu/docs/images/docs/massfeaturespro-updates.webp)

| Champ | Au départ | Ce qu'il fait |
|---|---|---|
| **Manual Check** | Bouton | Cliquez sur **Check Now** pour vérifier si une nouvelle version du module est disponible. |
| **Automatic Notifications** | Activé | Active ou désactive les vérifications périodiques de mise à jour dans le back-office. Cliquez sur **Save** pour enregistrer. |
| **Product Page** | Lien | Ouvre la page du module. |

## 4. Boutique (front-office)

Le module n'enregistre aucun hook front-office et n'affiche aucun bloc ni gabarit personnalisé sur la boutique. Les caractéristiques produit mises à jour sont enregistrées directement dans les tables standard de caractéristiques PrestaShop, de sorte que les fiches produit et les filtres de navigation à facettes les affichent dès la fin d'une exécution. Aucune capture d'écran du front-office n'est fournie car le module n'ajoute aucune interface propre côté boutique.

## 5. Dépannage

- **"The actions are not complete. Finish the Operation step."** - Aucune tuile d'action n'est sélectionnée, ou une entrée active n'a ni valeur sélectionnée ni nom et valeur valides pour une nouvelle caractéristique. Ouvrez **Operation**, complétez l'entrée et cliquez sur **Save and continue**.
- **"No products match the conditions."** - Votre arbre de filtres dans **Products** (ou le bouton **Only active products**) exclut tous les produits de la boutique. Ouvrez **Products**, simplifiez ou ajustez les conditions, vérifiez **Products match when**, puis cliquez sur **Save and continue**.
- **"Another run is in progress. Wait until it finishes."** - Une seule exécution en masse ou annulation peut tourner à la fois afin de préserver la cohérence du catalogue. Attendez la fin du traitement en cours. Si un onglet précédent du navigateur a été fermé en cours de route, le verrou expire automatiquement après 15 minutes sans progression et marque l'exécution bloquée comme échouée.
- **"Your session has expired. Reload the page and try again."** - Le jeton de sécurité du back-office a expiré pendant que l'onglet restait ouvert. Rechargez la page de configuration et recommencez l'action.
- **"Could not save the undo information. Nothing was changed for this batch."** - L'écriture dans la table des éléments d'historique a échoué, le module s'est donc arrêté avant de modifier les caractéristiques produit. Vérifiez les droits de la base de données et l'espace disque disponible, puis réessayez.
- **"There are no features yet."** - Le catalogue de la boutique ne contient encore aucune caractéristique. Cliquez sur **Open Features** pour en créer dans le catalogue PrestaShop, ou utilisez **Add new feature** dans **Add features** pour créer une caractéristique lors de l'exécution.
- **Les caractéristiques mises à jour n'apparaissent pas immédiatement sur la boutique** - Le module vide le cache Smarty à la fin d'une exécution, mais si votre boutique utilise un cache pleine page externe ou un index de recherche à facettes, videz ce cache ou reconstruisez l'index de navigation à facettes.

## 6. Pour les développeurs

### 6.1. Vue d'ensemble

- Classe principale : `Massfeaturespro` (`massfeaturespro.php`, 245 lignes)
- Nom technique : `massfeaturespro`
- Version : `1.0.0`
- Onglet : `administration`
- Auteur : `MyPresta.eu`
- Compatibilité : `ps_versions_compliancy = array('min' => '1.7.6.0', 'max' => '9.99.99')`
- Flux de données : `MassfeatureproAdminBo` enregistre le JSON du plan actif dans `MASSFEATURESPRO_PLAN` ; `MassfeatureproConditions` traduit l'arbre de conditions en identifiants produit via SQL ; `MassfeatureproEngine::evaluate()` calcule en mémoire les écarts par produit (`remove` -> `add` -> `replace`) ; `MassfeatureproEngine::apply()` écrit d'abord les instantanés d'annulation dans `massfeaturespro_history_item`, puis met à jour `feature_product` ; `MassfeatureproHistory` pilote les lots AJAX de 100 produits en exécution et en annulation.

### 6.2. Fichiers

- `massfeaturespro.php` - classe principale du module, installation/désinstallation, `ensureSchema()`, routage dans `getContent()`.
- `classes/MassfeatureproAdminBo.php` - interface back-office, 5 onglets, génération HelperForm, rendu des gabarits et tiroir d'aide.
- `classes/MassfeatureproAjax.php` - répartiteur AJAX avec vérification du jeton administrateur et 12 gestionnaires `mfp_action`.
- `classes/MassfeatureproConditions.php` - nettoyage de l'arbre de conditions, 11 définitions de champs, générateur de requêtes SQL et recherche catalogue.
- `classes/MassfeatureproEngine.php` - évaluateur d'état pur (`evaluate()`), écriture par lots (`apply()`), `preview()` et `checkProduct()`.
- `classes/MassfeatureproHistory.php` - cycle de vie des exécutions, verrou d'exécution unique (`STALE_SECONDS = 900`), `forwardBatch()` et `revertBatch()`.
- `classes/MassfeatureproI18n.php` - assistant de traduction s'appuyant sur l'instance active du module.
- `classes/MassfeatureproPlan.php` - valeurs par défaut du plan, analyseur POST (`operationsFromPost()`), validation et résumés lisibles.
- `classes/MassfeatureproTemplates.php` / `MassfeatureproTemplateList.php` - CRUD et HelperList pour les modèles de conditions enregistrés.
- `classes/MassfeatureproOpTemplates.php` / `MassfeatureproOpTemplateList.php` - CRUD et HelperList pour les jeux d'options enregistrés d'Operation.
- `lib/searchTool/searchTool.php` - fournisseur de recherche AJAX pour produits, catégories, fabricants, fournisseurs, caractéristiques et valeurs de caractéristiques.
- `lib/UpdatesChecker.php` - assistant `massfeaturesproUpdate` de vérification des mises à jour.
- `views/templates/admin/*.tpl` - gabarits Smarty pour le conteneur (`tabs.tpl`), 5 onglets (`tab_*.tpl`), tuiles/panneaux d'actions (`op_*.tpl`) et constructeur de conditions (`conditionBuilder.tpl`).
- `views/js/*.js` et `views/css/*.css` - interactions back-office, constructeur de conditions, modèles d'options, vérification d'un produit et styles.

### 6.3. Contrôleurs

Aucun contrôleur d'administration ou front-office autonome n'est enregistré. Tous les écrans passent par `AdminModules&configure=massfeaturespro` :

- Paramètre d'onglet : `mfp_tab` (`operation`, `products`, `run`, `history`, `updates`).
- Paramètres après enregistrement : `mfp_saved`, `mfp_report`.
- Point d'entrée AJAX : `ajax=1&mfp_action=<action>` exigeant `token` ou `_token` (renvoie HTTP `403` s'il manque, `400` sur action inconnue). Actions prises en charge : `start`, `batch`, `revert_start`, `product_check`, `op_template_list`, `op_template_save`, `op_template_load`, `op_template_delete`, `template_list`, `template_get`, `template_save`, `template_delete`.
- Point d'entrée AJAX de recherche : `ajax=1&searchType=<type>&q=<terme>` servi par `searchToolmassfeaturespro`.

### 6.4. Hooks

Aucun hook n'est enregistré dans `install()`. Le module n'expose aucun hook personnalisé et ne surcharge pas `enable()` ni `disable()`.

### 6.5. Overrides

Le module ne contient aucun override de classe ni de contrôleur.

### 6.6. Base de données

| Table | Contenu |
|---|---|
| `massfeaturespro_history` | Métadonnées d'exécution : `id_history`, `date_add`, `date_upd`, `id_employee`, `operation`, `id_feature`, `feature_name`, `value`, `params`, `product_ids`, `total`, `processed`, `changed`, `skipped`, `status`, `message`. |
| `massfeaturespro_history_item` | Journal d'annulation par produit et par caractéristique : `id_item`, `id_history`, `id_product`, `id_feature`, `action`, `old_values`, `new_values`. |
| `massfeaturespro_template` | Arbres de conditions produit enregistrés : `id_template`, `name`, `conditions`, `date_add`, `date_upd`. |
| `massfeaturespro_op_template` | Jeux d'options Operation enregistrés : `id_template`, `name`, `operations`, `date_add`, `date_upd`. |

`ensureSchema()` s'exécute à l'installation et lors du premier appel à `getContent()` dès que `MASSFEATURESPRO_SCHEMA` diffère de `Massfeaturespro::SCHEMA_VERSION` (`2`), en ajoutant automatiquement les colonnes manquantes (`changed`, `skipped`, `new_values`). `uninstall()` supprime les quatre tables.

### 6.7. Clés de configuration et traductions

- `MASSFEATURESPRO_PLAN` - JSON du plan actuel Operation et Products (valeur par défaut issue de `MassfeatureproPlan::defaults()`, supprimée à la désinstallation).
- `MASSFEATURESPRO_SCHEMA` - version stockée du schéma (`2`, supprimée à la désinstallation).
- `update_massfeaturespro`, `updatev_massfeaturespro` - horodatages et version du vérificateur de mises à jour (supprimées à la désinstallation).
- `mypresta_updates` - indicateur global de notifications automatiques de mise à jour (par défaut `1`, conservé à la désinstallation).
- Les traductions se trouvent dans `translations/{iso}.php` (fourni avec `en.php` et `pl.php`). Les chaînes d'interface passent par `$this->l(...)` et Smarty `{l s='...' mod='massfeaturespro'}` ; les chaînes JavaScript sont transmises via des attributs JSON `data-i18n` depuis `MassfeatureproAdminBo`.

### 6.8. Extension

Comme le module n'affiche aucun gabarit côté front-office, les thèmes n'ont aucun fichier de boutique à surcharger. Les gabarits back-office résident dans `views/templates/admin/` et sont chargés par chemin de fichier dans `Massfeaturespro::renderTemplate()` avec repli sur `module:massfeaturespro/...`.

## 7. Aide

Page du produit : [https://mypresta.eu/fr/services/administratifs/editeur-en-masse-des-caracteristiques-produit.html](https://mypresta.eu/fr/services/administratifs/editeur-en-masse-des-caracteristiques-produit.html)

Si vous avez besoin d'assistance technique, connectez-vous à votre compte client sur [mypresta.eu](https://mypresta.eu), rendez-vous sur la page de contact et choisissez **Support for paid modules**. Le formulaire impose d'être connecté pour les modules payants, ce qui vous permet ensuite de sélectionner ce module directement depuis votre historique d'achats.
