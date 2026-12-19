---
{"dg-publish":true,"permalink":"/public/09-windows11-aides/ordi-depannage/3-creer-administrateur/","dg-note-properties":{}}
---

Supprimer avant de rentrer dans Windows
2 octobre 2026
Si vous êtes **bloqué sur l'écran de verrouillage** et que vous ne pouvez pas entrer dans Windows parce que vous avez perdu votre mot de passe, vous devez utiliser le CD d'installation de Windows sur lequel vous venez de forcer le démarrage.
Voici la méthode technique appelée "l'astuce des touches d'accessibilité" qui permet de supprimer ou modifier le mot de passe **sans perdre vos fichiers** : \[[1](https://www.youtube.com/watch?v=ooB3EFZuFBg), [2](https://www.youtube.com/watch?v=_nO9GG41xmw)\]
Étape 1 : Ouvrir l'invite de commandes depuis le CD
1. Démarrez votre PC ASUS sur le CD de Windows (comme vu précédemment).
2. Sur le premier écran (choix de la langue), n'appuyez pas sur Installer. Appuyez simultanément sur les touches **Maj + F10** (ou **Shift + F10**) de votre clavier.
3. Une fenêtre noire (Invite de commandes) va s'ouvrir. \[[1](https://www.youtube.com/watch?v=_nO9GG41xmw)\]
Étape 2 : Remplacer l'outil d'accessibilité (La ruse)
Vous devez localiser votre disque dur principal (généralement `C:` ou `D:` dans cet environnement de secours).
1. Tapez `C:` et appuyez sur **Entrée**, puis tapez `dir` et appuyez sur **Entrée**. Si vous voyez un dossier nommé *Windows*, vous êtes sur le bon disque. Sinon, essayez avec `D:`, puis `dir`.
2. Une fois sur le bon disque (appelons-le `C:`), tapez les commandes suivantes l'une après l'autre en appuyant sur **Entrée** à chaque ligne :
3. cmd
```
cd windows\system32
ren utilman.exe utilman.exe.bak
copy cmd.exe utilman.exe
```
1. Utilisez le code avec précaution.
2. 
3. Fermez la fenêtre noire, quittez l'installation et **redémarrez le PC normalement** (en débranchant ou éjectant le CD). \[[1](https://www.youtube.com/watch?v=ooB3EFZuFBg)\]
Étape 3 : Supprimer le mot de passe sur l'écran de connexion
4. Vous êtes de retour sur votre écran de verrouillage Windows habituel.
5. En bas à droite de l'écran, cliquez sur l'icône **Accessibilité** (le petit bonhomme ou l'icône de compteur).
6. Grâce à la ruse de l'étape 2, une fenêtre noire s'ouvre à la place du menu classique.
7. Pour voir le nom exact de votre compte, tapez : `net user` et appuyez sur **Entrée**.
8. Pour effacer le mot de passe de votre compte, tapez la commande suivante (remplacez *VotreNom* par le nom exact de votre session trouvé juste avant) :
9. cmd
```
net user "VotreNom" ""
```
1. Utilisez le code avec précaution.
2. 
3. *(Les deux guillemets à la fin signifient "mot de passe vide")*.
4. Fermez la fenêtre noire. Cliquez sur votre session et appuyez sur **Entrée** : vous entrez dans Windows sans aucun mot de passe ! \[[1](https://www.youtube.com/watch?v=ooB3EFZuFBg)\]

Une fois dans Windows, il est fortement conseillé de refaire la manipulation inverse sur le CD pour remettre le fichier `utilman.exe` d'origine pour des raisons de sécurité. \[[1](https://www.youtube.com/watch?v=_nO9GG41xmw)\]
Rencontrez-vous un **message d'erreur** spécifique lors de la saisie de ces commandes, ou préférez-vous une méthode de **réinitialisation totale d'usine** si vous n'avez pas de données importantes à garder ?

---
**Parents :** [[Public/09 Windows11_aides/Ordi Dépannage/0 - Ordi Dépannage\|0 - Ordi Dépannage]]
