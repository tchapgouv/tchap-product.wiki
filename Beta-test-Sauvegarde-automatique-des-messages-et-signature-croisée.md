
> Ces deux fonctionnalités visent à réduire les irritants sur la perte des clefs de chiffrement. Grâce à la sauvegarde automatique des messages vous pourrez retrouver vos messages sur un nouvel appareil mobile ou ordinateur même si vous n'avez plus votre ancien appareil.

# Objectifs du test

### La signature croisée

Précédemment, lorsqu’un nouvel appareil était introduit par un utilisateur, chacun de ses appareils existants allait demander une authentification (via emoji) avec ce nouvel appareil.

La signature croisée permet d’authentifier ce nouvel appareil avec un seul appareil ayant déjà activé la signature croisée. Ce nouvel appareil est alors accepté par tous les autres appareils avec signature croisée de l’utilisateur.

Une fois mise en place, la signature croisée ne peut pas être supprimée.

### **Sauvegarde automatique des messages**

La sauvegarde automatique des messages est une zone de stockage sur le serveur qui conserve les clefs de chiffrement des messages.

Cette sauvegarde est protégée par un [code de récupération](https://github.com/tchapgouv/tchap-product/wiki/Le-code-de-r%C3%A9cup%C3%A9ration) qui doit être sauvegardé par l’utilisateur à l’activation de la sauvegarde automatique des messages. Ce code ne pourra pas être fourni ultérieurement par la plateforme Tchap. Seul l’utilisateur est en mesure de le fournir. Il faut donc faire particulièrement attention à bien sauvegarder ce code lors de l’activation initiale de la sauvegarde automatique des messages.

Si l’utilisateur a perdu tous ses appareils, il pourra utiliser ce [code de récupération](https://github.com/tchapgouv/tchap-product/wiki/Le-code-de-r%C3%A9cup%C3%A9ration) pour restaurer ces messages sur un nouvel appareil.

### Objectif de ce test

L’objectif de ce test est de vérifier la bonne migration des clients de messagerie Tchap depuis une version sans signature croisée ni sauvegarde automatique des messages vers la nouvelle version gérant ces nouvelles fonctionnalités. Le but est d’avoir, après mise à jour des clients, une messagerie fonctionnelle pour l’utilisateur et de vérifier que les nouvelles fonctionnalités sont activées.

# Recommandation avant de tester : sauvegarde des clés Tchap

Afin d’éviter toute perte de vos messages lors de cette phase de beta-test, il est impératif que vous commenciez par faire une sauvegarde de vos clefs Tchap pour pouvoir les refournir à votre client Tchap au besoin.

# Test sur la beta Android 2.7.1

Rappel pour accéder à la beta Android 

- Sur la fiche Tchap dans le Google Play Store, aller dans “rejoindre la beta”
- Installez Tchap v2.7.1 sur votre appareil.
- Vérifiez la version de votre application en vous rendant dans le menu “Paramètres” en haut à gauche de l’écran puis en scrollant vers la partie “Aide et à propos”.


<img width="50%" alt="" src="https://user-images.githubusercontent.com/18608158/221583679-46785b46-5867-40be-9d8c-533dd4b579f3.jpg">

La gestion de la signature croisée et de la sauvegarde automatique des messages se trouve dans la rubrique “Paramètres/Sécurité et vie privée”. L'option de sauvegarde automatique des messages n'est pas visible tant que la signature croisée n'est pas activée.


<img width="50%" alt="" src="https://user-images.githubusercontent.com/18608158/221583306-2d5007b3-b040-418c-8d39-174253bfbc1f.jpg">

L’option de sauvegarde automatique des messages n’est pas présente tant que la signature croisée n’est pas activée.

### Activation de la signature croisée

Tapez sur “Signature croisée” pour démarrer l’activation de la signature croisée. Le mot de passe de votre compte vous sera généralement demandé.

L’option de sauvegarde automatique des messages devient alors visible.


<img width="50%" alt="" src="https://user-images.githubusercontent.com/18608158/221583766-12ce9f1d-26d0-40e2-9ebc-e91dd57350cf.jpg">

### Activation de la sauvegarde automatique des messages

C’est à ce moment que la clef de sécurité vous sera présentée. Vous devez la sauvegarder de votre côté de manière sécurisée.

# Test sur la beta iOS 2.3.0

Pour pouvoir installer la version TestFlight de Tchap, il est nécessaire d’installer d’abord l’application Apple TestFlight : [https://apps.apple.com/us/app/testflight/id899247664](https://apps.apple.com/us/app/testflight/id899247664)

L’accès à la version beta se fait via TestFlight avec le lien suivant : [https://testflight.apple.com/join/1kphRbLz](https://testflight.apple.com/join/1kphRbLz)

- Installez Tchap v2.3.0 sur votre appareil.
- Vérifiez la version de votre application en vous rendant dans le menu “Paramètres utilisateur” en haut à gauche de l’écran puis en scrollant vers la partie “À propos”.


<img width="50%" alt="" src="https://user-images.githubusercontent.com/18608158/221583838-479e9f3b-0eef-43a1-9666-cd03fe975a3d.png">

La gestion de la signature croisée et de la sauvegarde automatique des messages se trouve dans la rubrique “Paramètres utilisateur/Sécurité”.

Initialement, la signature croisée et la sauvegarde automatique des messages ne sont pas activées. Elles sont donc configurables.


<img width="50%" alt="" src="https://user-images.githubusercontent.com/18608158/221583881-67e36af5-dcec-4dc5-bba7-50230683f927.png">

### Activation de la signature croisée

Le mot de passe de votre compte vous sera généralement demandé.

### Activation de la sauvegarde automatique des messages

C’est à ce moment que le code de récupération vous sera présenté. Vous devez le sauvegarder de votre côté de manière sécurisée.

# Test sur la beta Web 4.2.0

Accès à la beta : 

- Rendez-vous sur [https://www.tchap.gouv.fr/join-beta](https://www.tchap.gouv.fr/join-beta)
- Vérifier la version en cliquant sur votre nom en haut à gauche, “Tous les paramètres” puis “Aide et à propos” puis dans la section “Versions”

<img width="50%" alt="" src="https://user-images.githubusercontent.com/18608158/221583937-a93beea0-d97b-4c80-b33e-4aed77090905.png">

- La version pour le test est 4.2.0

### Pour activer la sauvegarde automatique des messages et la signature croisée sur web

Note :

- Vous avez besoin de votre mot de passe pour initialiser la sauvegarde automatique des messages et la signature croisée.
- La sauvegarde automatique des messages et la signature croisée s'activent en même temps.
- Vous allez devoir revérifier tous vos appareils (une seule vérification par appareil)

2 solutions :

- Soit vous passez par la popup qui vous le demande et vous suivez la procédure

<img width="454" alt="Capture d’écran 2023-03-23 à 18 02 10" src="https://user-images.githubusercontent.com/6305268/227279940-6dbb6f66-abd2-418d-a824-86e13193ba8f.png">


- Soit dans les paramètres dans la section “Sécurité et vie privée”

<img width="862" alt="Capture d’écran 2023-03-23 à 18 02 34" src="https://user-images.githubusercontent.com/6305268/227280022-701f01c4-f4a9-43fc-9572-b80f5163866c.png">

Lorsque vous avez configuré la sauvegarde automatique, les parametres de sécurité doivent être similaire à ceux-ci : 
![Capture d’écran 2023-03-23 à 18 14 26 copie](https://user-images.githubusercontent.com/4077729/227470997-21dfaed0-94c4-4174-b96b-5e1dbc97a39b.png)


