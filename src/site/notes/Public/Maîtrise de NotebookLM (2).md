---
{"dg-publish":true,"permalink":"/public/maitrise-de-notebook-lm-2/","dg-note-properties":{}}
---


# Maîtrise de NotebookLM

*Tags : #IA #NotebookLM #Google*

## Architecture & Cloisonnement (`pbdd`)
* **Principe :** Carnet de notes (*Language Model*) qui analyse uniquement les sources fournies par l'utilisateur sans fouiller le web ouvert.
* **Cloisonnement Mode IA / NotebookLM :**
	* Les fils envoyés depuis le *Mode IA de Google Search* sont déplacés hors de la liste « Récent » vers le dossier du carnet (ex. `pbdd`), mais restent hébergés dans le Mode IA.
	* Sur [NotebookLM](https://notebooklm.google.com), pour rendre un fil Search exploitable (résumés, podcast audio à deux voix), il faut copier son texte et l'importer via **Ajouter une source > Texte copié** (les URL de partage Google sont bloquées).
	* Un fil placé dans un carnet reste modifiable dans le Mode IA, mais toute réouverture via un ancien lien crée une branche indépendante.

## Quotas (Gratuit vs Google AI Pro)
* **Carnets :** **100 carnets** max (500 en Pro), sur un cloud dédié n'entamant pas les 15 Go de Google Drive.
* **Sources par carnet :** **50 sources** max (300 en Pro) — PDF, pages web, YouTube, Google Docs, audio, images (`.jpg`, `.png`, `.webp`).
* **Taille max :** **200 Mo** ou **500 000 mots** (~1 000 pages) par source.
* **Quotas quotidiens (gratuit) :** **50 questions/jour** et **3 résumés audio/jour**.
* **Astuce :** Regrouper 20 à 30 captures d'écran dans un seul PDF pour ne consommer qu'**1 source** sur 50.

## Liens Publics & Alternatives
* **Révocation :** *Paramètres / Activité > Vos liens publics*. Un lien partagé est une photo figée à l'instant T.
* **Alternatives à URL directe :** [Perplexity](https://www.perplexity.ai), [ChatGPT](https://chatgpt.com), [Claude](https://claude.ai).

## Connexions
* Retour au sommaire : [Lot_NotebookLM_et_Laurent_Simons](brain://mrc6yJUhwUO3DJVriPJRtg)
* Voir aussi : [[Public/Pérennité et Sauvegarde TheBrain\|Pérennité et Sauvegarde TheBrain]]
