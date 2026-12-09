---
{"dg-publish":true,"permalink":"/public/gestion-des-liens-publics-google-mode-ia/","dg-note-properties":{}}
---


# Gestion des Liens Publics Google \- Mode IA

**1. Gestion des Liens Publics Google / Mode IA & Automatisation**  
*Tags : `#Tech` `#IA` `#Automatisation` `#Python` `#Windows`*  
**Cycle de vie et conservation des conversations Mode IA**  
* **Fonctionnement du lien de partage :** Sur la page d'accueil Google (Mode IA), la création d'un lien fige l'historique sur les serveurs Google et génère une URL publique unique (accessible à quiconque détient l'adresse). À l'ouverture du lien, l'intégralité du texte est réinjectée dans la fenêtre de contexte du modèle.  
* **Durée de rétention et suppression automatique :**  
	* Par défaut, l'activité est purgée après **18 mois** d'inactivité (paramétrable à 3, 18 ou 36 mois).  
	* **Conservation illimitée :** Aller sur **Mon activité Google (`myactivity.google.com`) > Activité dans les applications Gemini > Suppression automatique** et sélectionner **Ne pas supprimer automatiquement l'activité**. Tant que la conversation originale est conservée sur le compte, le lien reste actif indéfiniment.  
* **Gestion manuelle des liens créés :** Sur `gemini.google.com` > **Paramètres (roue crantée) > Vos liens publics**, il est possible de lister et supprimer définitivement chaque lien partagé.  
* **Impact énergétique :** Le stockage texte ne pèse que quelques kilo-octets, mais la relecture complète de longs historiques mobilise fortement la mémoire vive et l'énergie des TPU (atténuée par le *Context Caching*).  
**Routine d'automatisation périodique (Maintien d'activité des liens)**  
* **Option 1 : Script Python (`requests`) :**  
```  
import requests  
 import time  
   
 LIENS_GEMINI = [  
     "https://g.co/votre_lien_1",  
     "https://g.co/votre_lien_2",  
 ]  
   
 def rafraichir_liens():  
     print(f"--- Démarrage de la routine à {time.strftime('%Y-%m-%d %H:%M:%S')} ---")  
     for url in LIENS_GEMINI:  
         try:  
             response = requests.get(url, timeout=10)  
             if response.status_code == 200:  
                 print(f"OK : {url}")  
             else:  
                 print(f"Code {response.status_code} pour : {url}")  
         except Exception as e:  
             print(f"Erreur de connexion pour {url} : {e}")  
   
 if __name__ == "__main__":  
     rafraichir_liens()  
   
```  
* **Option 2 : Script Batch Windows (`.bat`) + Planificateur de tâches :**  
```  
@echo off  
 start "" "https://g.co/votre_lien_1"  
 start "" "https://g.co/votre_lien_2"  
 timeout /t 10  
 taskkill /IM chrome.exe /F  
   
```  
* Enregistrer en `C:\Scripts\routine_gemini.bat` (type *Tous les fichiers*).  
* Ouvrir **Planificateur de tâches > Créer une tâche de base** > Fréquence **Tous les mois** > Action **Démarrer un programme** > Pointer vers le `.bat`.  
* Dans **Propriétés > Conditions**, décocher *Ne démarrer la tâche que si l'ordinateur est alimenté par le secteur* ; dans **Paramètres**, cocher *Exécuter la tâche dès que possible si un démarrage planifié est manqué*.  
**Tarifs et capacités de TheBrain (Formules 2026)**  
* **Version Gratuite :** Gratuite à vie ; création locale illimitée sur ordinateur, mais limitée à **100 Mo** de stockage cloud et **1 000 éléments privés** synchronisés.  
* **Formule Pro Service (Abonnement payant le moins cher) : 15 \$/mois** ou **180 \$/an** (environ **13,39 €/mois**).  
	* **Capacités : 30 Go** de stockage cloud chiffré (AES 256-bit), nombre illimité de pensées (*Thoughts*) privées synchronisées, nombre illimité de Brains et d'appareils synchronisés, accès complet à *Cerebro AI*.  
   


---
**Parents :** [[Public/09_Windows11_aides\|09_Windows11_aides]]