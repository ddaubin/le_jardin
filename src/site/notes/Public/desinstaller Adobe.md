---
{"dg-publish":true,"permalink":"/public/desinstaller-adobe/","dg-note-properties":{}}
---



Peut on effacer toutes traces d installation d Adobe ?
Adobe fournit un outil spécifique pour balayer les fichiers corrompus et les résidus d'installation que les désinstallateurs standards oublient.
* Téléchargez l'[Outil Adobe Creative Cloud Cleaner](https://helpx.adobe.com/fr/download-install/apps/troubleshoot/download-failure/cc-cleaner-tool-installation-problems.html).
* **Exécuter en tant qu'administrateur**.
* **Sur macOS :** Lancez l'application et suivez les instructions à l'écran.
* **Tout nettoyer (Clean All)**, puis redémarrez votre machine. 
**Traquer manuellement les dossiers restants**
Même après l'outil de nettoyage, certains dossiers de préférences ou de caches persistent. Supprimez manuellement les répertoires nommés "Adobe" dans les chemins suivants : 
* **Sur Windows :**
	* C:\\Program Files\\Adobe et C:\\Program Files (x86)\\Adobe
	* C:\\Program Files\\Common Files\\Adobe
	* C:\\Users\\\[VotreNom\]\\AppData\\Roaming\\Adobe
	* C:\\Users\\\[VotreNom\]\\AppData\\Local\\Adobe
**Nettoyer le Registre (Windows uniquement)**
Si vous êtes sur Windows, des clés de registre obsolètes peuvent subsister. 
Ouvrez la commande Exécuter (Touche Windows + R), tapez regedit et validez.
	•Déployez et supprimez les dossiers Adobe situés dans :
	oHKEY\_CURRENT\_USER\\Software\\Adobe
	oHKEY\_LOCAL\_MACHINE\\SOFTWARE\\Adobe
*vous pouvez utiliser [Revo Uninstaller](https://www.revouninstaller.com/revo-uninstaller-free-download/), qui détectera et supprimera toutes ces ramifications.* 

**Le Registre (Windows) :** Il crée des centaines de clés de registre qui restent gravées dans le système, même après avoir cliqué sur "Supprimer". C'est précisément pour cette raison qu'Adobe a dû créer l'outil [Adobe CC Cleaner](https://helpx.adobe.com/download-install/apps/troubleshoot/download-failure/cc-cleaner-tool-installation-problems.html)  
Souhaitez-vous simplement **tester un logiciel** pendant la période d'essai sans encombrer votre ordinateur, ou cherchez-vous des **alternatives totalement gratuites** (comme GIMP ou DaVinci Resolve) pour éviter d'installer Creative Cloud ?
**Oui, l'outil** [Adobe Creative Cloud Cleaner](https://helpx.adobe.com/fr/creative-cloud/apps/troubleshoot/diagnostics-repair-tools/run-creative-cloud-cleaner-tool.html) **est 100 % gratuit**, 
* Il s'agit d'un **utilitaire officiel d'assistance** mis à disposition par Adobe pour aider les utilisateurs à résoudre les problèmes d'installation ou à nettoyer leur système.
* Vous n'avez pas besoin d'avoir un abonnement payant pour le télécharger ou l'utiliser.
* **Pas d'installation permanente :** C'est un outil dit "portable". Sur Windows, il se présente sous la forme d'un simple fichier exécutable (.exe) qui ouvre une fenêtre de commande textuelle. Il ne s'installe pas dans vos programmes.
* **Le seul résidu :** Il génère simplement un petit fichier texte de rapport (un fichier Log contenant l'historique de ce qu'il a supprimé). Vous pouvez supprimer ce fichier texte manuellement à la fin sans aucun problème.
Voici le **lien direct et officiel** pour télécharger l'outil en toute sécurité, ainsi que la méthode simplifiée pour l'exécuter selon votre système informatique.
**1. Le lien de téléchargement officiel**  [Télécharger l'outil Adobe CC Cleaner (.exe)](https://helpx.adobe.com/download-install/apps/troubleshoot/download-failure/cc-cleaner-tool-installation-problems.html)
[Revo Uninstaller](https://www.revouninstaller.com/) **ne se contente pas de chercher des clés au hasard ; il analyse le système en temps réel lors de la désinstallation pour cibler précisément le registre.**
	1.Ouvrez Revo Uninstaller et double-cliquez sur l'application Adobe à supprimer.
	2.Revo va d'abord créer un point de restauration système et exécuter le désinstallateur officiel d'Adobe.
	3.Revo vous propose trois modes de scan : Sécurisé, Modéré ou Avancé. Choisissez le mode Avancé pour traquer le registre en profondeur, puis cliquez sur Scan.
	4.Revo affiche ensuite un arbre de fichiers représentant la base de registre. Les clés liées à Adobe apparaissent en gras.
	5.Cochez uniquement les éléments en gras (ou cliquez sur le bouton Sélectionner tout) et cliquez sur Supprimer.
	•L'analyse heuristique (Mots-clés) : Si le logiciel était déjà installé, Revo scanne les ruches du registre (HKEY\_LOCAL\_MACHINE et HKEY\_CURRENT\_USER) à la recherche de signatures, d'identifiants uniques (GUID) et de dossiers associés explicitement à l'éditeur (ex: Adobe, Creative Cloud, Adobe Genuine Service).
	•Le filtre de sécurité exclusif : Pour éviter les écrans bleus ou les plantages, Revo intègre une liste d'exclusion stricte. Même si une clé système de Windows contient le mot "Adobe" par coïncidence, Revo l'ignore pour protéger le cœur de votre système d'exploitation.
⚠️ Une règle d'or importante
Dans la fenêtre des résultats du registre de Revo Uninstaller, ne cochez jamais les dossiers parents qui ne sont pas en gras. Supprimez uniquement les branches spécifiques que Revo a identifiées comme appartenant à Adobe.
Utilisez-vous la version gratuite de Revo Uninstaller ou la version Pro ? (La version Pro possède un outil supplémentaire appelé Désinstallation Forcée qui est particulièrement redoutable pour nettoyer les logiciels déjà mal désinstallés).
Zut j ai déjà desinstalle adobe Pas de panique ! C'est une situation très classique, et est justement conçu pour résoudre ce problème, même si le logiciel principal a déjà été supprimé. Puisque le désinstallateur classique d'Adobe n'est plus là, l'application n'apparaît probablement plus dans votre liste de programmes standard. Voici comment forcer à nettoyer les restes dans le registre et les dossiers :
La méthode pour nettoyer après coup
Selon la version de Revo que vous possédez, choisissez l'une de ces deux méthodes :
Option B : Si vous utilisez Revo Uninstaller GRATUIT
La version gratuite ne liste que les programmes encore "visibles". Si Adobe a disparu de la liste, Revo gratuit ne pourra pas chercher les clés de registre tout seul.
Dans ce cas, utilisez l'outil officiel d'Adobe que nous avons vu ensemble juste avant :
1. Lancez le fichier [AdobeCreativeCloudCleanerTool](https://helpx.adobe.com/business/enterprise/get-help/general-troubleshooting/cc-cleaner-tool-for-enterprise-users.html)**.exe** (en mode administrateur).
2. Choisissez l'option **Clean All**.
3. Cet outil officiel va scanner le registre à la place de Revo et purger toutes les clés orphelines que la désinstallation classique a oubliées.
Que signifie la tâche Adobe genuine software
La tâche [Adobe Genuine Service](https://helpx.adobe.com/genuine/adobe-genuine-service.html) (parfois appelée *Adobe Genuine Software Integrity Service*) est un programme de surveillance en arrière-plan d'Adobe qui sert à vérifier si les logiciels Adobe installés sur votre ordinateur sont authentiques et possèdent une licence légale.
Voici précisément ce qu'elle fait et pourquoi elle pose souvent problème :
**1. Quel est son rôle ?**
**La traque du piratage :** Elle scanne en permanence votre ordinateur à la recherche de versions d'Adobe (Photoshop, Acrobat, etc.) qui auraient été modifiées, "crackées" ou utilisées avec de fausses clés de licence.
**Le blocage :** Si elle détecte une anomalie, elle bloque le logiciel et affiche une notification contextuelle pop-up vous avertissant que *"Le logiciel Adobe que vous utilisez n'est pas authentique"*.
**2. Pourquoi est-elle controversée ?**
**Elle tourne en tâche de fond :** Même si vous fermez toutes vos applications Adobe, ce service reste actif en arrière-plan et consomme des ressources système (processeur et mémoire RAM).
**Des erreurs fréquentes :** Il arrive régulièrement que cette tâche s'emmêle les pinceaux et déclare un logiciel officiel et payant comme "non authentique", bloquant ainsi des utilisateurs honnêtes.
**Elle reste après la désinstallation :** C'est l'une des traces les plus tenaces d'Adobe. Lorsque vous supprimez Photoshop ou Creative Cloud par la méthode classique, cette tâche reste souvent active sur le PC et continue de tourner dans le vide.
 **Comment s'en débarrasser définitivement ?**
Si vous avez désinstallé Adobe et que cette tâche apparaît encore dans votre gestionnaire des tâches, elle refuse généralement de se laisser supprimer manuellement.
Pour l'éradiquer, vous devez utiliser l'outil officiel [Adobe CC Cleaner](https://helpx.adobe.com/download-install/apps/troubleshoot/download-failure/cc-cleaner-tool-installation-problems.html) (en choisissant l'option *Clean All*) que nous avons vu précédemment, car il est le seul à posséder les droits nécessaires pour désinstaller proprement ce service de vérification.
Cette tâche s'affiche-t-elle encore dans votre **Gestionnaire des tâches** alors que vous avez supprimé Adobe, ou est-ce elle qui **bloquait la suppression de vos clés de registre** tout à l'heure ?
Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)
Elle s affiche
Si la tâche [Adobe Genuine Service](https://helpx.adobe.com/genuine/adobe-genuine-service.html) s'affiche toujours dans votre Gestionnaire des tâches alors que vous avez supprimé le reste, c'est tout à fait normal (et frustrant) : elle s'est verrouillée pour empêcher sa propre suppression. 


Voici la méthode infaillible pour la forcer à s'arrêter et l'effacer définitivement de votre ordinateur :
**Étape 1 : Tuer le processus**
Avant de pouvoir supprimer ses fichiers, il faut forcer son arrêt complet.
1. Ouvrez le **Gestionnaire des tâches** (Ctrl + Maj + Échap).
2. Cherchez (ou AdobeGCClient.exe).
3. Faites un clic droit dessus et sélectionnez **Ouvrir l'emplacement du fichier** *(gardez la fenêtre de dossier qui s'ouvre de côté)*.
4. Revenez sur le Gestionnaire des tâches, faites à nouveau un clic droit sur la tâche et cliquez sur **Fin de tâche**. 
**Étape 2 : Supprimer le service via l'invite de commande (CMD)**
Le service est enregistré dans les racines de Windows. On va utiliser une commande système pour le détruire.
1. Dans la barre de recherche Windows, tapez **cmd**.
2. Faites un clic droit sur *Invite de commandes* et choisissez **Exécuter en tant qu'administrateur**.
3. Copiez-collez exactement la commande suivante et appuyez sur *Entrée* :
text
sc delete AGSService
Utilisez le code avec précaution.
*(Vous devriez voir un message indiquant \[SC\] DeleteService SUCCESS).* 
**Étape 3 : Supprimer le dossier physique**
1. Reprenez la fenêtre de dossier qui s'est ouverte à l'Étape 1 (elle doit se trouver dans C:\\Program Files (x86)\\Common Files\\Adobe\\AdobeGCClient).
2. Revenez d'un dossier en arrière (cliquez sur le dossier Adobe dans la barre d'adresse) pour voir le dossier nommé **AdobeGCClient**.
3. Sélectionnez le dossier **AdobeGCClient** et supprimez-le définitivement (Maj + Suppr). 

YouTube·Candid.Technology +4
**Une fois ces trois étapes terminées, redémarrez votre PC.** La tâche aura définitivement disparu de votre Gestionnaire des tâches et ne reviendra plus jamais. 
Avez-vous réussi à obtenir le message de succès dans la **fenêtre noire de commande**, ou Windows affiche-t-il encore un **refus d'accès** au moment de supprimer le dossier ?
Les réponses de l'IA peuvent contenir des erreurs. [En savoir plus](https://support.google.com/websearch?p=aimode)

 
Pour résoudre définitivement le problème, il est nécessaire de renommer ou de supprimer le dossier. Il est recommandé de renommer ...

Désactiver le service Adobe Genuine Integrity | PDF
Maintenant, effacez manuellement le dossier "AdobeGCClient" en allant sur ”C:\\Program Files (x86)\\ Common Files\\Adobe\\AdobeGCClien...

---
**Parents :** [[Public/09_Windows11_aides\|09_Windows11_aides]]
