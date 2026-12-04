---
title: My Migration - documentation et manuel d'utilisation du module de migration PrestaShop
sidebar:
  label: My Migration - documentation et manuel d'utilisation du module de migration PrestaShop
description: Manuel de configuration et de dépannage pour les boutiques qui ont déjà My Migration et transfèrent des données d'une boutique PrestaShop vers une autre.
---

> ⚠️ **Notice:** This is the documentation officielle du module PrestaShop.
> - 🛒 **Vous trouverez la spécification commerciale complète, le journal des modifications et les options d'achat sur la page officielle du produit sur MyPresta.eu :** [Acheter le module My Migration - shop to shop migration sur MyPresta.eu](https://mypresta.eu/modules/administration-tools/my-migration-shop-to-shop-migration.html)
> - 🌐 **Portail de documentation en ligne officiel :** [Lire la documentation interactive sur MyPresta.eu](https://mypresta.eu/docs/fr/back-office-tools/my-migration-shop-to-shop-migration/)
>
> ---


## 1. Prérequis

My Migration s'installe sur deux boutiques : l'ancienne boutique d'où vous prenez les données et la nouvelle boutique où vous les transférez.

- PrestaShop 1.7.0.0 à PrestaShop 9. Les deux boutiques peuvent avoir des versions différentes, par exemple 1.7 pour l'ancienne et 9 pour la nouvelle.
- PHP 7.0 ou plus, et au moins la version de PHP exigée par votre version de PrestaShop.
- cURL sur le serveur de la nouvelle boutique. Sans cURL, le module lit l'ancienne boutique avec la lecture d'adresses de PHP (`allow_url_fopen`). Si les deux manquent, l'import est bloqué.
- L'extension Zip sert à créer, téléverser et télécharger les paquets, à installer les plugins et à télécharger une sauvegarde en un seul zip. La connexion directe entre les boutiques fonctionne sans Zip.
- Une limite de mémoire PHP de 256M ou plus et un temps d'exécution maximal d'au moins 30 secondes sont recommandés.
- La même version de My Migration sur les deux boutiques. Une version différente s'affiche comme avertissement avant l'import.
- Aucun autre module n'est nécessaire.
- Si les serveurs ne peuvent pas se joindre, les données passent par un fichier de paquet que vous téléchargez sur l'ancienne boutique et téléversez sur la nouvelle.

L'import avance par petits lots, un grand catalogue ne bute donc pas sur la limite de temps de PHP. Il dure plus longtemps quand il y a beaucoup de produits, d'images et de commandes. Les images et les fichiers partent en lots plus petits que les enregistrements. La nouvelle boutique a besoin d'espace disque libre pour les images et les fichiers de l'ancienne. La vérification préalable compare l'espace libre à la taille des données à transférer.

## 2. Installation

1. Sur les deux boutiques, ouvrez **Modules**, puis **Gestionnaire de modules**.
2. Téléversez le zip du module et cliquez sur **Installer**.
3. Cliquez sur **Configurer** pour **My Migration**. La première page demande le rôle de la boutique.

My Migration n'ajoute aucune entrée au menu de gauche. Tout le travail se fait sur la page de configuration. L'installation ne vide pas le cache de la boutique.

![Choix du rôle](https://mypresta.eu/docs/images/docs/mymigration-role-choose.webp)

Pour désactiver le module, utilisez l'interrupteur dans le **Gestionnaire de modules**. Tant qu'il est désactivé, les redirections 301 créées par un import ne fonctionnent pas, et les clients et employés qui ont encore un mot de passe de l'ancienne boutique ne peuvent pas se connecter.

Pour le supprimer, cliquez sur **Désinstaller** et confirmez. La désinstallation efface le rôle, la connexion, les correspondances, l'historique des imports, les données d'annulation, les redirections 301 et les paramètres des plugins. L'adresse de lecture de l'ancienne boutique cesse de fonctionner, car son jeton est supprimé. Les données déjà importées restent dans la boutique. Les sauvegardes, les paquets, les paquets téléversés et les plugins installés restent sur le serveur. Les règles de transformation et le réglage de vérification des mises à jour sont aussi conservés. Après une nouvelle installation, le module démarre sans rôle et avec un historique vide. Les imports précédents ne peuvent plus être annulés.

## 3. Configuration et travail dans le back-office

Les captures d'écran proviennent d'un back-office en anglais. Le texte reprend les libellés que vous voyez dans le back-office en français.

Une migration transfère toujours les données de la boutique A (source) vers la boutique B (cible). Le processus complet est le suivant :

1. Sur les deux boutiques, ouvrez **Configurer** et choisissez le rôle. L'ancienne boutique est **Cette boutique est la source**, la nouvelle est **Cette boutique est la cible**.
2. Sur la boutique source, ouvrez **Connexion**, activez **API de lecture**, cliquez sur **Enregistrer** et copiez l'**Adresse de lecture**.
3. Sur la boutique cible, ouvrez **Connexion**, collez l'adresse et cliquez sur **Connecter**. Si les boutiques ne se voient pas, créez un paquet sur la boutique source dans **Exporter le paquet**, téléchargez-le et téléversez-le sur la boutique cible dans **Ou utiliser un fichier de paquet**.
4. Sur la boutique cible, ouvrez **Correspondance**. Décidez seulement de ce qui n'a pas été associé automatiquement : langues, devises et boutiques.
5. Facultatif : ouvrez **Règles** et ajoutez des modifications à appliquer pendant l'import, par exemple multiplier les prix.
6. Ouvrez **Périmètre**. Choisissez les données, les filtres et les options. Cliquez d'abord sur **Lancer une simulation**. Elle montre ce qui se passerait et ne change rien.
7. Cliquez sur **Démarrer l'importation**. L'onglet **Import** affiche la progression. Gardez-le ouvert jusqu'à la fin du travail.
8. Lisez le rapport et les erreurs. Relancez les enregistrements en échec. Si quelque chose s'est mal passé, annulez l'import depuis **Import** ou **Historique**.
9. À la fin, désactivez l'**API de lecture** sur la boutique source.

La boutique source n'est jamais modifiée. Seule la boutique cible écrit des données. Le processus se termine avec les données dans la boutique cible, un rapport dans **Historique** et, si vous laissez **Créer des redirections 301** activé, des redirections des anciennes adresses vers les nouvelles pages.

### 3.1 Rôle de la boutique

Ouvrez **Modules**, **Gestionnaire de modules**, **My Migration**, **Configurer**. Tant qu'aucun rôle n'est choisi, la barre du haut affiche **Rôle** avec **Sélectionné : Non sélectionné**, et la page affiche deux cartes.

| Option | Au départ | Effet |
|---|---|---|
| **Cette boutique est la source** | non choisie | La boutique DEPUIS laquelle vous déménagez. Le module publie une adresse privée en lecture seule, protégée par un jeton secret. Par cette adresse, la boutique cible lit le catalogue, les clients, les commandes, les paramètres et les fichiers (images produits, pièces jointes, logos). Rien n'est supprimé, modifié ni verrouillé dans cette boutique. Choisissez-la sur votre boutique actuelle (ancienne) quand elle doit continuer à fonctionner sans changement pendant la migration. |
| **Cette boutique est la cible** | non choisie | La boutique VERS laquelle vous déménagez. Elle récupère les données et les fichiers et les enregistre ici. Vous collez l'adresse de la boutique source et le module teste la connexion. Langues, devises, boutiques, transporteurs et statuts sont associés à ceux qui existent déjà, rien n'est donc dupliqué. Vous choisissez quoi transférer, jusqu'aux types de données individuels, puis lancez l'import. Il avance par petits lots et peut être mis en pause, repris et annulé. |

Cliquez sur **Enregistrer le rôle**. La page affiche **Rôle enregistré.** et ouvre l'onglet **Instructions**. Si vous cliquez sur **Enregistrer le rôle** sans choisir de carte, le message **Choisissez si cette boutique est la source ou la cible.** apparaît.

Sous les cartes, l'encadré **Comment fonctionne une migration** montre les quatre étapes : installer le module sur les deux boutiques, connecter, associer et choisir le périmètre, importer.

Pour changer de rôle plus tard, cliquez sur la case **Rôle** dans la barre du haut. Le module demande **Changer de rôle efface la connexion enregistrée. Continuer ?** Changer de rôle efface la connexion et la correspondance enregistrées. Les données déjà importées restent.

### 3.2 Barre du haut et aide

La barre du haut affiche le nom du module, la case **Rôle** et les onglets du rôle choisi. **Mises à jour** est toujours à droite. Sur la boutique cible, un point vert à côté de **Connexion**, **Correspondance** et **Import** indique que l'étape est faite.

Chaque onglet a le bouton **Aide** en bas à droite. Il ouvre un panneau avec les sections **À quoi sert cette page** et **Ce qu'il faut configurer** pour l'onglet ouvert. La ligne sous la barre décrit l'onglet en une phrase.

### 3.3 Boutique source : Instructions

![Instructions sur la boutique source](https://mypresta.eu/docs/images/docs/mymigration-source-instructions.webp)

La **Liste de contrôle pour la boutique source** affiche l'état de chaque étape : **Rôle sélectionné : source**, **Activer l'API de lecture** (avec **L'API est activée** une fois fait), **Copier l'adresse de lecture**, **Facultatif : partager la clé des mots de passe** et **Passer à la boutique cible**. Le bouton **Ouvrir Connexion** mène à l'étape suivante.

En dessous, la page explique ce qui est transféré, ce qu'il faut faire avant de commencer, les outils supplémentaires, ce qui n'est pas transféré, le fonctionnement de l'annulation et ce qu'il faut faire après l'import. Les mêmes sujets sont décrits dans les chapitres 3.7 à 3.13 de ce manuel.

### 3.4 Boutique source : Connexion

![Connexion sur la boutique source](https://mypresta.eu/docs/images/docs/mymigration-source-connection.webp)

Ce formulaire décide si la boutique cible peut lire les données de cette boutique.

| Champ | Au départ | Effet |
|---|---|---|
| **API de lecture** | Non | Permet à la boutique cible de lire les données de cette boutique. Désactivez-la à la fin de la migration. Tant qu'elle est désactivée, la boutique cible ne peut ni se connecter ni poursuivre un import. |
| **Partager la clé de mot de passe** | Non | La boutique cible vérifie les anciens mots de passe avec cette clé, les clients et les employés gardent donc leurs mots de passe. Activez-la si les comptes doivent fonctionner avec l'ancien mot de passe. Si elle est désactivée, les clients et les employés doivent passer par la récupération du mot de passe sur la nouvelle boutique. |
| **Adresse de lecture** | remplie après l'installation | L'adresse à coller dans la boutique cible. **Copier** la place dans le presse-papiers. Elle contient un jeton secret. Ne la communiquez qu'à la boutique cible. |
| **Renouveler l'adresse** | un bouton | Crée un nouveau jeton. L'ancienne adresse cesse de fonctionner immédiatement. La page affiche **Adresse renouvelée. Copiez-la à nouveau.** Collez la nouvelle adresse dans la boutique cible. |

Cliquez sur **Enregistrer**. La page affiche **Paramètres enregistrés.** Si la boutique source est en mode maintenance, ajoutez l'IP du serveur cible dans **Paramètres de la boutique**, **Paramètres généraux**, **Maintenance**.

### 3.5 Boutique source : Exporter le paquet

![Exporter le paquet](https://mypresta.eu/docs/images/docs/mymigration-source-export-package.webp)

Utilisez un paquet quand le serveur cible ne peut pas joindre la boutique source, par exemple une boutique sur un ordinateur local ou derrière un pare-feu. Un paquet est un zip avec les données et les fichiers de cette boutique. Il est écrit par petites étapes, il fonctionne donc aussi pour les grandes boutiques.

**Données à transférer** fonctionne comme dans l'onglet **Périmètre** de la boutique cible (chapitre 3.11) : **Toute la boutique**, les groupes et **Détails** avec les types de données individuels. Les **Filtres d'exportation** sont aussi les mêmes. Les langues et les devises sont toujours incluses.

Cliquez sur **Créer un paquet**. La page affiche **Le paquet est en cours de création.** et une barre de progression. Gardez la page ouverte jusqu'à l'apparition de **Le paquet est prêt**.

![Paquet prêt](https://mypresta.eu/docs/images/docs/mymigration-source-package-ready.webp)

| Élément | Effet |
|---|---|
| **Télécharger** | Télécharge le zip. Téléversez-le sur la boutique cible dans **Connexion**, **Ou utiliser un fichier de paquet**. |
| **Paquets** | Tous les paquets créés, avec **Date**, **Statut**, **Enregistrements** et **Taille**. |
| **Ouvrir** | Affiche la progression ou le résultat de ce paquet. |
| **Supprimer** | Après la question **Supprimer le paquet ?**, efface les fichiers du paquet sur le serveur. |

Si l'extension Zip manque, le module laisse le paquet sous forme de dossier sur le serveur et affiche **Le paquet est un dossier**. Copiez ce dossier sur le serveur cible (par exemple par FTP) et indiquez son chemin dans la boutique cible.

Si vous cliquez sur **Créer un paquet** sans données choisies, le message **Sélectionnez au moins un type de données à transférer.** apparaît.

### 3.6 Boutique source : Plugins

![Plugins](https://mypresta.eu/docs/images/docs/mymigration-source-plugins.webp)

Un plugin ajoute des données que PrestaShop n'a pas en standard, par exemple les données d'un module tiers. Le même plugin doit être installé et activé sur les deux boutiques.

| Élément | Effet |
|---|---|
| **Téléverser un plugin (.zip)** | Installe un plugin à partir d'un zip. Le module prévient d'abord qu'un plugin est du code PHP exécuté avec les mêmes droits que la boutique. N'installez que des plugins de MyPresta.eu ou d'un développeur de confiance, et faites une sauvegarde avant. |
| **Vérifier le catalogue de plugins** | Télécharge la liste des plugins de MyPresta.eu. Les plugins installables apparaissent sous **Disponible à l'installation** avec le bouton **Installer**. Une version plus récente affiche **Mettre à jour**. Avant la première vérification, la page affiche **Le catalogue n'a pas encore été vérifié.** |
| **Transfert activé** / **Transfert désactivé** | Active ou désactive les données du plugin. Sur la boutique source cela signifie les exporter, sur la boutique cible les importer. |
| **Paramètres du plugin** | Ouvre les paramètres du plugin, s'il en a. Sinon, la page affiche **Ce plugin n'a aucun paramètre.** |
| **Désinstaller le plugin** | Supprime les fichiers du plugin du serveur. Les données enregistrées par des imports précédents restent dans la boutique, mais ce plugin ne peut plus servir à les annuler. |

Tous les boutons fonctionnent sans recharger la page. L'encadré **Besoin de migrer un ensemble de données non standard ?** mène à **Contactez-nous** quand vous avez besoin d'un plugin pour vos données.

### 3.7 Boutique cible : Instructions

![Instructions sur la boutique cible](https://mypresta.eu/docs/images/docs/mymigration-target-instructions.webp)

La **Liste de contrôle pour la boutique cible** affiche **Rôle sélectionné : cible**, **Se connecter à la source**, **Associer les langues, devises et boutiques**, **Choisir la portée et les options** et **Lancer l'import**. Chaque étape a un bouton qui ouvre son onglet. Vert signifie fait.

La page explique aussi :

- **Ce qui est transféré** : les fichiers suivent leurs enregistrements : images et miniatures des produits, pièces jointes, fichiers des produits virtuels, images des catégories, marques, fournisseurs et magasins, images CMS, fichiers de personnalisation et fichiers du service client.
- **Avant de commencer** : sauvegarde complète de la boutique cible, même version du module sur les deux boutiques, le serveur cible doit joindre la source et il faut de l'espace disque.
- **Non transféré** : thèmes, fichiers des modules et données des autres modules (sauf si un plugin les gère), secrets de la configuration (mots de passe SMTP et de paiement, clés API, domaines de la boutique). Les mots de passe des clients et des employés sont transférés. Un client dont l'e-mail existe déjà sur la cible est ignoré, pas remplacé.
- **Après l'import** : lisez les erreurs et relancez les enregistrements en échec, videz le cache, reconstruisez l'index de recherche, régénérez les miniatures si vous avez changé les tailles d'images, téléchargez le fichier des redirections et désactivez l'API de la source.

### 3.8 Boutique cible : Connexion

![Connexion sur la boutique cible](https://mypresta.eu/docs/images/docs/mymigration-target-connection.webp)

La section **Boutique source** relie cette boutique à la source.

| Champ | Au départ | Effet |
|---|---|---|
| **Adresse source** | vide | Collez l'adresse copiée sur la boutique source (onglet **Connexion**). Elle doit commencer par http:// ou https://. |
| **Vérifier le certificat SSL** | Oui | Laissez-le activé. Désactivez-le seulement si la source a un certificat auto-signé ou expiré et que vous faites confiance à la connexion. |

Cliquez sur **Connecter**. Le module lit le résumé de la source : version de PrestaShop, langues, devises, boutiques et nombre d'enregistrements. La page affiche **Connecté.** et un encadré vert avec le nom de la boutique, la version de PrestaShop et **Les données sont prêtes à être importées.** Avant la première connexion, l'encadré affiche **Non connecté**.

La section **Ou utiliser un fichier de paquet** est la deuxième voie :

| Champ | Au départ | Effet |
|---|---|---|
| **Fichier de paquet (zip)** | vide | Le zip créé sur la boutique source dans **Exporter le paquet**. Les gros fichiers partent en morceaux, la limite de téléversement de PHP ne compte donc pas. À la fin du téléversement, la page affiche **Téléversé. Cliquez sur Utiliser ce paquet.** |
| **Chemin sur le serveur** | vide | Au lieu du téléversement : le chemin complet d'un zip de paquet ou d'un dossier de paquet décompressé que vous avez placé sur ce serveur (par exemple par FTP). |

Cliquez sur **Utiliser ce paquet**. La page affiche **Connecté.** Désormais, le paquet est la source de l'import.

### 3.9 Boutique cible : Correspondance

![Correspondance](https://mypresta.eu/docs/images/docs/mymigration-target-mapping.webp)

La correspondance associe les langues, devises et boutiques de la source à celles qui existent déjà ici, pour que l'import ne crée pas de doublons. Les éléments avec le même code ISO sont associés automatiquement et n'apparaissent pas dans la liste. Quand tout est associé, la page affiche **Tout est associé**.

Ce qui n'a pas pu être associé apparaît dans le formulaire **Éléments à associer** :

| Champ | Au départ | Effet |
|---|---|---|
| **Langues** | **Créer** | Choisissez une langue existante de cette boutique ou **Créer** pour l'ajouter pendant l'import. |
| **Devises** | **Créer** | Choisissez une devise existante ou **Créer** pour l'ajouter. |
| **Boutiques**, **Méthode** | **Associer à une boutique existante** | **Associer à une boutique existante** écrit les données de la boutique source dans la boutique choisie dans **Boutique cible**. **Créer une nouvelle boutique** ajoute une nouvelle boutique pendant l'import. |
| **Domaine**, **Domaine SSL**, **Chemin** | vide | Seulement avec **Créer une nouvelle boutique**. Saisissez le domaine uniquement quand vous créez une nouvelle boutique. |

Cliquez sur **Enregistrer**. La page affiche **Mappage enregistré.** et ouvre **Périmètre**.

**Tous les mappages** affiche chaque paire de langues, devises, boutiques, groupes de clients, statuts de commande, transporteurs, groupes de règles de taxes et profils d'employés. **Associés** signifie qu'un élément existant de cette boutique est utilisé. **Sera créé** signifie que l'élément est ajouté pendant l'import.

**Correspondances enregistrées** est la mémoire du module. Il retient quel enregistrement de la source correspond à quel enregistrement de cette boutique. Il évite ainsi les doublons et garde les liens, par exemple une commande reste liée à son client.

| Bouton | Effet |
|---|---|
| **Effacer les correspondances avec les enregistrements existants** | Oublie les correspondances avec les enregistrements qui existaient déjà ici. Les enregistrements créés par des imports précédents et leur annulation ne sont pas touchés. L'import suivant les associe à nouveau. Utilisez-le quand un enregistrement manque ou qu'un import en a ignoré un à tort. |
| **Effacer toutes les correspondances enregistrées** | Oublie toutes les correspondances de cette source, y compris avec les enregistrements créés par des imports précédents. Ces imports ne peuvent plus être annulés et l'import suivant ajoute à nouveau les enregistrements, des doublons sont donc possibles. Utilisez-le seulement pour repartir de zéro. |

Après les deux boutons, la page affiche **Correspondances enregistrées effacées.**

La section **Profils sans permissions** apparaît quand des profils d'employés de cette boutique n'ont aucune permission, par exemple après une annulation précédente. Leurs employés ne peuvent pas ouvrir le back-office. **Copier les permissions depuis la source** copie les permissions des profils correspondants de la source dans ces profils vides. Les profils qui ont déjà des permissions et le profil administrateur ne changent pas. La page indique à combien de profils les permissions ont été copiées.

### 3.10 Boutique cible : Règles

![Règles](https://mypresta.eu/docs/images/docs/mymigration-target-rules.webp)

Les règles modifient des valeurs pendant l'import. Elles s'appliquent à chaque enregistrement juste avant son enregistrement dans cette boutique, dans l'ordre de la liste.

Cliquez sur **Ajouter une règle** et remplissez la ligne :

| Champ | Au départ | Effet |
|---|---|---|
| case à cocher | cochée | La règle s'applique. Décochez-la pour garder la règle sans l'appliquer. |
| **Type de données** | - | Les données que la règle modifie, par exemple les produits ou les clients. |
| **S'applique à** | **Colonne** | **Colonne** modifie un champ de l'enregistrement. **Texte traduit** modifie un texte dans toutes les langues, par exemple le nom d'un produit. |
| **Champ** | vide | Le nom du champ. La liste propose les champs de cette boutique pour le type de données choisi. |
| **Opération** | **Définir sur** | Ce qu'il faut faire de la valeur. |
| **Valeur** | vide | La valeur de l'opération. |

| Opération | Valeur | Effet |
|---|---|---|
| **Définir sur** | **Nouvelle valeur** | Remplace la valeur par celle que vous saisissez. |
| **Remplacer le texte** | **Rechercher**, **Remplacer par** | Remplace un morceau de texte. |
| **Ajouter avant** | **Texte** | Ajoute du texte au début, par exemple un préfixe de référence. |
| **Ajouter après** | **Texte** | Ajoute du texte à la fin. |
| **Multiplier par** | **Facteur, ex. 1.23** | Multiplie un nombre, par exemple un prix. |
| **Arrondir** | **Décimales, ex. 2** | Arrondit un nombre. |
| **Modifier la valeur** | **ancien=nouveau; ancien2=nouveau2** | Remplace les valeurs indiquées par d'autres. |
| **Ignorer l'enregistrement s'il correspond** | **Expression régulière** | N'importe pas un enregistrement dont la valeur correspond. Ces règles regardent les valeurs d'origine. |

Cliquez sur **Enregistrer les règles**. La page affiche **Règles enregistrées.** L'icône corbeille supprime une règle. **Exporter les règles** enregistre les règles dans un fichier et **Importer les règles** lit ce fichier sur une autre boutique. Un fichier sans règles affiche **Ce fichier ne contient aucune règle.** Une simulation montre des exemples de ce que chaque règle modifie.

### 3.11 Boutique cible : Périmètre

L'onglet **Périmètre** décide de ce qui est transféré et lance l'import. Sans connexion, il affiche **Connectez d'abord la boutique source.**

#### 3.11.1 Vérifications avant l'importation

![Vérifications et données à transférer](https://mypresta.eu/docs/images/docs/mymigration-target-scope-data.webp)

**Vérifications avant l'importation** contrôle ce serveur et la source : version de PHP, limite de mémoire, temps d'exécution maximal, cURL, Zip, droits d'écriture des dossiers (img, upload, download et dossier de données du module), espace libre par rapport aux données à transférer, mode strict de la base de données, versions de PrestaShop, version du module sur la source, plugins sur la source et temps de réponse de la source. Une coche verte est correcte, une jaune est un avertissement, une rouge bloque l'import. **Vérifier à nouveau** relance le contrôle. Une vérification en échec bloque l'import. Vous pouvez quand même lancer une simulation.

#### 3.11.2 Données à transférer

| Champ | Au départ | Effet |
|---|---|---|
| **Toute la boutique** | Non | Toutes les données de la boutique. Désactivez-le pour choisir des groupes. |
| **Catalogue** | Non | Produits, catégories, marques, caractéristiques, attributs et images. |
| **Entrepôts** | Non | Stock, entrepôts, emplacements et commandes fournisseurs. |
| **Livraison** | Non | Transporteurs, zones, pays et taxes. |
| **CMS** | Non | Catégories de contenu, pages et leurs images. |
| **Clients** | Non | Comptes, groupes et adresses. |
| **Règles panier et prix** | Non | Bons de réduction, prix spécifiques et remises de groupe. |
| **Personnalisation** | Non | Champs de personnalisation des produits et saisies des clients. |
| **Commandes** | Non | Commandes, statuts, avoirs et retours. |
| **Employés** | Non | Comptes du back-office et profils de permissions. |
| **Multiboutique** | Non | Groupes de boutiques, boutiques et leurs URL. |
| **Paramètres** | Non | Configuration, SEO, contacts, modules et webservice. |
| **Modules** | Non | Données d'autres modules installés sur les deux boutiques : abonnés à la newsletter, avis produits et listes d'envies. |
| **Fonctionnalités non standard** | Non | Données ajoutées par des plugins. Le même plugin doit être sur la boutique source. Le groupe apparaît quand un plugin est activé. |

**Détails** ouvre un groupe pour cocher des types de données individuels. **Types de données sélectionnés :** compte les types cochés. Les langues et les devises sont toujours transférées. Les types dont un autre type choisi a besoin sont ajoutés automatiquement. Les groupes marqués **Inclus** sont requis par **Commandes** : une commande renvoie à son client, ses adresses, ses produits, ses transporteurs et ses champs de personnalisation, ces groupes restent donc verrouillés tant que **Commandes** est activé. Désactivez **Commandes** pour les choisir librement. Si rien n'est coché, le message **Sélectionnez au moins un type de données à transférer.** apparaît.

#### 3.11.3 Paramètres d'un groupe

L'icône d'engrenage à côté d'un groupe ouvre **Paramètres de cette portée**. Ces options changent la façon dont certains types de données sont importés :

| Champ | Au départ | Effet |
|---|---|---|
| **Importer comme inactif** | Non | Les produits, catégories, pages CMS, règles panier, transporteurs et comptes clients et employés sont créés désactivés, pour que vous les vérifiiez avant qu'ils soient visibles ou utilisables. |
| **Mots de passe** | **Conserver les anciens mots de passe** | Clients et employés. **Conserver les anciens mots de passe** garde les empreintes, et les anciens mots de passe fonctionnent si la clé est partagée. **Forcer une réinitialisation du mot de passe** bloque les anciens et chacun doit récupérer son mot de passe. |
| **Lorsque l'e-mail existe déjà ici** | **Signaler une erreur et ne pas le remplacer** | Clients et employés. **L'associer au compte existant** relie le compte de la source au compte de cette boutique. **L'ignorer silencieusement** l'ignore sans erreur. |
| **Consentement à la newsletter et aux offres** | **Conserver le consentement** | **Effacer le consentement** le supprime et les clients doivent donner à nouveau leur accord (RGPD). |
| **Préfixe d'e-mail** | vide | Ajouté devant chaque nouvel e-mail client, par exemple « test- » sur une boutique de test, pour qu'aucune personne réelle ne reçoive de messages. Laissez vide pour garder les e-mails. |
| **Ignorer les adresses supprimées** | Oui | Les adresses supprimées par le client ou la boutique (conservées dans la base uniquement pour les anciennes commandes) ne sont pas importées. |
| **Ignorer les produits sans référence** | Non | Les produits dont la référence est vide ne sont pas importés. |
| **Uniquement l'image de couverture** | Non | Seule l'image de couverture de chaque produit est importée. Plus rapide et plus léger. |
| **Ignorer les prix expirés** | Oui | Les prix spécifiques dont la date de fin est passée ne sont pas importés. |
| **Quantités** | **Importer les quantités** | **Définir toutes les quantités à zéro** crée le stock à zéro. |
| **Rattacher sous l'ID de catégorie** | vide | Les catégories qui, sur la source, sont directement sous Accueil sont placées sous cette catégorie. Laissez vide pour les placer sous Accueil. |
| **Ignorer les règles panier expirées** | Oui | Les règles panier dont la date de fin est passée ne sont pas importées. |
| **Lorsque la référence de commande est déjà prise** | **Signaler une erreur et ignorer la commande** | **L'importer avec une référence modifiée** importe la commande avec une autre référence. |
| **Créer les enregistrements manquants** | Oui | Zones, pays, états et taxes. Désactivé, seuls les enregistrements qui existent déjà ici sont associés. Rien de nouveau n'est créé et la configuration de cette boutique ne change pas. |
| **Ne pas importer les profils SuperAdmin** | Oui | Le profil SuperAdmin de la source est associé au SuperAdmin de cette boutique. Il n'est jamais créé, modifié ni écrasé. |
| **Ne pas importer les employés SuperAdmin** | Oui | Les comptes avec le profil SuperAdmin sur la source sont ignorés, pour qu'aucun administrateur ne soit remplacé ou ajouté par erreur. L'employé qui lance l'import ne change jamais. |
| **Ne jamais écraser ces paramètres** | liste des paramètres protégés | Un nom par ligne, * signifie n'importe quel texte. L'import ne change jamais ces paramètres : serveur de messagerie, e-mail de la boutique, langue, devise et pays par défaut, clés de paiement et API. |

Les options marquées **Protection** protègent les comptes et les paramètres de cette boutique. Quand vous en désactivez une, le module demande **Désactiver cette protection ?** Cliquez sur **Désactiver** seulement si vous connaissez l'effet et avez une sauvegarde.

#### 3.11.4 Fonctionnalités non standard

![Plugins dans l'onglet Périmètre](https://mypresta.eu/docs/images/docs/mymigration-target-scope-plugins.webp)

Cet encadré liste les plugins de cette boutique et leur état sur la boutique source, par exemple **Boutique source : le plugin est installé**, **Boutique source : autre version du plugin** ou **Boutique source : le plugin N'est PAS installé ou n'est pas activé, il n'y a donc rien à importer.** Les boutons fonctionnent comme dans l'onglet **Plugins** (chapitre 3.6). Quand vous activez un plugin que la source n'a pas, le module demande d'abord. Vous pouvez choisir **Activer quand même**, mais rien n'est transféré tant que la boutique source n'a pas le plugin.

#### 3.11.5 Filtres d'exportation

![Filtres d'exportation](https://mypresta.eu/docs/images/docs/mymigration-target-scope-filters.webp)

Les filtres s'appliquent sur la boutique source, seuls les enregistrements correspondants et leurs fichiers sont donc envoyés. Un champ vide ne filtre pas.

| Champ | Au départ | Effet |
|---|---|---|
| **Commandes à partir du** | vide | Seulement les commandes passées ce jour-là ou après. Les avoirs, retours, fils du service client et mouvements de stock des autres commandes sont aussi ignorés. |
| **Commandes jusqu'au** | vide | Seulement les commandes passées ce jour-là ou avant. |
| **Uniquement les produits actifs** | Non | Ignore les produits désactivés avec leurs déclinaisons, images, fichiers et prix. |
| **Produits modifiés depuis le** | vide | Seulement les produits modifiés ce jour-là ou après. |
| **Uniquement les catégories de la boutique source** | aucune | Seuls les produits rattachés aux catégories cochées de la boutique source sont importés, avec leurs images, déclinaisons et prix. Les sous-catégories sont incluses automatiquement. Les commandes et les paniers qui renvoient à des produits ignorés sont importés sans ce lien. Utilisez **Rechercher des catégories**, **Tout déplier**, **Tout replier** et **Effacer**. Laissez vide pour toutes les catégories. |

#### 3.11.6 Options de l'import

![Options de l'import](https://mypresta.eu/docs/images/docs/mymigration-target-scope-options.webp)

L'encadré **Comment fonctionne l'annulation** rappelle ce qu'une annulation peut défaire et ce qu'elle ne peut pas défaire (chapitre 3.12).

| Champ | Au départ | Effet |
|---|---|---|
| **Importer uniquement les éléments manquants** | Non | Ajoute seulement ce qui n'existe pas encore dans cette boutique. Ce qui est déjà là (même référence, nom, e-mail ou numéro de commande) est associé et laissé tel quel, avec ses images, déclinaisons et adresses. Dans ce mode, **Écraser les enregistrements existants** est ignoré. |
| **Créer des redirections 301** | Oui | Les anciennes adresses des produits, catégories, pages CMS, marques et fournisseurs de la boutique source redirigent vers les nouvelles adresses de cette boutique, les moteurs de recherche et les anciens liens continuent donc de fonctionner. Elles sont créées à la fin de l'import et une annulation les supprime. |
| **Sauvegarder d'abord** | Oui | Avant le premier enregistrement, les tables que l'import va toucher sont enregistrées dans un fichier, et une copie de chaque fichier écrasé est mise de côté. Une annulation remet les fichiers en place, et la sauvegarde se télécharge dans **Historique**. Sur une grande boutique, cela ajoute du temps et de l'espace disque. Une sauvegarde complète de toute la boutique reste le plus sûr. |
| **Ignorer les ID qui existent déjà** | Non | Pour chaque élément, l'import vérifie si cette boutique en a déjà un avec le même ID. Si oui, il n'est pas importé et l'élément existant le remplace dans les liens. Utile si vous transférez les données en plusieurs passes et voulez garder la numérotation. |
| **Conserver les ID d'origine** | Non | Garde les ID de la boutique source (produits, clients, commandes, catégories, etc.), par exemple lors du déménagement d'une boutique où la numérotation compte. Fonctionne mieux sur une boutique vide. Si un ID est déjà pris, l'enregistrement reçoit un nouvel ID et l'import le note. Les langues, devises, boutiques, les catégories racine et accueil et les éléments associés gardent les ID de cette boutique. |
| **Écraser les enregistrements existants** | Non | Désactivé : les enregistrements qui existent déjà sont conservés et ignorés. Activé : ils sont remplacés par les données de la source. Une annulation restaure les valeurs précédentes, mais pas les fichiers écrasés. |
| **Taille du lot** | 20 enregistrements | Enregistrements par requête (1-100). Réduisez-la sur un serveur lent. Les images et les fichiers utilisent toujours des lots plus petits. |

**Lancer une simulation** montre ce qui serait créé, associé, ignoré ou en conflit, sans rien changer. **Démarrer l'importation** lance l'import réel et ouvre l'onglet **Import**. Si une vérification a échoué, le message **Certaines vérifications ont échoué. Corrigez-les (voir les vérifications au-dessus des options) ou lancez d'abord une simulation.** apparaît.

### 3.12 Boutique cible : Import

![Import et rapport](https://mypresta.eu/docs/images/docs/mymigration-target-import.webp)

L'onglet **Import** affiche le travail : **Simulation** ou **Import**, le statut, la barre de progression et le **Plan d'import** avec tous les types de données dans l'ordre d'import. **requis par** indique pourquoi un type a été ajouté. Un signe d'avertissement avec un nombre signale des problèmes dans ce type. Cliquez dessus pour les voir.

| Bouton | Effet |
|---|---|
| **Pause** / **Reprendre** | Arrête et poursuit le travail. Si la page se ferme ou si la connexion se perd, le message **La connexion avec le back-office a été perdue. Reprenez l'importation.** apparaît. Rouvrez l'onglet et cliquez sur **Reprendre**. |
| **Annuler** | Ouvre **Annuler cette importation ?** avec les listes **Sera supprimé (créé par cette importation)** et **Sera restauré dans l'état antérieur à l'importation**. Confirmez avec **Annuler**. Une barre de progression montre le travail et se termine par **Annulation terminée**. |
| **Continuer l'annulation** | Apparaît quand une annulation a été interrompue et la poursuit. |
| **Réessayer les enregistrements en échec** | Renvoie seulement les enregistrements terminés en erreur. S'il n'y en a pas, le message **Il n'y a aucun enregistrement échoué à réessayer.** apparaît. |

**Erreurs** liste les problèmes avec le type de données et la raison, par exemple un e-mail qui existe déjà dans cette boutique. **Avis sur les ID** liste les enregistrements qui n'ont pas pu garder leur ID d'origine parce qu'il était pris. Les liens ont été conservés.

Fonctionnement de l'annulation :

- Elle supprime les enregistrements créés par l'import.
- Les enregistrements que l'import a modifiés ou supprimés dans les données existantes (possible avec **Écraser les enregistrements existants**) reviennent à leur état précédent.
- Les enregistrements qui existaient avant et n'ont pas été touchés, ainsi que les données ajoutées après, restent tels quels.
- Un enregistrement dont dépend quelque chose d'extérieur à l'import (par exemple un produit d'une commande reçue après) est conservé et noté.
- L'annulation ne restaure pas les fichiers écrasés (par exemple les images). **Sauvegarder d'abord** les enregistre et **Restaurer la sauvegarde** les remet en place.

À la fin apparaît le rapport : **Rapport de simulation** ou **Rapport d'import**, avec **Durée** et les cases **Enregistrements traités**, **Créés** (**Seraient créés**), **Associés aux existants** (**Seraient associés**), **Mis à jour**, **Ignorés** (**Seraient ignorés**), **Conflits** et **Erreurs**. Chaque groupe a un tableau par type de données.

| Élément | Effet |
|---|---|
| **Lancer l'import réel avec ces paramètres** | Après une simulation, lance l'import réel avec les mêmes données et options. |
| **Redirections (CSV)** | Télécharge la liste des anciennes et nouvelles adresses. |
| **Redirections 301** | Indique combien de redirections sont **Actif** ou **Désactivé**. **Désactiver** et **Activer** changent cela. Les liens .htaccess et nginx téléchargent les redirections sous forme de règles serveur. |
| **Exemples de valeurs modifiées par vos règles** | Montre quelques valeurs avant et après chaque règle. |
| **Vérification** | **Lancer la vérification** compare le nombre d'enregistrements et leurs valeurs avec la source, et cherche les commandes sans client, les images et fichiers manquants et les produits sans catégorie. Le résultat est **Toutes les vérifications ont réussi**, **À vérifier** ou **Problèmes détectés**. **Relancer** la répète. |
| **Nouvel import** | Ouvre **Périmètre** pour l'import suivant. |

### 3.13 Boutique cible : Historique

![Historique](https://mypresta.eu/docs/images/docs/mymigration-target-history.webp)

**Historique des imports** liste chaque import, le plus récent en premier, avec **Date**, **Source**, **Statut**, **Enregistrements**, **Erreurs**, **Durée** et **Actions**. Une simulation est marquée **Simulation**. La liste affiche aussi **ID d'origine conservés** et **Filtres d'exportation utilisés** quand ils ont servi. Sans import, la page affiche **Aucun import pour le moment**.

| Action | Effet |
|---|---|
| **Voir le rapport** | Affiche le rapport de cet import, comme dans l'onglet **Import**. |
| **Annuler** | Annule l'import avec la même liste et la même question que dans l'onglet **Import**. |
| **Sauvegarde** | Télécharge la sauvegarde de cet import (créée avec **Sauvegarder d'abord**). |
| **Restaurer la sauvegarde** | Ouvre **Restaurer la boutique depuis la sauvegarde ?** avec la liste des tables. Ces tables reviennent à leur état d'avant l'import. Tout ce qui y a été ajouté ou modifié ensuite (par exemple de nouvelles commandes ou de nouveaux clients) est perdu, et les enregistrements de cet import sont supprimés. Les fichiers écrasés sont remis en place. Cela ne peut pas être annulé. Cliquez sur **Restaurer**. Le travail se termine par **Restauration terminée**. |
| **Supprimer** | Demande **Supprimer de l'historique ?** L'entrée disparaît et l'import ne peut plus être annulé. Les données importées restent dans la boutique. La page affiche **Supprimé de l'historique.** Un import en cours ne peut pas être supprimé. |

Statuts : **En cours**, **En pause**, **Terminé**, **Échoué**, **Annulation en cours**, **Annulé**.

### 3.14 Mises à jour

![Mises à jour](https://mypresta.eu/docs/images/docs/mymigration-updates.webp)

L'onglet **Mises à jour** demande à MyPresta.eu s'il existe une version plus récente du module. **Notifications automatiques** active ou désactive l'avis de nouvelle version dans le back-office. Cliquez sur **Enregistrer** pour garder votre choix. **Vérifier maintenant** vérifie immédiatement et affiche **Le module est à jour !** ou **Nouvelle version disponible !** La vérification informe seulement de la version. Vous téléchargez et installez vous-même le nouveau paquet.

## 4. Front-office

My Migration n'affiche rien aux clients sur la fiche produit, le panier ou le compte.

Après un import avec **Créer des redirections 301**, un client ou un moteur de recherche qui ouvre une ancienne adresse de la boutique source (produit, catégorie, page CMS, marque ou fournisseur) arrive sur la nouvelle page de cette boutique. Vous pouvez désactiver et réactiver ces redirections pour chaque import dans le rapport.

Si la clé des mots de passe a été partagée et que **Mots de passe** est sur **Conserver les anciens mots de passe**, les clients et les employés se connectent avec leur ancien mot de passe. À la première connexion réussie, la boutique enregistre à nouveau le mot de passe dans son propre format. Avec **Forcer une réinitialisation du mot de passe**, ils doivent le récupérer.

L'**Adresse de lecture** de la boutique source est réservée à la boutique cible. Ouverte dans un navigateur, elle affiche une courte réponse technique :

| Ce que vous voyez | Que faire |
|---|---|
| **L'API de migration est désactivée.** | Activez l'**API de lecture** dans **Connexion** sur la boutique source et cliquez sur **Enregistrer**. |
| **Jeton invalide.** | L'adresse est incomplète ou a été renouvelée. Copiez-la à nouveau sur la boutique source. |
| **La clé de mot de passe n'est pas partagée.** | Activez **Partager la clé de mot de passe** sur la boutique source si les comptes doivent garder leurs mots de passe. |

## 5. Problèmes

**La boutique cible affiche « Collez l'adresse complète avec le jeton, commençant par http:// ou https:// ».**
Le champ d'adresse est vide ou incomplet. Copiez l'**Adresse de lecture** complète avec **Copier** sur la boutique source et collez-la à nouveau.

**Après Connecter apparaît « Impossible de se connecter à la source ».**
Le serveur cible ne joint pas la source. Vérifiez que l'**API de lecture** est activée, que l'adresse est complète et que la source n'est pas bloquée par le mode maintenance, un pare-feu ou une authentification HTTP. En mode maintenance, ajoutez l'IP du serveur cible sur la boutique source. Si les serveurs ne se voient pas du tout, utilisez **Exporter le paquet** et **Ou utiliser un fichier de paquet**.

**La source a un certificat auto-signé ou expiré.**
Désactivez **Vérifier le certificat SSL** sur la boutique cible seulement si vous faites confiance à la connexion.

**« Certaines vérifications ont échoué. Corrigez-les (voir les vérifications au-dessus des options) ou lancez d'abord une simulation. »**
Une vérification rouge dans l'onglet **Périmètre** bloque l'import. Donnez les droits d'écriture aux dossiers indiqués, libérez de l'espace ou demandez cURL à votre hébergeur. Cliquez ensuite sur **Vérifier à nouveau**.

**« L'extension zip est manquante sur ce serveur. Décompressez le paquet et saisissez le dossier. »**
Décompressez le paquet sur votre ordinateur, envoyez le dossier par FTP et indiquez son chemin dans **Chemin sur le serveur**.

**« Ce n'est pas un paquet My Migration (manifest.json est manquant). » ou « Le fichier n'est pas un paquet zip valide. »**
Le fichier ne vient pas de **Exporter le paquet** ou a été abîmé pendant le transfert. Téléchargez-le à nouveau sur la boutique source.

**« Le paquet contient des chemins non sécurisés. »**
Le zip contient des chemins qui sortent du dossier du paquet. Créez un nouveau paquet sur la boutique source.

**L'import s'arrête avec « La connexion avec le back-office a été perdue. Reprenez l'importation. »**
L'onglet a été fermé, l'ordinateur s'est mis en veille ou la session a expiré. Ouvrez **Import** et cliquez sur **Reprendre**.

**Pour les clients apparaît « L'adresse ... existe déjà dans cette boutique. Le compte n'a pas été remplacé. »**
La boutique cible a déjà un compte avec cet e-mail. Dans les paramètres du groupe **Clients**, réglez **Lorsque l'e-mail existe déjà ici** sur **L'associer au compte existant** ou **L'ignorer silencieusement** et importez à nouveau, ou laissez le compte existant tel quel.

**Un import ignore un enregistrement qui devrait être importé, ou un enregistrement manque.**
Le module se souvient encore d'une ancienne correspondance. Ouvrez **Correspondance**, cliquez sur **Effacer les correspondances avec les enregistrements existants** et importez à nouveau.

**Après une annulation, les employés ne peuvent pas ouvrir le back-office.**
Leur profil a perdu ses permissions. Ouvrez **Correspondance** et utilisez **Copier les permissions depuis la source** dans **Profils sans permissions**.

**Des images manquent après l'import.**
Consultez la liste **Erreurs** et le résultat de la **Vérification**, puis cliquez sur **Réessayer les enregistrements en échec**. Régénérez les miniatures dans **Apparence**, **Paramètres des images** si les tailles d'images diffèrent entre les boutiques.

**Les anciens liens affichent une page 404 après l'import.**
Vérifiez dans le rapport que les **Redirections 301** sont **Actif** et que le module est activé. Les redirections n'existent que pour les imports avec **Créer des redirections 301**.

**« Sélectionnez au moins un type de données à transférer. »**
Activez **Toute la boutique** ou un groupe, ou cochez au moins un type de données dans **Détails**.

**« Cette importation ne peut pas être supprimée pendant son exécution. »**
Mettez l'import en pause ou attendez sa fin, puis cliquez sur **Supprimer**.

**Un plugin affiche « Boutique source : le plugin N'est PAS installé ou n'est pas activé, il n'y a donc rien à importer. »**
Installez le même plugin sur la boutique source dans **Plugins**, activez **Transfert activé** et reconnectez-vous dans **Connexion**.

## 6. Pour les développeurs

### 6.1 Vue d'ensemble

Classe principale `Mymigration` dans `mymigration.php`, version `1.4.0`, nom dans la liste **My Migration**, auteur `MyPresta`, onglet `administration`, `ps_versions_compliancy` de `1.7.0.0` à `9.99.99`, `need_instance` 0, `bootstrap` true.

La page de configuration (`getContent`) est générée par `MymigrationAdminBo`. Le rôle est stocké dans `MYMIGRATION_ROLE` (`source` / `target`). La source expose le contrôleur front `api`, protégé par un jeton. La cible le lit avec `MymigrationClient` (cURL, stream en secours) via `MymigrationSourceFactory`, ou lit un dossier de paquet avec `MymigrationPackageSource`. Les tâches (`MymigrationJob`) avancent par étapes que `admin.js` appelle en AJAX sur le contrôleur `AdminMymigration`. `MymigrationImporter` écrit les enregistrements, `MymigrationMap` stocke la correspondance ID source vers ID cible et `MymigrationSchema::write` tient le journal d'annulation.

### 6.2 Fichiers

```
mymigration.php                      classe principale, install, uninstall, hook, renderTemplate()
config.xml                           métadonnées du module
classes/bootstrap.php                chargeur de classes
classes/Admin/MymigrationAdminBo.php onglets du back-office, formulaires, AJAX, textes d'aide
classes/Job/MymigrationJob.php       tâches, étapes, pause, reprise, annulation, restauration
classes/Transfer/MymigrationExporter.php   lit les données sur la source (API et paquet)
classes/Transfer/MymigrationImporter.php   écrit les données sur la cible
classes/Transfer/MymigrationPlanner.php     plan de la simulation
classes/Plan/MymigrationCatalog.php  définition de chaque type de données (table, pk, lang, shop, fichiers)
classes/Plan/MymigrationGraph.php    résolution des dépendances
classes/Plan/MymigrationPreflight.php     vérifications préalables
classes/Plan/MymigrationScopeOptions.php  options par type (mots de passe, inactif, ...)
classes/Map/MymigrationMap.php       correspondance des ID source -> cible
classes/Rules/MymigrationRules.php   règles de transformation
classes/Security/MymigrationToken.php     jeton de l'API et adresse de lecture
classes/Security/MymigrationPasswordBridge.php  vérification des anciennes empreintes
classes/Source/*.php                 source API, source paquet, fabrique
classes/Http/MymigrationClient.php   client HTTP
classes/Util/MymigrationBackup.php   sauvegarde et restauration des tables
classes/Util/MymigrationPackage.php  écriture du paquet d'export
classes/Util/MymigrationRedirects.php     redirections 301
classes/Util/MymigrationVerifier.php      vérification après import
classes/Util/MymigrationFiles.php    copie de fichiers, sauvegarde des fichiers écrasés, protection des dossiers
classes/Util/MymigrationImageSets.php     types d'images et miniatures
classes/Plugin/MymigrationPlugins.php     gestionnaire de plugins et catalogue
classes/Plugin/MymigrationPluginBase.php  classe de base des plugins
controllers/admin/AdminMymigrationController.php  AJAX : étapes, téléversements, téléchargements, plugins
controllers/front/api.php            API de lecture de la boutique source
override/classes/Customer.php, Employee.php   connexion avec les anciennes empreintes
sql/install.sql, sql/uninstall.sql   tables
upgrade/upgrade-1.1.0.php ... 1.4.0  mises à jour
views/templates/admin/*.tpl          onglets et champs
views/js/admin.js, views/css/admin.css    scripts et styles du back-office
lib/UpdatesChecker.php               vérification des mises à jour MyPresta
translations/*.php                   traductions
```

### 6.3 Contrôleurs

- `AdminMymigration` (`AdminMymigrationController`) : onglet caché (`id_parent` -1), nom **My Migration**, créé à l'installation et supprimé à la désinstallation. Traite les actions AJAX des tâches (étape, pause, reprise, vérification, aperçu, étapes d'annulation et de restauration, colonnes, journal d'une étape), le téléversement du paquet par morceaux (`packageChunk`), les actions des plugins (`plugin`, y compris `box`, qui renvoie la liste de plugins actualisée) et les téléchargements (`downloadPackage`, sauvegarde, redirections avec `format` `csv`, `htaccess` ou `nginx`).
- `api` (front, `index.php?fc=module&module=mymigration&controller=api&token=...`) : paramètre `action` = `manifest`, `key`, `urls`, `aggregates`, `bytes`, `counts`, `export` (`entity`, `offset`, `limit`, `ids`), `file` (`type`, `id`, `index`) ; `filters` en JSON. Répond en JSON avec `X-Robots-Tag: noindex`. 403 si `MYMIGRATION_API_ENABLED` vaut 0 ou si `key` est demandé avec `MYMIGRATION_EXPOSE_KEY` à 0, 401 avec un mauvais jeton, 404 pour un type, un fichier ou une action inconnus, 500 avec le message en cas d'exception.
- Les onglets de la configuration se choisissent avec `mm_tab` (`role`, `home`, `api`, `package`, `plugins`, `connect`, `map`, `rules`, `scope`, `run`, `history`, `updates`). `id_job` choisit une tâche, `view` un rapport de l'historique et `recheck=1` relance les vérifications.

### 6.4 Hooks

- `actionDispatcherBefore` : en front, `MymigrationRedirects::handle()` envoie les redirections 301 enregistrées pour le chemin courant. Dans le back-office, il ne fait rien.

Le module n'expose pas de hooks propres. Il n'a pas de méthodes `enable()` ni `disable()`. Les plugins l'étendent avec les méthodes de `MymigrationPluginBase` : `exportItem`, `skip`, `prepareItem`, `importItem`, `afterImport`, `onInstall`, `onUninstall`.

### 6.5 Surcharges

- `Customer::getByEmail()` et `Employee::getByEmail()` : si la vérification normale échoue, `MymigrationPasswordBridge` vérifie le mot de passe avec l'ancienne clé de cookie de la source (`MYMIGRATION_SOURCE_COOKIE_KEY`). Si elle est correcte, l'empreinte est réenregistrée au format de cette boutique. Agit seulement quand le module est activé.

### 6.6 Base de données

| Table | Contenu |
|---|---|
| `mymigration_job` | `id_job`, `status`, `source_key`, `entities`, `maps`, `options`, `stats`, `kind` (`import`, `dry`, `export`), `phase`, `cursor_entity`, `cursor_offset`, `total_units`, `done_units`, `error_count`, champs de verrou, `message`, dates. |
| `mymigration_map` | `source_key`, `entity`, `source_id`, `target_id`, `created` (1 = créé par un import, 0 = associé à un existant), `id_job`, `note`. Unique sur `source_key`, `entity`, `source_id`. |
| `mymigration_undo` | Journal d'annulation : `id_job`, `kind`, `tbl`, `data` (ligne précédente). |
| `mymigration_redirect` | `id_job`, `source_path`, `path_hash` (unique), `target_path`, `code` 301, `active`. |
| `mymigration_log` | `id_job`, `level`, `entity`, `source_id`, `message`, `date_add`. |

La désinstallation supprime les cinq tables. Les colonnes manquantes des anciennes versions sont ajoutées par `ensureSchema()` à l'ouverture de la page de configuration. Les fichiers sont dans `modules/mymigration/var/` (`backups/`, `packages/`, `packages-in/`, `uploads/`, `manifest.json`) et les plugins dans `var/mymigration/plugins/` à la racine de la boutique. Chaque dossier de données reçoit un `index.php` et, là où Apache le lit, un `.htaccess` d'interdiction. La désinstallation supprime seulement `var/manifest.json`.

### 6.7 Clés et traductions

| Clé | Par défaut | Signification |
|---|---|---|
| `MYMIGRATION_ROLE` | non défini | `source` ou `target`. |
| `MYMIGRATION_API_ENABLED` | 0 | API de lecture sur la source. |
| `MYMIGRATION_EXPOSE_KEY` | 0 | Partage de la clé des mots de passe. |
| `MYMIGRATION_TOKEN`, `MYMIGRATION_TOKEN_HASH` | généré à l'installation | Jeton de l'API et son empreinte. |
| `MYMIGRATION_SOURCE_URL` | non défini | Adresse de lecture ou `package:` avec le chemin du dossier. |
| `MYMIGRATION_SOURCE_COOKIE_KEY` | non défini | Clé des mots de passe lue sur la source. |
| `MYMIGRATION_SSL_VERIFY` | 1 si absent | Vérifier le certificat SSL. |
| `MYMIGRATION_BATCH` | 20 | Taille du lot. |
| `MYMIGRATION_OVERWRITE` | 0 | Écraser les enregistrements existants. |
| `MYMIGRATION_MAPS` | non défini | Correspondance enregistrée (JSON). |
| `MYMIGRATION_RULES` | non défini | Règles de transformation (JSON). Non supprimée à la désinstallation. |
| `MYMIGRATION_PREFLIGHT` | non défini | Cache des vérifications. Non supprimée à la désinstallation. |
| `MYMIGRATION_REDIRECTS` | non défini | État des redirections. |
| `MYMIGRATION_PLUGINS`, `MYMIGRATION_PLUGIN_FEED` | non défini | Paramètres des plugins et cache du catalogue (12 heures). |
| `MYMIGRATION_GUARD` | non défini | Version du module pour laquelle les dossiers ont été protégés. |
| `mypresta_updates` | 1 | Avis de mise à jour. Non supprimée à la désinstallation. |

Changer de rôle efface `MYMIGRATION_SOURCE_URL`, `MYMIGRATION_SOURCE_COOKIE_KEY`, `MYMIGRATION_MAPS` et `var/manifest.json`.

Les traductions sont dans `translations/{iso}.php` (cs, de, en, es, fr, it, nl, pl, pt, ro, sk, sv). Pour ajouter une langue, créez `translations/{iso}.php` ou traduisez le module dans **International**, **Traductions**. Les descriptions des champs sont dans `MymigrationAdminBo` (`desc` du HelperForm, `helpDoc()`, `sectionBrief()`, `clientStrings()`) et dans `MymigrationScopeOptions::definitions()`. Les noms et descriptions des plugins viennent du plugin lui-même et du catalogue.

### 6.8 Extension

Le front n'a pas de gabarits, le thème n'a donc rien à surcharger. Les nouveaux types de données s'ajoutent avec des plugins : un dossier avec `plugin.json` (périmètres avec `name`, `table`, `pk`, `requires`, `recommends`, `link`, `fk`, `lang`, `shop`, `files` et paramètres) et une classe `MymigrationPlugin_<slug>` qui étend `MymigrationPluginBase`. Il s'installe sur les deux boutiques depuis un zip ou depuis le catalogue. Les gabarits du back-office sont générés par chemin de fichier avec `renderTemplate()`, ce qui fonctionne sur toutes les versions de PrestaShop depuis la 1.7.0.

## 7. Aide

Page du module : [https://mypresta.eu/contact.html](https://mypresta.eu/contact.html)

Pour écrire au sujet de ce module, connectez-vous à votre compte client sur [mypresta.eu](https://mypresta.eu), ouvrez le formulaire de contact et choisissez le sujet **Support for paid modules**. Avec ce sujet, le formulaire indique que la connexion est obligatoire. Une fois connecté, choisissez ce module dans votre historique d'achats.
