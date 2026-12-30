---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/01-obsidian/github/","dg-note-properties":{}}
---

peux tu me rappeler comment j'interroge l'espace occupé sur gitub; et comment je peus telecharger ses dossiers

Pour connaître l'espace occupé et télécharger vos dépôts sur **GitHub**, ==utilisez les **paramètres de votre compte** ou **l'API REST**==.

1. Vérifier l'espace occupé

- **Via l'interface web (global) :** Allez dans **Settings** > **Billing and plans** > **Plans and usage** pour voir votre consommation globale (Git LFS, Actions, Packages).
- **Via l'interface web (par dépôt) :** Ouvrez un dépôt, allez dans **Settings** ; la taille approximative apparaît parfois, ou utilisez l'outil de recherche de dépôts dans votre profil (`Repositories`) où la taille est affichée sous chaque projet.
- **Via l'API GitHub (précis, en Ko) :** Exécutez cette commande dans votre terminal pour obtenir la taille exacte d'un dépôt :
    
    bash
    
    ```
    curl -s https://github.com | grep '"size"'
    ```
    
    Utilisez le code avec précaution.
    

---

2. Télécharger vos dossiers (dépôts)

|Méthode|Quand l'utiliser|Commande / Action|
|---|---|---|
|**Archive ZIP**|Pour récupérer rapidement les fichiers sans historique Git.|Sur la page du dépôt, cliquez sur le bouton vert **`<> Code`** > **`Download ZIP`**.|
|**Clonage Git**|Pour récupérer le dossier complet avec tout son historique.|`git clone https://github.com`|
|**Un seul sous-dossier**|GitHub ne permet pas de télécharger un sous-dossier seul nativement.|Utilisez un outil en ligne comme [DownGit](https://minhaskamal.github.io/DownGit/) en y collant l'URL du sous-dossier.|

2. Télécharger vos dossiers (dépôts)

Exporter vers Sheets

Si vous souhaitez automatiser ces tâches, précisez-moi :

- Si vous voulez **télécharger tous vos dépôts d'un coup**
- Votre **système d'exploitation** (Windows, Mac, Linux)

Je pourrai vous donner un script prêt à l'emploi.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

$user = "ddaubin"; $repo = "le_jardin"; (Invoke-RestMethod -Uri ("https://api." + "github.com" + "/repos/$user/$repo")).size
40megas
1. [lac-de-memoire](https://github.com/ddaubin/lac-de-memoire)
   $user = "ddaubin"; $repo = "lac-de-memoire"; (Invoke-RestMethod -Uri ("https://api." + "github.com" + "/repos/$user/$repo")).size
   0,6megas
 
   $user = "ddaubin"; $repo = "pdf_webp"; (Invoke-RestMethod -Uri ("https://api." + "github.com" + "/repos/$user/$repo")).size
   0,4 mega
   $user = "ddaubin"; $repo = "jardin_prive"; (Invoke-RestMethod -Uri ("https://api." + "github.com" + "/repos/$user/$repo")).size
   
   le_jardin 40megas, pdf_webp 0,4 mega lac-de-memoire    0,6megas jardin_prive bug
   

L'outil qui a officiellement remplacé l'Invite de commandes (CMD) sous Windows est ==[Windows PowerShell](https://fr.wikipedia.org/wiki/Windows_PowerShell)== (ainsi que **Terminal Windows**, l'interface moderne qui regroupe les deux sous Windows 11).

Voici les différences rapides pour vous aider à retrouver celui que vous cherchez :

- [Windows PowerShell](https://learn.microsoft.com/fr-fr/powershell/scripting/what-is-windows-powershell?view=powershell-7.6) : C'est le véritable successeur de CMD (reconnaissable à son fond bleu par défaut). Il permet d'exécuter les anciennes commandes DOS tout en offrant un langage de script beaucoup plus puissant pour administrer le système.

- **Terminal Windows (Windows Terminal)** : C'est l'application par défaut sur Windows 11. Ce n'est pas un langage en soi, mais une fenêtre moderne avec des onglets qui permet d'ouvrir au choix PowerShell, l'ancien CMD, ou même Linux (WSL).

==**Oui, directement depuis l'interface web de** [GitHub](https://github.com/) **sans utiliser de commande ni de jeton.**==

Voici les deux endroits où consulter la taille de `jardin_prive` (et de tous vos autres dépôts) en étant simplement connecté à votre compte :

1. **La liste des dépôts (le plus rapide) :**
    - Cliquez sur votre **photo de profil** en haut à droite > **Your repositories** (Vos dépôts).
    - La taille approximative s'affiche juste en dessous ou à côté de chaque dépôt (y compris les dépôts privés).
2. **Les paramètres d'utilisation globale :**
    - Cliquez sur votre **photo de profil** > **Settings** (Paramètres).
    - Dans le menu de gauche, allez dans **Billing and plans** (Facturation et forfaits) > **Plans and usage** (Forfaits et utilisation).
    - Vous y verrez le détail de votre stockage utilisé (notamment pour Git LFS et les paquets).

_(Note : Pour télécharger `jardin_prive` depuis le navigateur, ouvrez simplement sa page sur GitHub et cliquez sur le bouton vert **`<> Code`** > **`Download ZIP`**)._

Si la taille ne s'affiche pas dans votre liste de dépôts, dites-moi ce qui apparaît à l'écran ou si vous préférez utiliser **GitHub Desktop** (l'application officielle gratuite) pour gérer et télécharger vos dépôts privés sans ligne de commande.



10:18

Dans la nouvelle interface visible sur votre capture d'écran, **faites simplement défiler la page vers le bas** jusqu'à la section **Usage breakdown** (visible tout en bas à droite).

Voici ce que vous y trouverez :

- **Storage / Git LFS / Packages :** le détail de votre espace de stockage consommé apparaîtra sous forme de lignes de produits dans ce tableau récapitulatif.
- **Si rien n'apparaît pour `jardin_prive` :** la section _Usage_ n'affiche que le stockage facturable (LFS, Actions, Packages) et **n'inclut pas le poids standard de vos dépôts Git**.

Pour voir le poids exact d'un dépôt privé comme `jardin_prive` sans utiliser de jeton API :

1. Ouvrez le dépôt `jardin_prive` sur [GitHub](https://github.com/).
2. Cliquez sur le bouton vert **`<> Code`** > **`Download ZIP`** pour récupérer l'archive sur votre ordinateur et vérifier son poids dans l'Explorateur Windows.

Si vous souhaitez **connaître la taille exacte de tous vos dépôts privés d'un seul coup**, dites-le-moi et je vous guiderai pour créer un jeton d'accès rapide.



10:19

Sur votre capture d'écran, **cliquez sur `Repositories`** dans le menu de gauche (juste sous _Code, planning, and automation_).

- **Pourquoi rien n'apparaît ici :** Le tableau _Usage breakdown_ n'affiche que les services facturés à l'usage (comme Copilot, Actions ou Codespaces), et non la taille de vos dépôts privés.
- **Dans l'onglet `Repositories` :** Vous verrez directement la liste de tous vos dépôts (publics et privés) avec leur taille affichée à côté de chacun.

_(Vous pouvez également cliquer sur les petites flèches `>` à gauche des dates dans le tableau actuel pour voir à quoi correspondent les quelques centimes d'utilisation enregistrés)._

Si la taille de `jardin_prive` ne s'affiche pas non plus dans l'onglet **Repositories**, dites-moi ce que vous voyez à l'écran.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)



10:20

Parfait, vous avez maintenant la taille exacte de tous vos dépôts en un seul coup d'œil :

- **`jardin_prive` :** **790 KB** (soit environ 0,79 Mo)
- **`lac-de-memoire` :** **609 KB** (soit environ 0,61 Mo)
- **`le_jardin` :** **38.6 MB**
- **`pdf_webp` :** **46 KB**

Pour télécharger `jardin_prive` (ou n'importe quel autre dépôt de cette liste), cliquez simplement sur son nom bleu (`ddaubin/jardin_prive`), puis sur le bouton vert **`<> Code`** > **`Download ZIP`**.

Si vous souhaitez **cloner ces dépôts sur votre ordinateur** via PowerShell ou GitHub Desktop pour travailler dessus facilement, faites-le-moi savoir.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

est il possible d'exporter un depot, de l'effacer sur github, de le reimporter, afin d'eliminer l(historique, sans tout casser

10:22

==**Oui, c'est tout à fait possible, mais vous n'avez pas besoin de supprimer le dépôt sur GitHub**== (ce qui casserait vos déploiements Vercel/Netlify ou vos paramètres). Vous pouvez réinitialiser l'historique directement sur votre ordinateur et écraser l'ancien sur GitHub avec un **envoi forcé (`push --force`)**.

Méthode recommandée : Garder le dépôt existant (sans rien casser)

Cette méthode conserve l'URL du dépôt, ses paramètres, et ses connexions (comme Vercel pour `le_jardin`).

1. **Téléchargez une sauvegarde** de sécurité via `<> Code` > `Download ZIP` sur GitHub au cas où.
2. **Clonez le dépôt** sur votre ordinateur (ou ouvrez votre dossier local existant) dans PowerShell :
    
    powershell
    
    ```
    git clone https://github.com
    cd le_jardin
    ```
    
    Utilisez le code avec précaution.
    
3. **Créez une nouvelle branche vierge** (sans aucun historique) :
    
    powershell
    
    ```
    git checkout --orphan nouvelle_branche
    ```
    
    Utilisez le code avec précaution.
    
4. **Ajoutez tous vos fichiers actuels** et faites un premier commit tout neuf :
    
    powershell
    
    ```
    git add -A
    git commit -m "Réinitialisation de l'historique"
    ```
    
    Utilisez le code avec précaution.
    
5. **Remplacez l'ancienne branche `main`** par cette nouvelle branche propre :
    
    powershell
    
    ```
    git branch -D main
    git branch -m main
    ```
    
    Utilisez le code avec précaution.
    
6. **Envoyez le résultat sur GitHub** en écrasant l'ancien historique :
    
    powershell
    
    ```
    git push -f origin main
    ```
    
    Utilisez le code avec précaution.
    

---

Points d'attention avant de lancer la manipulation

- **Déploiements automatiques (Vercel / Netlify) :** En conservant le même dépôt avec `git push -f`, votre site (`lejardin-omega.vercel.app`) continuera de se mettre à jour normalement sans avoir à reconfigurer le projet. Si vous supprimez et recréez le dépôt, il faudra reconnecter Vercel.
- **Taille sur GitHub :** Après un `push -f`, GitHub met parfois quelques heures ou jours à nettoyer les anciens fichiers de ses serveurs (Garbage Collection) avant que la taille affichée (38.6 MB) ne diminue.
- **Autres branches ou tags :** Si vous aviez d'autres branches que `main`, elles conserveront l'ancien historique tant que vous ne les supprimez pas.

Si vous souhaitez faire cette opération sur **`le_jardin`** (pour alléger ses 38,6 Mo), précisez-moi si vous avez déjà **Git installé sur votre PC** afin que je vous guide pas à pas.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

sur mon pc je n'ai installé que obsidian, est il utile d'installer Git ?

==**Non, installer Git n'est pas indispensable si vous utilisez uniquement le plugin Digital Garden dans Obsidian.**== Ce plugin gère déjà l'envoi de vos notes vers GitHub tout seul, sans que vous ayez besoin d'installer quoi que ce soit d'autre.

Installer [Git](https://learn.microsoft.com/fr-fr/devops/develop/git/what-is-git) (ou **GitHub Desktop**) sur votre PC ne devient utile que dans trois cas précis :

- **Réinitialiser l'historique** d'un dépôt pour réduire sa taille (comme les 395 commits de `le_jardin`).
- **Faire des sauvegardes complètes** de votre coffre Obsidian sur un dépôt privé (comme `jardin_prive`) avec le plugin _Obsidian Git_.
- **Modifier la structure ou le thème** de votre jardin numérique (fichiers CSS, plugins Eleventy) plus facilement depuis votre ordinateur.

**Pourquoi ce n'est pas urgent pour vous :** Vos dépôts pèsent entre **46 Ko et 38,6 Mo**, ce qui est minuscule comparé à la limite gratuite de GitHub (environ **1 à 5 Go par dépôt**). Vous pouvez donc laisser vos 395 commits actuels sans rien toucher : cela ne gênera ni Obsidian, ni GitHub, ni Vercel.

Si vous souhaitez tout de même **installer Git pour nettoyer l'historique de `le_jardin`** ou configurer une **sauvegarde automatique de votre coffre Obsidian**, dites-le-moi et je vous guiderai.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

j'ai importé les 4 zip ou as tu vu 395 commits ?

J'ai vu le chiffre **395 Commits** directement sur la page web de votre dépôt `le_jardin` lorsque vous me l'avez envoyée au début de notre conversation. [[1](https://github.com/ddaubin/le_jardin)]

Sur GitHub, ce compteur s'affiche juste au-dessus de la liste des dossiers et fichiers, tout à droite de la barre indiquant le dernier commit (sous le bouton vert **`<> Code`**). [[1](https://github.com/ddaubin/le_jardin)]

_(Note : Les fichiers **ZIP** que vous venez de télécharger contiennent uniquement la dernière version de vos fichiers et **aucun historique de commits** — c'est pourquoi ils sont beaucoup plus légers que la taille affichée sur GitHub)._

Souhaitez-vous savoir comment **restaurer l'un de ces fichiers ZIP** sur GitHub en cas de besoin, ou avez-vous d'autres questions sur la gestion de vos sauvegardes ?



- [](https://github.com/ddaubin/le_jardin)
    
    
    
    github.com
    
    GitHub - ddaubin/le_jardin · GitHub
  
    github.com
    
    GitHub - ddaubin/le_jardin · GitHub
    

restaurer n'efface pas l'historique mais permet de revenir en arriere ?

==**Exactement : restaurer les fichiers d'un ZIP sur** [GitHub](https://github.com/) **ajoute un nouvel enregistrement par-dessus les anciens sans effacer l'historique.**==

Voici comment cela fonctionne :

- **Ajout d'un 396e commit :** Si vous glissez-déposez les fichiers de votre ZIP sur GitHub (via _Add file_ > _Upload files_), GitHub enregistre simplement cette version comme la plus récente. Vous revenez à l'état de votre sauvegarde, mais les 395 versions précédentes restent consultables et intactes.
- **Double sécurité :** Cette méthode permet à la fois de retrouver vos fichiers exactement comme au moment du téléchargement du ZIP, tout en gardant la possibilité d'annuler cette restauration si vous changez d'avis.

_(Note : Contrairement à un `git push --force` qui réécrit et efface le passé, l'importation classique de fichiers ne détruit jamais l'historique existant)._

Souhaitez-vous que je vous indique la **marche à suivre exacte sur GitHub** pour réimporter les fichiers d'un ZIP sans erreur en cas d'urgence ?

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

pas maintant

Entendu ! Vos sauvegardes ZIP sont bien à l'abri sur votre ordinateur et vous savez maintenant comment vérifier l'espace de vos dépôts en un clic.

N'hésitez pas à revenir vers moi si vous avez besoin d'aide avec GitHub ou Obsidian plus tard.

Souhaitez-vous que je vous aide sur un **autre sujet lié à Obsidian ou GitHub**, ou en avons-nous terminé pour aujourd'hui ?
==**Oui, il existe des équivalents très efficaces pour les vidéos, mais il vaut mieux le faire en dehors d'Obsidian**== (car la compression vidéo demande beaucoup de puissance et de temps).

Voici les trois meilleures options selon votre préférence :

1. Le logiciel de référence sur PC (gratuit) : HandBrake

Si vous avez plusieurs vidéos ou des fichiers lourds à compresser par lot sur Windows :

- Téléchargez [HandBrake](https://handbrake.fr/).
- Glissez votre vidéo (ou tout un dossier) dedans, choisissez un préréglage **Web** (par exemple _Fast 1080p30_ ou _Fast 720p30_) et cochez **Web Optimized**.
- Il convertit en **MP4 (H.264)** ou **WebM** en divisant souvent le poids par 3 à 5 sans perte visible de qualité.

2. Directement dans votre navigateur (sans rien installer)

Pour compresser rapidement une ou deux petites vidéos :

- Utilisez des outils en ligne gratuits comme [Clideo](https://clideo.com/fr/compress-video) ou [FreeConvert](https://www.freeconvert.com/fr/video-compressor).
- Vous déposez votre fichier, choisissez le niveau de réduction et téléchargez la vidéo allégée.

3. L'alternative recommandée pour votre site Digital Garden

Même compressée, une vidéo pèse vite plusieurs mégaoctets et peut ralentir votre dépôt GitHub (`le_jardin`) ou consommer votre bande passante Vercel :

- Hébergez plutôt vos vidéos sur **YouTube** (en mode **Non répertorié** pour qu'elles ne soient visibles que sur votre site) ou **Vimeo**.
- Collez simplement le lien YouTube dans votre note Obsidian : il s'affichera en lecteur intégré sans peser **0 octet** sur GitHub.

Souhaitez-vous que je vous indique **comment intégrer proprement une vidéo** (hébergée sur YouTube ou locale en MP4) dans une note Obsidian pour qu'elle s'affiche bien sur votre site Digital Garden ?