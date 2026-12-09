---
{"dg-publish":true,"permalink":"/public/supprimer-pub/","dg-note-properties":{}}
---



est il possible dans ccleaner 6 d'enlever ou diminuer la pub systrmatique pour changer de version
23:26

**==Oui, il est tout à fait possible de bloquer ou de réduire fortement les publicités intrusives de CCleaner 6==** (notamment celles vous incitant à passer à la version Pro) en modifiant quelques réglages internes ou en utilisant une astuce système. \[[1](https://forum.zebulon.fr/topic/234168-resolu-pop-up-ccleaner-agressive/), [2](https://www.malekal.com/bloquer-supprimer-publicites-ccleaner/)\]
Voici les différentes méthodes de la plus simple à la plus radicale :

Méthode 1 : Désactiver les options de suivi et les processus en arrière-plan (Recommandé)
Le moyen le plus propre consiste à couper les fonctionnalités de CCleaner qui s'exécutent en permanence et génèrent ces alertes. \[[1](https://support.ccleaner.com/s/article/why-does-ccleaner-need-to-run-in-the-background-and-can-i-stop-this?language=fr), [2](https://www.reddit.com/r/pcmasterrace/comments/6mxs4h/how_do_i_stop_ccleaner_from_showing_ads_on_my/?tl=fr)\]
1. Ouvrez CCleaner et allez dans **Options** > **Vie privée** (ou *Confidentialité*).
2. **Décochez** l'option qui mentionne le partage des données pour les offres ou l'amélioration du produit (comme *Offres de produits tiers*).
3. Allez ensuite dans **Mises à jour** et **décochez** les notifications pour les mises à jour logicielles.
4. Allez dans **Nettoyage intelligent** et **décochez** l'activation du nettoyage intelligent. Cela fermera le processus qui tourne en tâche de fond et supprime l'affichage des pop-ups intempestives. \[[1](https://forum.pcastuces.com/desactiver_pop_up_ccleaner-f13s14903.htm), [2](https://support.ccleaner.com/s/article/why-does-ccleaner-need-to-run-in-the-background-and-can-i-stop-this?language=fr), [3](https://forum.zebulon.fr/topic/234168-resolu-pop-up-ccleaner-agressive/)\]

---

Méthode 2 : Bloquer le serveur publicitaire de CCleaner (Radical et très efficace)
Les publicités de CCleaner (géré par Avast) proviennent d'un serveur spécifique. Vous pouvez interdire à votre ordinateur de s'y connecter en modifiant le fichier `hosts` de Windows. \[[1](https://www.malekal.com/bloquer-supprimer-publicites-ccleaner/)\]
1. Recherchez le **Bloc-notes** dans votre menu Démarrer Windows.
2. Faites un clic droit dessus et choisissez **Exécuter en tant qu'administrateur**.
3. Dans le Bloc-notes, faites *Fichier > Ouvrir* et naviguez jusqu'au dossier : `C:\Windows\System32\drivers\etc`.
4. En bas à droite de la fenêtre d'ouverture, remplacez "Fichiers texte (*.txt)" par \*\*Tous les fichiers (*.\*)\*\*, puis double-cliquez sur le fichier nommé **hosts**.
5. Allez tout à la fin du document, sautez une ligne, et collez la ligne suivante :
6. `127.0.0.1 ipm-provider.ff.avast.com`
7. Enregistrez (*Fichier > Enregistrer*) puis fermez. Les pop-ups publicitaires ne pourront plus se charger. \[[1](https://www.malekal.com/bloquer-supprimer-publicites-ccleaner/)\]

---

Méthode 3 : Bloquer CCleaner dans votre Pare-feu
Si vous n'utilisez CCleaner que pour des nettoyages manuels occasionnels, il n'a aucune raison de se connecter à Internet. \[[1](https://www.malekal.com/bloquer-supprimer-publicites-ccleaner/), [2](https://www.reddit.com/r/pcmasterrace/comments/6mxs4h/how_do_i_stop_ccleaner_from_showing_ads_on_my/?tl=fr)\]
* Ouvrez votre **Pare-feu Windows** (ou celui de votre antivirus).
* Créez une règle de trafic sortant pour **bloquer complètement l'accès internet** aux fichiers `CCleaner.exe` et `CCleaner64.exe` (situés généralement dans `C:\Program Files\CCleaner`). \[[1](https://www.malekal.com/bloquer-supprimer-publicites-ccleaner/)\]

Rencontrez-vous des **difficultés pour modifier le fichier hosts** ou pour trouver les options en français dans votre version ? Si vous saturez de ces alertes, je peux aussi vous suggérer des **alternatives gratuites et totalement sans publicité** comme PrivaZer ou l'outil intégré de Windows.

 
* 
* Pourquoi CCleaner doit-il s’exécuter en arrière-plan, et est-il possible de l’éviter ?
* Nettoyage intelligent en décochant les cases dans le menu Nettoyage intelligent. Ces instructions concernent les versions 5.46 et ...



de meme pourrait on diminuer pour avg
23:34

**==Oui, tout à fait.==** AVG faisant partie du même groupe qu'Avast et CCleaner, la logique commerciale est identique, mais l'antivirus intègre directement des options pour calmer ses propres alertes. \[[1](https://medium.com/@thisisrichardjones/how-to-silence-avg-free-antivirus-without-sacrificing-protection-7fd2d9957a07)\]
Voici comment configurer AVG pour qu'il se fasse le plus discret possible :

Méthode 1 : Activer le "Mode Silencieux" et couper les offres (Le plus efficace)
Le logiciel possède une option intégrée pour bloquer toutes les fenêtres de démarchage commercial. \[[1](https://support.avg.com/SupportArticleView?l=fr&urlname=avg-antivirus-popup-notifications), [2](https://www.youtube.com/watch?v=TizPiCr1anM&t=1)\]
1. Ouvrez l'interface d'**AVG Antivirus**.
2. Cliquez sur le **Menu** (en haut à droite) puis sélectionnez **Paramètres**.
3. Dans l'onglet **Général**, cliquez sur **Notifications**.
4. Cochez la case **Mode silencieux** (cela supprime les pop-ups, les alertes non critiques et les messages promotionnels).
5. Toujours dans l'onglet **Général**, descendez sur **Confidentialité personnelle** (ou *Vie privée*).
6. **Décochez** les options qui autorisent AVG à partager vos données d'utilisation pour "vous proposer des mises à niveau ou d'autres produits". \[[1](https://support.avg.com/SupportArticleView?l=en&urlname=avg-antivirus-popup-notifications), [2](https://www.youtube.com/watch?v=-Qk8Zx5aWtk), [3](https://support.avg.com/SupportArticleView?l=fr&urlname=avg-antivirus-popup-notifications), [4](https://www.youtube.com/watch?v=TizPiCr1anM&t=1), [5](https://medium.com/@thisisrichardjones/how-to-silence-avg-free-antivirus-without-sacrificing-protection-7fd2d9957a07)\]

---

Méthode 2 : Alléger AVG en supprimant les modules publicitaires
AVG installe souvent par défaut des composants inutiles (VPN d'essai, nettoyeurs, outils de mise à jour de pilotes) qui servent de prétexte pour afficher des pubs de mise à niveau. Vous pouvez les désinstaller proprement : \[[1](https://support.avg.com/SupportArticleView?l=en&urlname=avg-antivirus-popup-notifications), [2](https://medium.com/@thisisrichardjones/how-to-silence-avg-free-antivirus-without-sacrificing-protection-7fd2d9957a07)\]
1. Allez dans les **Paramètres** d'AVG > **Général** > **Résolution des problèmes**.
2. Cliquez sur **Ajouter/modifier des composants**.
3. **Décochez** tous les éléments non essentiels à votre sécurité immédiate (comme *AVG TuneUp*, *Secure VPN*, *SafePrice* ou *Driver Updater*).
4. Conservez uniquement les agents de sécurité de base (Fichiers, Web, E-mail, Comportement).
5. Cliquez sur **Modifier** pour valider et redémarrez votre ordinateur. \[[1](https://support.avg.com/SupportArticleView?l=en&urlname=avg-antivirus-popup-notifications), [2](https://medium.com/@thisisrichardjones/how-to-silence-avg-free-antivirus-without-sacrificing-protection-7fd2d9957a07)\]

---

L'astuce du fichier "hosts" s'applique-t-elle aussi à AVG ?
Si vous avez appliqué la Méthode 2 de CCleaner (le blocage par fichier `hosts`), sachez que le domaine publicitaire d'Avast/AVG change régulièrement. La modification des paramètres internes (Méthode 1 et 2 ci-dessus) s'avère généralement plus pérenne et suffisante pour retrouver la paix sur votre écran.

Utilisez-vous la version d'AVG sur **Windows** ou sur un smartphone **Android** ? Si vous trouvez que l'antivirus reste trop lourd malgré ces réglages, je peux vous indiquer comment basculer en toute sécurité sur l'**antivirus gratuit déjà intégré à Windows**, qui ne contient absolument aucune publicité.

Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)



avg apporte t il des avantages par rapport a l outil gratuit de windows
23:45

**==Non, aujourd'hui AVG Gratuit n'apporte plus d'avantage significatif par rapport à Microsoft Defender==** (l'outil gratuit intégré nativement à Windows 10 et 11).
Au contraire, Microsoft Defender est devenu la référence pour la majorité des utilisateurs en raison de sa discrétion et de son efficacité.
Voici un comparatif direct pour vous aider à y voir plus clair :

Tableau comparatif : AVG Gratuit vs Microsoft Defender

|Critère|AVG Antivirus Gratuit|Microsoft Defender (Intégré)|:(table="column-widths:-1,0,0,0"):
|**:{Niveau de sécurité:(style="font-family:Google Sans, Arial, sans-serif, Noto Color Emoji"):}:**|Très élevé (Excellente détection) \[1\]|Très élevé (Equivalent à AVG sur les tests)|
|**:{Publicités / Pop-ups:(style="font-family:Google Sans, Arial, sans-serif, Noto Color Emoji"):}:**|**:{Fréquentes:(style="font-family:Google Sans, Arial, sans-serif, Noto Color Emoji"):}:** (Incitations à payer pour la version Pro)|**:{Aucune:(style="font-family:Google Sans, Arial, sans-serif, Noto Color Emoji"):}:** (100% propre, aucun produit à vendre)|
|**:{Impact sur le PC:(style="font-family:Google Sans, Arial, sans-serif, Noto Color Emoji"):}:**|Moyen (Ajoute plusieurs processus en arrière-plan)|**:{Très faible:(style="font-family:Google Sans, Arial, sans-serif, Noto Color Emoji"):}:** (Parfaitement optimisé pour Windows)|
|**:{Impact sur la navigation:(style="font-family:Google Sans, Arial, sans-serif, Noto Color Emoji"):}:**|Intègre des extensions de navigateur parfois lourdes|Transparent, protège au niveau du système|
|**:{Fonctionnalités gratuites:(style="font-family:Google Sans, Arial, sans-serif, Noto Color Emoji"):}:**|Antivirus de base, scanneur de vulnérabilités|Antivirus, Pare-feu complet, Protection Ransomware|


---

Ce que Microsoft Defender fait mieux qu'AVG
* **La tranquillité absolue :** Defender ne cherche jamais à vous vendre une version "Premium". Il travaille en arrière-plan et ne se manifeste *que* s'il détecte une menace réelle.
* **Légèreté et stabilité :** Développé par Microsoft, il est parfaitement intégré au cœur de Windows. Il ne ralentit pas le démarrage du PC et ne crée pas de conflits lors des mises à jour du système.
* **Protection complète par défaut :** Il inclut gratuitement un excellent pare-feu et une protection contre les ransomwares (blocage de l'accès non autorisé aux dossiers), une option souvent payante ou complexe chez les concurrents.

Le seul petit "plus" historique d'AVG
Par le passé, AVG proposait une interface de gestion parfois plus simple pour programmer des analyses personnalisées, ainsi qu'une protection Web légèrement plus réactive sur les navigateurs tiers (comme Firefox ou Chrome). Aujourd'hui, Defender a comblé ce retard et protège l'ensemble du système de manière globale.

En conclusion : Quel est le meilleur choix ?
Si vous cherchez un ordinateur **fluide, rapide et sans aucune sollicitation commerciale**, la recommandation actuelle est de désinstaller AVG pour laisser Microsoft Defender prendre automatiquement le relais.

Souhaitez-vous que je vous guide pas à pas pour **désinstaller proprement AVG** afin que Microsoft Defender s'active automatiquement et gère votre sécurité ?

 

comment basculer en toute sécurité sur l'antivirus gratuit déjà intégré à Windows
23:47

Pour basculer sur l'antivirus de Windows en toute sécurité, **==il vous suffit de désinstaller AVG==**. Windows est conçu pour qu'un seul antivirus principal tourne à la fois : dès qu'AVG sera supprimé, **Microsoft Defender s'activera automatiquement** pour prendre le relais, sans laisser votre PC sans protection.
Voici la procédure pas à pas pour faire la transition proprement :

Étape 1 : Désinstaller AVG proprement
Pour éviter que des restes d'AVG ne bloquent l'activation de l'antivirus Windows, utilisez l'outil officiel d'AVG.
1. Téléchargez l'utilitaire officiel de nettoyage : **[AVG Clear (Site officiel)](https://www.avg.com/fr-fr/avg-remover)**.
2. Lancez le fichier téléchargé (`avgclear.exe`).
3. L'outil va vous proposer de redémarrer votre PC en **Mode sans échec** (recommandé). Acceptez.
4. Une fois le PC redémarré en Mode sans échec, cliquez sur **Désinstaller**.
5. Laissez l'outil travailler, puis cliquez sur **Redémarrer le ordinateur** pour revenir sur votre session Windows normale.

---

Étape 2 : Vérifier que Microsoft Defender a pris le relais
Dès le redémarrage, Windows va détecter l'absence d'AVG et activer ses propres défenses. Vérifions que tout est au vert :
1. En bas à droite de votre écran (près de l'horloge), cliquez sur la petite flèche vers le haut `^`.
2. Cherchez l'icône en forme de **bouclier blanc** (Sécurité Windows).
	* *Si le bouclier a une coche verte : tout est parfait, vous êtes protégé.*
1. Si vous ne voyez pas l'icône, ouvrez le menu Démarrer, tapez **Sécurité Windows** et appuyez sur Entrée.
2. Dans la fenêtre qui s'ouvre, vérifiez que l'onglet **Protection contre les virus et menaces** est actif et ne présente aucune alerte.

---

Étape 3 (Optionnel) : Activer la protection anti-ransomware de Windows
Microsoft Defender intègre une excellente option (souvent payante ailleurs) pour empêcher les virus de bloquer ou chiffrer vos fichiers personnels. Elle n'est pas toujours active par défaut :
1. Dans la fenêtre **Sécurité Windows**, allez sur **Protection contre les virus et menaces**.
2. Descendez tout en bas jusqu'à **Protection contre les ransomwares** et cliquez sur *Gérer la protection*.
3. Activez l'option **Dispositif d'accès contrôlé aux dossiers**.
4. *Note : Si un logiciel sûr que vous utilisez (comme un jeu ou un logiciel de montage) est bloqué par la suite, il suffira de cliquer sur "Autoriser une application" au même endroit.*

Avez-vous réussi à télécharger **AVG Clear** ? Prévenez-moi si vous rencontrez le moindre **message d'erreur** ou si le **bouclier de Windows** affiche un triangle jaune au lieu d'une coche verte après le redémarrage.
c'est curieux apres le redemarage les polices d'affichages sont devenues minuscules


C'est une réaction surprenante, mais rassurez-vous, ce n'est pas un bug grave ! Cela s'explique très simplement : ==pour désinstaller proprement AVG, votre ordinateur a dû redémarrer temporairement en **Mode sans échec==**.
Ce mode spécial force Windows à charger un affichage "générique" et basique. En revenant au mode normal, Windows a parfois du mal à réappliquer instantanément votre résolution d'écran ou votre zoom habituel, ce qui rend tout minuscule. \[[1](https://forumsospc.fr/forums/Sujet/probleme-daffichage-tres-petit/), [2](https://learn.microsoft.com/fr-fr/answers/questions/3750287/tr-s-petit-caract-re-au-niveau-des-fen-tre-windows)\]
Voici comment remettre votre affichage à sa taille normale en quelques clics :

Étape 1 : Ajuster la mise à l'échelle (Recommandé)
C'est le paramètre qui contrôle la taille générale des textes, des icônes et des fenêtres. \[[1](https://www.youtube.com/watch?v=BBFiqUnn83U), [2](https://www.facebook.com/ajyeweb/posts/texte-trop-petit-apprenez-%C3%A0-zoomer-sur-windows-13365vous-avez-peut-%C3%AAtre-juste-be/1471982877895769/)\]
1. Faites un **clic droit** sur un espace vide de votre **Bureau** (l'écran d'accueil).
2. Sélectionnez **Paramètres d'affichage** dans le menu qui apparaît.
3. Repérez la ligne nommée **Mise à l'échelle** (ou *Modifier la taille du texte, des applications et d'autres éléments*).
4. Cliquez sur le menu déroulant à droite. Si elle est sur 100%, passez-la à **125%** ou **150%** (Windows indique généralement une valeur "Recommandé").
5. L'affichage devrait instantanément s'agrandir. \[[1](https://support.microsoft.com/fr-fr/windows/hardware/display-graphics/change-your-screen-resolution-and-layout-in-windows), [2](https://learn.microsoft.com/fr-fr/answers/questions/3750287/tr-s-petit-caract-re-au-niveau-des-fen-tre-windows), [3](https://www.asus.com/fr/support/faq/1013049/), [4](https://www.facebook.com/ajyeweb/posts/texte-trop-petit-apprenez-%C3%A0-zoomer-sur-windows-13365vous-avez-peut-%C3%AAtre-juste-be/1471982877895769/)\]

---

Étape 2 : Vérifier la résolution de l'écran
Si tout reste minuscule et étiré, c'est que la résolution a changé.
1. Dans la même fenêtre des paramètres d'affichage, juste en dessous de l'échelle, repérez **Résolution de l'affichage**.
2. Cliquez sur le menu déroulant et assurez-vous de sélectionner la valeur qui comporte la mention **(Recommandé)** (souvent `1920 x 1080` pour un écran standard).
3. Si Windows vous le demande, cliquez sur **Conserver les modifications**. \[[1](https://www.asus.com/fr/support/faq/1013049/), [2](https://www.facebook.com/ajyeweb/posts/texte-trop-petit-apprenez-%C3%A0-zoomer-sur-windows-13365vous-avez-peut-%C3%AAtre-juste-be/1471982877895769/)\]

---

Étape 3 : Si les icônes du bureau sont encore trop petites
Si les textes des fenêtres sont parfaits mais que seules les icônes de votre bureau restent minuscules :
* Allez sur votre bureau, maintenez la touche **Ctrl** de votre clavier enfoncée, et **faites tourner la molette de votre souris vers le haut** pour les agrandir instantanément à la taille souhaitée. \[[1](https://www.facebook.com/ajyeweb/posts/texte-trop-petit-apprenez-%C3%A0-zoomer-sur-windows-13365vous-avez-peut-%C3%AAtre-juste-be/1471982877895769/)\]

Dites-moi si ces manipulations ont permis de **retrouver votre confort visuel**. Par la même occasion, en ouvrant la **Sécurité Windows** (le petit bouclier en bas à droite), est-ce que l'antivirus de Windows s'est bien activé avec une **coche verte** ? \[[1](https://forumsospc.fr/forums/Sujet/probleme-daffichage-tres-petit/)\]


Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)









* ![](md-images/94a00b41-ffcf-4cb0-a087-73fc77985e00.png#$width=19.9941px$)
* ![](md-images/3ee7a4ab-b81b-47ed-bf18-2399d517cfcf.png#$width=9.99142px$)
* Facebook·AJYEWEB.COM
* 
* Texte trop petit ? Apprenez à zoomer sur Windows (13/365) ...
* 13 janv. 2026 — Il est possible d'apprendre à zoomer. Pour commencer, un clic droit sur le bureau permet de choisir les paramètres d'affichage. dé...
* [![](md-images/b7572ec6-e1cf-4d37-b3a7-c0b9298cc047.png#$width=120.992px$)![Texte trop petit ? Apprenez à zoomer sur Windows (13/365) ... de AJYEWEB.COM sur Facebook](md-images/730029d3-5219-4e94-a800-fa3ad2d449a4.png#$width=120.992px$)](https://www.facebook.com/ajyeweb/posts/texte-trop-petit-apprenez-%C3%A0-zoomer-sur-windows-13365vous-avez-peut-%C3%AAtre-juste-be/1471982877895769/)
* [1:21](https://www.facebook.com/ajyeweb/posts/texte-trop-petit-apprenez-%C3%A0-zoomer-sur-windows-13365vous-avez-peut-%C3%AAtre-juste-be/1471982877895769/)
* ![](md-images/bc392705-43a0-434e-b1cb-a9a675c0edca.png#$width=15.9976px$)
* Microsoft Learn
* 
* très petit caractère au niveau des fenêtre Windows ça rend la ...
* 5 janv. 2024 — La seule façon d'agrandir votre texte dans Windows est de cliquer avec le bouton droit de la souris sur votre bureau et de sélecti...
* ![](md-images/cfdb31dd-fccf-4b23-89f5-c6bde33258ac.png#$width=15.9976px$)
* forumsospc.fr
* 
* Problème d'affichage (très petit) \[RESOLU\] - Forum Sospc.fr
* 21 avr. 2026 — La solution "Confort" : Revenir au mode Standard Le plus simple pour retrouver un affichage lisible et moderne. Touche Windows et ...
* ![](md-images/61bdad17-6236-4752-a704-0ca0954db345.png#$width=67.9981px$)
Tout afficher

je n'ai pas reussi a desactiver le demarage de teamviewer avec windows


Pour empêcher **TeamViewer** de se lancer automatiquement à chaque démarrage de Windows, il y a deux méthodes très simples. La première se fait directement dans l'application, et la seconde utilise les outils de Windows (si l'application refuse d'obéir).
Voici comment procéder :

Méthode 1 : Depuis les paramètres de TeamViewer (Le plus propre)
1. Ouvrez **TeamViewer**.
2. Cliquez sur la **roue crantée (Paramètres)** en bas à gauche de la fenêtre (ou allez dans le menu *Options* selon votre version).
3. Dans la catégorie **Général**, repérez l'option **Démarrer TeamViewer avec Windows**.
4. **Décochez** cette case.
5. Cliquez sur **Enregistrer** ou **OK** pour valider.

---

Méthode 2 : Via le Gestionnaire des tâches de Windows (Si la méthode 1 ne fonctionne pas)
Si TeamViewer force le démarrage ou que vous ne trouvez pas l'option, Windows peut lui couper le sifflet directement.
1. Appuyez simultanément sur les touches **Ctrl + Maj + Échap** de votre clavier pour ouvrir le **Gestionnaire des tâches**.
2. Dans le menu de gauche, cliquez sur l'onglet **Applications de démarrage** (l'icône ressemble à un petit compteur de vitesse ou à une liste de démarrage). *Sur les anciennes versions de Windows, c'est un onglet nommé "Démarrage" tout en haut.*
3. Cherchez **TeamViewer** dans la liste.
4. Faites un **clic droit** dessus et sélectionnez **Désactiver**.
Désormais, TeamViewer ne s'ouvrira que lorsque vous double-cliquerez manuellement sur son icône.

Avez-vous réussi à bloquer TeamViewer avec l'une de ces deux solutions ? Profitez-en pour me dire si votre problème de **taille des polices d'affichage** est maintenant réglé !


Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)











je ne vois pas cette option


Si l'option n'apparaît pas, c'est probablement parce que TeamViewer a récemment modifié son interface ou qu'il s'est installé en tant que "service système" en arrière-plan.
Voici deux autres méthodes très simples et infaillibles pour le bloquer définitivement :

Méthode 1 : Via l'outil de Configuration du Système (MSConfig)
Cet outil Windows permet de voir ce que le Gestionnaire des tâches cache parfois.
1. Appuyez simultanément sur les touches **Windows + R** de votre clavier pour ouvrir la boîte de dialogue "Exécuter".
2. Tapez **`msconfig`** et appuyez sur **Entrée**.
3. Allez dans l'onglet **Services** (tout en haut).
4. **Très important :** Cochez la case **Masquer tous les services Microsoft** en bas à gauche (pour ne pas toucher aux fichiers vitaux du PC).
5. Dans la liste restante, cherchez **TeamViewer** (ou *TeamViewer Remote Service*).
6. **décochez** la case située devant.
7. Cliquez sur **Appliquer** puis sur **OK**, et redémarrez votre ordinateur.

---

Méthode 2 : Dans la nouvelle interface de TeamViewer
Si vous cherchiez l'option dans le logiciel et que vous utilisez leur toute nouvelle version, le chemin a changé :
1. Ouvrez **TeamViewer**.
2. Cliquez sur votre **profil/avatar** (ou sur l'icône d'engrenage) en bas à gauche.
3. Cliquez sur **Accéder aux paramètres de cet appareil**.
4. Allez dans la section **Général**.
5. Cherchez la ligne **Démarrer avec le système** ou **Lancement au démarrage** et passez l'interrupteur sur **Désactivé**.

Dites-moi si le fait de **décocher TeamViewer dans les Services (MSConfig)** a enfin fonctionné après le redémarrage. En avez-vous profité pour vérifier si vos **polices d'affichage** sont revenues à leur taille normale ?





---
**Parents :** [[Public/09_Windows11_aides\|09_Windows11_aides]]
