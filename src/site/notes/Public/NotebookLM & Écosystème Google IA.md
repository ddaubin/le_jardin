---
{"dg-publish":true,"permalink":"/public/notebook-lm-and-ecosysteme-google-ia/","dg-note-properties":{}}
---



**P6 : Maîtrise de NotebookLM & Écosystème Google IA**  
**Fonctionnement & Architecture Cloisonnée (**`pbdd`**)**  
* **Définition :** *NotebookLM* (*Language Model*) est un carnet de notes assisté par IA qui analyse exclusivement les sources fournies par l'utilisateur (sans fouiller le web ouvert), en citant ses sources.  
* **Cloisonnement Mode IA / NotebookLM :**  
	* Les fils envoyés depuis le *Mode IA de Google Search* sont déplacés hors de la liste générale (« Récent ») vers le dossier du carnet (ex. `pbdd`), mais restent hébergés dans l'interface du Mode IA.  
	* Sur `notebooklm.google.com`, l'écran central démarre vide ; pour rendre un fil Search exploitable dans NotebookLM (résumés, croisements avec PDF, podcast audio à deux voix), il faut copier son texte et l'importer via **Ajouter une source > Texte copié** (les URL de partage Google/Gemini sont bloquées à l'importation).  
	* Un fil placé dans un carnet n'est pas figé : il reste modifiable dans le Mode IA, mais toute réouverture via un ancien lien public ou partage crée une branche indépendante qui diverge.  
**Quotas & Capacités (Version Gratuite vs Google AI Pro)**  
* **Nombre de carnets : 100 carnets** max (500 en Pro), hébergés sur un espace cloud dédié n'entamant pas les 15 Go de Google Drive.  
* **Sources par carnet : 50 sources** max (300 en Pro) — PDF entiers, pages web, vidéos YouTube, Google Docs, fichiers audio, et images natives (`.jpg`, `.jpeg`, `.png`, `.webp`).  
* **Taille & longueur par source : 200 Mo** max ou **500 000 mots** (\~1 000 pages) par document ; pas de jauge globale en Go.  
* **Quotas quotidiens (gratuit) : 50 questions/jour** (tous carnets confondus) et **3 résumés audio/jour**.  
* **Astuce d'optimisation :** Regrouper 20 à 30 captures d'écran dans un seul PDF ou Google Docs pour ne consommer qu'**1 seule source** sur 50.  
**Gestion des Liens Publics & Alternatives**  
* **Création / Suppression (Mobile & Web) :** Menu en haut à gauche (3 traits) > appui prolongé sur le fil > *Ajouter à Notebook* / *Créer un lien* / *Supprimer*. Un lien partagé est une photo figée à l'instant T ; il se révoque via *Paramètres / Activité > Vos liens publics*.  
* **Alternatives à URL directe permanente : Perplexity** (`perplexity.ai`), **ChatGPT** (`chatgpt.com`) et **Claude** (`claude.ai`).  
  
---  
   


---
**Parents :** [[Public/09_Windows11_aides\|09_Windows11_aides]]
