---
{"dg-publish":true,"permalink":"/public/informatique-utilitaires-windows-and-archivage/","dg-note-properties":{}}
---



**P6 — Informatique, Utilitaires Windows & Archivage**  
**Format Markdown**  
* Fichier de texte brut utilisant la syntaxe Markdown (*Markdown Documentation*, 2004).  
* **Ouverture :** Non pris en charge nativement par Adobe Acrobat (qui nécessite une impression virtuelle en PDF) ; s'ouvre directement avec **Bloc-notes**, **Notepad++**, **Visual Studio Code** (aperçu formaté via `Ctrl + Shift + V`) ou **TheBrain**.  
**Gestion des Images Disques (**`.iso`**) sous Windows 10/11**  
* **Montage natif :** Clic droit > *Monter* (ou double-clic).  
* **En cas d'erreur « Fichier image endommagé » :** L'Explorateur Windows est très strict sur les métadonnées/secteurs de boot. **PowerISO** permet de contourner ce blocage via trois méthodes :  
	1. **Extraire** directement le contenu dans un dossier classique.  
	2. **Monter l'image** via le lecteur virtuel intégré de PowerISO.  
	3. **Convertir** (*Outils > Convertir*) vers un fichier `.ISO` standard réparé.  
* **Alternatives gratuites : WinCDEmu** (open-source, < 2 Mo), **Virtual CloneDrive** (jusqu'à 8 lecteurs virtuels), **Daemon Tools Lite** (attention aux adwares lors de l'installation).  
* **Compatibilité anciens CD-ROM :** Clic droit sur `setup.exe` / `autorun.exe` > *Propriétés > Compatibilité > Exécuter en mode Windows XP (SP3)* ; laisser l'ISO montée pendant l'utilisation si le logiciel vérifie la présence du disque.  
**Catalogue des Utilitaires & Logiciels Inspectés**  
* **PhotoFiltre 11 (`photofiltre11.4.0_fr_setup.exe`, dernière v11.7.0) :** Retouche photo et création graphique 64-bits légère (calques, détourage, traitement par lot, WebP/AVIF/HEIC/RAW/HDR). Shareware (essai 30 jours) nécessitant *Microsoft Visual C++ Redistribuable 2015 (x64)*. Alternatives : *PhotoFiltre Studio X* (pour plugins 32-bits `.8bf`) ou *PhotoFiltre 7* (gratuit).  
* **XnView Classic (`XnView-win.exe`) & XnViewMP :** Visualiseur, convertisseur par lot (> 500 formats lus, > 70 exportés) et gestionnaire d'images développé par Pierre-Emmanuel Gougelet. **100 % gratuit** pour usage privé/associatif (licence commerciale à partir de 29 €).  
* **Notepad++ (`npp.8.3.Installer.x64.exe`) :** Éditeur de texte et de code source libre (coloration syntaxique, Regex multi-fichiers, onglets, plugins).  
* **Clavier+ (`ClavierSetup.exe`) :** Utilitaire open-source ultra-léger (< 200 Ko, version portable disponible) de Guillaume Ryder pour créer des raccourcis clavier globaux (insertion de texte, lancement d'applications ou d'URL).  
* **addLEDs (`addleds.exe`) :** Utilitaire portable gratuit affichant les témoins lumineux virtuels *Num Lock*, *Caps Lock*, *Scroll Lock* et l'activité disque/réseau dans la zone de notification Windows.  
* **Total Commander (`WINCMD.KEY`) :** Gestionnaire de fichiers à double volet (shareware, licence définitive \~40 €). Le fichier de licence `wincmd.key` se place dans le dossier d'installation (`C:\Program Files\totalcmd\` ou `C:\totalcmd\`) ou aux côtés de `wincmd.ini`.  
* **AnyDesk :** Contrôle de bureau à distance ultra-léger (< 10 Mo, exécutable sans installation, codec DeskRT, chiffrement TLS 1.2 / RSA). Gratuit pour usage personnel, payant en entreprise.  
* **Kon-Boot v2.0 (`KON_BOOT_v2.0_USB`) :** Outil modifiant temporairement le noyau au démarrage via clé USB pour contourner le mot de passe Windows (XP, Vista, 7 uniquement ; incompatible BitLocker, Secure Boot, TPM et comptes Microsoft ; déclenche des faux positifs antivirus de type *Hacktool*).  
* **Calendes (`Calendes.zip`) :** Calendrier perpétuel portable gratuit (conversion entre calendriers grégorien, julien, républicain, musulman, juif, copte, égyptien, romain, pataphysique ; fêtes mobiles jusqu'à l'an 4000 ; éphémérides solaires et lunaires).  
* **Mes Livres Pro (`MesLivresPro.exe`) :** Logiciel français (Soft Creation) de gestion de bibliothèque et d'inventaire (import ISBN/douchette sur > 4M de livres, prêts, export Excel/Unimarc, licence à vie dès 49,90 €).  
* **QuotAlim (`quotalim_installation-4.44A.exe`) :** Logiciel français spécialisé dans le calcul et l'équilibrage des rations alimentaires pour chevaux et animaux d'élevage.  
* **Kyodai Mahjongg 2006 (`kyodai-mahjongg_kyodai_mahjongg_2006_francais_10557.exe`) :** Jeu de Mahjong Solitaire PC de René-Gilles Deberdt (shareware compatible Windows 10/11).  
* **Revo Uninstaller (`revosetup.exe`) :** Désinstalleur Windows effectuant un scan approfondi des fichiers et clés de registre résiduels après la désinstallation standard.  
* **KnotsBag (`KnotsBag_2_1_0_Windows`) :** Logiciel d'Hypatiasoft (inspiré des travaux de Christian Mercat) pour concevoir des entrelacs et nœuds celtiques exportables en vectoriel (`.svg`, `.ai`). Licence 22 € (alternative gratuite : *Knotter*).  
* **Police Lucida Handwriting (`lucida-handwriting.zip`) :** Police cursive de Charles Bigelow et Kris Holmes (`LHANDW.TTF`), installation par clic droit > *Installer*.  
* **Didero / Diderot (homonymes informatiques) :** Logiciel HSE d'évaluation des risques professionnels (ISO 31000 / DUER), CMS communal *MaCommune*, serveur open-source Go de LinkedIn (xDS/gRPC), ou concept psychologique de l'« effet Diderot » en développement logiciel.  
* **Plans d'ébénisterie en PDF (« DIY Plans ») :** Les fichiers PDF constituent le livrable final (*Cut List* / liste de débit, liste de fournitures, vues 3D éclatées ; imprimer à *Taille réelle / 100 %*). Pour modifier les cotes : **SketchUp Free** ou **OptiCoupe / Cut List Optimizer**.  

---
**Parents :** [[Public/09_Windows11_aides\|09_Windows11_aides]]
