
## Fonctionnalités

### Gestion de compte
L'utilisateur devra créer un compte pour pouvoir utiliser l'application. Chaque compte possède :
- Un nom d'utilisateur 
- un mot de passe
- une master key

Le mot de passe est envoyé au serveur pour authentifier l'utilisateur et la masterkey est utilisée en local pour le chiffrement (et déchiffrement des données)

Chaque attribut du compte est choisi à la création du compte et peut être modifié ultérieurement.
L'utilisateur peut gérer ses différentes "credentials" et supprimer son compte s'il n'en a plus besoin.

### Login
Pour se connecter, l'utilisateur aura besoin d'un nom d'utilisateur et d'un mot de passe. Le mot de passe n'est pas la "master key".

### Gestion des coffres forts sécurisés
Un coffre fort est un conteneur pouvant regrouper des "credentials" ou des dossiers. Toutes les données stockées dans les credentials seront chiffrées sur le client avant d'être enregistrées dans la base de données.
Un coffre fort peut être modifié (renommage, changement de clé de chiffrement) ou supprimé. On peut également y ajouter des dossiers et des credentials.

### Gestion de dossiers dans les coffres forts
Les coffres forts peuvent contenir des "credentials" voire d'autres dossiers et même les deux en même temps.

### Gestion des credentials
Les "credentials" contiennent toutes les données permettant de se connecter à un service (nom d'utilisateur, mot de passe, email, code de carte de crédit, etc...). Celles-ci peuvent être rangées dans des dossiers ou à la racine d'un coffre fort.
Elles peuvent être modifiées ou supprimées.

### Partage de coffre fort à d'autres utilisateurs
Un utilisateur pourra partager un coffre fort avec d'autres utilisateur possédant également un compte. Cela peut se faire avec un lien d'invitation et un mot de passe.

### Chiffrement des données côté client
Le contenu d'un coffre fort sera chiffré par une clé du côté client.  Chaque coffre fort aura une clé qui sera chiffrée par la "master key" de l'utilisateur(côté client) et qui sera stockée dans la base de données. Ainsi, l'utilisateur ne devra connaître que sa "master key" pour pouvoir accéder à ces différents coffres forts.

### Génération de mot de passe aléatoire
Lorsqu'il enregistre de nouvelles "credentials", l'utilisateur peut générer un mot de passe aléatoire sûre et peut paramétrer la longueur du mot de passe ainsi que les caractères utilisables.

### Interface
![](https://i.imgur.com/NEER2eN.png)

![](https://i.imgur.com/b6tizi5.png)
