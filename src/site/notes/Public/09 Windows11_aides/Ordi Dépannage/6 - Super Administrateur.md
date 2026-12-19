---
{"dg-publish":true,"permalink":"/public/09-windows11-aides/ordi-depannage/6-super-administrateur/","dg-note-properties":{}}
---

Refus le fournisseur etc
2 octobre 2026

Ce message d'erreur (généralement *"Le fournisseur de compte ne prend pas en charge la modification du mot de passe"* ou *"L'accès est refusé"*) apparaît parce que Windows 10 bloque l'accès aux comptes Microsoft cloud via cette commande, même en étant Administrateur.
Puisque Windows refuse de modifier ce compte à cause du lien avec l'adresse e-mail, nous allons contourner le problème. La solution la plus efficace consiste à **activer le compte "Administrateur" caché de Windows 10** (le compte "Super-Admin"), qui possède des droits supérieurs à votre compte de secours.
Voici comment faire :

Étape 1 : Activer le Super-Administrateur
1. Ouvrez à nouveau l'**Invite de commandes (en tant qu'administrateur)** comme vous l'avez fait juste avant.
2. Tapez la commande suivante et validez avec **Entrée** :
3. cmd
```
net user Administrateur /active:yes
```
1. Utilisez le code avec précaution.
2. 
3. *(Si votre Windows est en anglais, tapez `net user Administrator /active:yes`)*.
4. Fermez la fenêtre noire et déconnectez-vous de votre session (ou redémarrez).

Étape 2 : Utiliser la commande magique pour forcer le menu
1. Sur l'écran de verrouillage, vous allez voir un nouveau compte nommé **Administrateur**. Cliquez dessus pour entrer (il n'a aucun mot de passe).
2. Une fois sur ce bureau, appuyez simultanément sur les touches **Windows + R** pour ouvrir la boîte *Exécuter*.
3. Tapez exactement cette commande secrète et appuyez sur **Entrée** :
4. text
```
control userpasswords2
```
1. Utilisez le code avec précaution.
2. 
3. Une fenêtre s'ouvre. Cliquez sur votre **ancienne session bloquée** dans la liste.
4. Cliquez sur le bouton **Réinitialiser le mot de passe** tout en bas.
5. **Laissez les deux cases vides** et cliquez sur **OK**.

Étape 3 : Si le bouton est grisé (Option de secours ultime)
Si Windows refuse encore à cause de l'e-mail, n'insistez pas avec le mot de passe. Puisque vous avez accès à l'ordinateur grâce au compte Administrateur, nous allons simplement **transférer votre ancienne session sur un compte tout neuf et propre** :
1. Restez sur ce compte Administrateur.
2. Allez dans les fichiers de votre ancienne session (`C:\Utilisateurs\NomDeVotreAncienCompte`).
3. Sélectionnez tous les dossiers à l'intérieur (*Bureau, Documents, Images, Téléchargements, Musique, Vidéos*).
4. Faites un **clic droit -> Copier**.
5. Allez dans le dossier de votre nouveau compte de secours (`C:\Utilisateurs\Depannage`), faites un **clic droit -> Coller**.
Vous aurez ainsi instantanément récupéré l'intégralité de votre bureau, de vos fichiers et de vos documents sur un compte qui fonctionne parfaitement et qui n'a pas de mot de passe.

Dites-moi si la commande `control userpasswords2` a fonctionné pour **effacer le mot de passe**, ou si vous préférez que l'on configure le compte **"Depannage"** pour qu'il devienne votre **session principale définitive** (en changeant son nom par votre prénom) ?


---
**Parents :** [[Public/09 Windows11_aides/Ordi Dépannage/0 - Ordi Dépannage\|0 - Ordi Dépannage]]
