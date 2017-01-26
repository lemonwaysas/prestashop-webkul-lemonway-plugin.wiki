La documentation a pour but d'expliquer le fonctionnement du module.  
Les informations relative à Prestashop se basent sur les versions 1.6 et supérieure.

**Ce module n'est compatible qu'avec la version 2.0.2 de Webkul Marketplace.**

## Fonctionnement du module

Cet module adapte la méthode de paiement Lemon Way au système de marketplace.  

Les wallets de vos marchands peuvent être créés automatiquement ou manuellement.
```
Note: La méthode manuelle n'est pas encore implémentée dans l'interface d'administration.
Les vendeurs peuvent toujours créer leur wallet depuis leur compte.
```  
 
Les transferts des sommes dues au marchands se font automatiquement ou manuellement.  
```
Note: La méthode manuelle n'est pas encore implémentée.
Le module Marketplace Webkul ne présente pas d'interface pour le paiement manuel des vendeurs.
```
Les commissions et le partage des taxes configurés dans le module marketplace sont directement prises en compte.  

Depuis leur interface, vos marchands peuvent **créer leur wallet**, **enregistrer plusieurs RIB**, **envoyer des documents** et **effectuer des virements bancaires** vers leurs comptes en banques.


## Installation du module

Le module n'est pas encore disponible sur la place de marché des addons Prestashop.  
Vous devez installer l'archive fournie par Lemonway depuis votre interface d'administration Prestashop.

Ce module ne marche qu'avec [le module e-commerce LemonWay](https://github.com/lemonwaysas/prestashop-lemonway-plugin) et le module Marketplace de Webkul (disponible sur la place de marché des addons Prestashop). Donc il faut les installer avant.

Pour cela, aller sur le menu `Module` puis en haut à droite cliquez sur `Ajouter un nouveau module`.  
Un champs vous invitant à uploader l'archive doit apparaitre. Cliquez dessus et sélectionnez l'archi fournie (.zip) puis cliquez sur `Charger le module`.

Une fois cela effectué, rechercher le module *Lemonway Marketplace* dans la barre de recherche.  
Vous pouvez également le trouver dans la section **Paiement**.

Dés que vous l'avez trouvé, cliquez sur **installer**.  
Une fois installé, vous devez cliquer sur le bouton **Configurer**.

Les options de configurations sont décrites dans la section suivante. 

## Configuration

### Configuration Marketplace

Ce sont les informations déterminent le comportement du module.

| Nom | Description |   
| -------- | -------- |  
|Auto commission |Commission prélevé lors dun'virement bancaire de vos marchands. La valeur de l'auto-commision est déterminée avec Lemonway. Si vous ne l'utilisez pas, veuillez remplir le champs "montant de la commission".|    
|Montant de la commission|Montant de la commission à prélever lors d'un virement bancaire de vos marchands. La valeur n'est pas prise en compte si l'auto commission est activée.|
|Création automatique de wallet|Les wallets sont créés automatiquement lors de la validation d'un vendeur. Laissez là activé car la création manuelle n'est disponible que depuis le compte du marchand pour l'instant|
|Dispatch automatique des sommes dues aux marchands.|Permet de transférer directement les montants dus aux marchands. Calculé selon votre configuration du module Marketplace. Laissez là activé car le transfert manuel n'est pas disponible pour l'instant|  

### Transactions wallets vendeurs

Vous pouvez consulter tous les transferts inter-wallet (marketplace => marchands) dans l'interface d'aministration.  
Pour cela allez dans: `Lemonway => Transactions wallets vendeurs`.

Actuellement,seule la consultation est possible. Très prochainement il sera possible de transférer manuellement un paiement en attente pour un marchand.

### Interface marchand

Une interface Lemonway est accessible à vos marchands depuis le menu vendeur du module marketplace webkul. On y accède en cliquant sur l'élément de menu `Lemonway Paiement` depuis le menu marketplace.

Elle les informe sur leur wallet et elle leur permet plusieurs actions.

#### Informations wallet
```
* Id Ext.
* Nom du Titulaire
* Email
* Solde
* Statut
```

#### Envoi de document
```
Le marchand peut envoyer plusieurs type de document afin d'alimenter son KYC
```

#### Enregistrement d'IBAN
```
Le marchand peut enregistrement les IBAN des comptes bancaires vers lesquels il souhaite effectuer ses virements bancaires.
Actuellement, le nombre d'enregistrement n'est pas limité et il n'est pas possible de supprimer un IBAN.  Ces deux actions seront possible très prochainement.
```

#### Virement bancaire.
```
Le marchands peut consulter ses 10 derniers virements et en effectuer autant qu'il le souhaite.  
Pour cela, il clique sur le bouton **Nouveau virement** puis sélectionne son compte bancaire créditeur et la somme qu'il souhaite transférer.
```

## Divers
```
Actuellement, le wallet SC (principal) n'est pas alimenté automatiquement depuis le wallet temporaire. 
Il vous faut donc le créditer manuellement.
```
