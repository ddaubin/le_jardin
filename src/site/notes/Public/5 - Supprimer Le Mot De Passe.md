---
{"dg-publish":true,"permalink":"/public/5-supprimer-le-mot-de-passe/","dg-note-properties":{}}
---



Oui, puisque vous êtes connecté sur votre compte administrateur de secours, ==vous pouvez **supprimer la demande de mot de passe** de l'autre compte, mais la méthode dépend de ce que vous souhaitez faire de ce compte bloqué== :

Méthode 1 : Convertir le compte bloqué en "Compte Local" pour retirer le mot de passe
Si vous voulez continuer à utiliser votre ancienne session mais sans aucun mot de passe, le plus simple est de détacher l'adresse e-mail Microsoft pour la transformer en compte classique.
1. Restez sur votre session de secours actuelle.
2. Appuyez sur les touches **Windows + R**, tapez `netplwiz` et appuyez sur **Entrée**.
3. Dans la liste, cliquez sur le **nom de votre ancien compte** bloqué.
4. Cliquez sur le bouton **Propriétés**.
5. Dans la case "Nom d'utilisateur", si vous voyez une adresse e-mail, effacez-la et écrivez à la place un nom simple (par exemple juste votre prénom). Cliquez sur **Appliquer** puis **OK**.
6. De retour sur la fenêtre principale, cliquez à nouveau sur votre ancien compte et cliquez sur le bouton **Réinitialiser le mot de passe** (ou *Modifier le mot de passe*).
7. **Laissez les deux cases totalement vides** et validez.
Désormais, au redémarrage, vous pourrez cliquer sur votre ancienne session et entrer directement sans mot de passe.

---

Méthode 2 : Supprimer définitivement l'ancien compte (Si vous avez déjà sauvé les fichiers)
Si vous avez copié tous vos documents importants (Photos, Documents, Bureau) de l'ancien compte vers votre nouvelle session ou sur une clé USB, vous pouvez simplement supprimer l'ancien compte pour de bon :
1. Ouvrez les **Paramètres** de Windows (touches `Windows + I`).
2. Allez dans **Comptes** > **Famille et autres utilisateurs** (ou *Autres utilisateurs*).
3. Cliquez sur le nom de votre ancien compte bloqué.
4. Cliquez sur le bouton **Supprimer**.
5. Validez en cliquant sur **Supprimer le compte et les données**.

Dites-moi :
* Souhaitez-vous **garder et réutiliser** cette ancienne session (Méthode 1), ou préférez-vous faire place nette et **tout supprimer** (Méthode 2) ?
* Rencontrez-vous un **bouton grisé** ou inaccessible dans la fenêtre `netplwiz` ?

Je n ai pas accès a la modification du mail
2 octobre 2026

C'est tout à fait normal : ==comme ce compte est lié à un e-mail Microsoft en ligne, Windows **verrouille et grise** les cases de modification dans== `netplwiz`. Un administrateur local ne peut pas modifier directement l'adresse e-mail ou le mot de passe cloud d'une autre personne par cette interface. \[[1](https://learn.microsoft.com/fr-fr/answers/questions/3727948/impossible-de-supprimer-le-mot-de-passe-au-d-marra), [2](https://www.askwoody.com/forums/topic/netplwiz-not-working/)\]
Puisque vous êtes déjà connecté sur votre session de secours (**Depannage**), la solution consiste à détacher l'ancien compte de sa sécurité Microsoft en utilisant un outil système plus puissant.
Voici la manipulation exacte pour supprimer le mot de passe de cet autre compte :

Étape 1 : Passer par la gestion de l'ordinateur
1. Faites un clic droit sur le bouton **Démarrer** de Windows (en bas à gauche) et sélectionnez **Gestion de l'ordinateur**.
2. Dans la colonne de gauche, double-cliquez sur **Utilisateurs et groupes locaux**, puis cliquez sur le dossier **Utilisateurs**.
3. Dans la liste au centre, vous allez voir le nom système de votre ancienne session (souvent les 5 premières lettres de l'adresse e-mail).
4. Faites un **clic droit sur ce compte**, puis sélectionnez **Définir le mot de passe...**
5. Un message d'avertissement s'affiche, cliquez sur le bouton **Procéder**.
6. **Laissez les deux cases totalement vides** (Ne tapez rien) et cliquez sur **OK**. Un message va confirmer que le mot de passe a été modifié. \[[1](https://www.askwoody.com/forums/topic/netplwiz-not-working/)\]

Étape 2 : Activer la connexion automatique (Sans mot de passe)
Maintenant que le mot de passe de cette session est "vide", vous devez forcer Windows à l'ouvrir directement :
1. Appuyez sur **Windows + R**, tapez `netplwiz` et validez.
2. Cochez la case tout en haut : *"Les utilisateurs doivent entrer un nom d'utilisateur et un mot de passe..."* s'il y en a une.
3. Cliquez sur le nom de votre **ancienne session**, puis **décochez** cette même case.
4. Cliquez sur **Appliquer**.
5. Une fenêtre surgit : dans la case "Nom d'utilisateur", écrivez le nom exact de votre ancienne session (pas l'e-mail, mais le nom affiché dans l'étape 1). **Laissez les cases Mot de passe vides**.
6. Cliquez sur **OK**, puis sur **OK** pour fermer `netplwiz`. \[[1](https://learn.microsoft.com/fr-fr/answers/questions/4246719/2-compte-apr-s-modification-du-nom-du-pc), [2](https://www.tutos-informatique.com/desactiver-mot-de-passe-windows11/), [3](https://learn.microsoft.com/en-us/answers/questions/4137652/cant-disable-log-in-password), [4](https://learn.microsoft.com/en-us/answers/questions/3163412/password), [5](https://www.youtube.com/watch?v=WBpN9tFCS-8)\]

Étape 3 : Tester le démarrage
Redémarrez votre ordinateur. Windows devrait désormais charger directement votre ancienne session sans vous bloquer sur l'écran d'accueil !

Dites-moi si le dossier **"Utilisateurs et groupes locaux"** était bien visible à l'étape 1. *(Note : si vous utilisez une version "Famille" de Windows, cet outil peut être masqué. Si c'est le cas, je vous donnerai une commande alternative pour forcer le nettoyage du compte).*


Je suis sur Windows 10
2 octobre 2026

Puisque vous êtes sur **Windows 10**, nous allons pouvoir régler ce problème définitivement, même si vous possédez la version *Famille* (qui bloque parfois l'accès aux menus graphiques de gestion).
Puisque les cases sont grisées dans les menus classiques, nous allons utiliser l'**Invite de commandes en mode administrateur** pour forcer la suppression du mot de passe de l'autre compte.
Voici la manipulation exacte à faire depuis votre session de secours actuelle :

Étape 1 : Ouvrir la fenêtre de commandes en Administrateur
1. Dans la barre de recherche Windows 10 (en bas à gauche, à côté du bouton Démarrer), tapez : `cmd`.
2. Dans les résultats, faites un **clic droit** sur **Invite de commandes** et sélectionnez **Exécuter en tant qu'administrateur**.
3. Cliquez sur **Oui** si une fenêtre vous demande de confirmer.

Étape 2 : Trouver le nom système exact du compte
1. Dans la fenêtre noire qui vient de s'ouvrir, tapez la commande suivante et appuyez sur **Entrée** :
2. cmd
```
net user
```
1. Utilisez le code avec précaution.
2. 
3. Regardez la liste des noms qui s'affiche (en dehors de *Administrateur*, *Invité* et *Depannage*). Repérez le **nom exact** de votre ancienne session bloquée (par exemple : *Jean*, *Famille*, ou les 5 premières lettres de votre ancien e-mail).

Étape 3 : Supprimer le mot de passe
1. Tapez la commande suivante en remplaçant `NomDuCompte` par le nom exact que vous venez de trouver à l'étape précédente :
2. cmd
```
net user "NomDuCompte" *
```
1. Utilisez le code avec précaution.
2. 
3. *(Pensez à bien mettre les guillemets si le nom contient un espace)*.
4. Appuyez sur **Entrée**.
5. La fenêtre noire va afficher : `"Entrez un mot de passe pour l'utilisateur :"`. **Ne tapez rien du tout** et appuyez immédiatement sur **Entrée**.
6. Elle affiche ensuite : `"Retapez le mot de passe pour confirmer :"`. **Ne tapez rien non plus** et appuyez à nouveau sur **Entrée**.
7. Le message suivant doit apparaître : *"La commande s'est terminée correctement."*

Étape 4 : Tester la connexion
Le mot de passe de votre ancienne session est maintenant totalement effacé.
1. Redémarrez le PC.
2. Sur l'écran de verrouillage Windows 10, cliquez sur votre **ancienne session** (en bas à gauche).
3. Cliquez simplement sur le bouton **Se connecter** (sans rien écrire dans la case) : Windows va charger votre bureau d'origine avec toutes vos icônes et logiciels !

Une fois que vous aurez retrouvé l'accès à votre compte d'origine, dites-moi :
* Souhaitez-vous que l'on **supprime le compte de secours "Depannage"** pour que le PC démarre tout seul ?
* Préférez-vous que l'on remette le fichier d'origine de l'accessibilité (`utilman.exe`) pour laisser le PC propre ?



---
**Parents :** [[Ordi Dépannage]]
