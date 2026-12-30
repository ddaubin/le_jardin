---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/01-obsidian/guide-obsidian-git-hub-vercel-giscus/","dg-note-properties":{}}
---


# Guide Maître : Obsidian, GitHub, Vercel & Docling

Synthèse nettoyée des commandes, scripts et paramétrages validés (Compte principal : **ddaubin** • Site : **lejardin-omega.vercel.app**)

1. **Windows & PowerShell (Disque D:, Maintenance & Nettoyage)**

**Se placer sur le disque de travail D: :** bascule le terminal PowerShell vers la racine du disque D:.

## `D:`

**Vérifier l'installation de Python :** affiche la version active de Python sur le PC.

```
python --version
```

**Nettoyer les ligatures typographiques ( → ti) :** corrige d'un coup les caractères cassés issus de certains PDF dans un fichier Markdown.

```
(Get-Content "D:\Resultats_MD ichier.md" -Raw -Encoding UTF8) -replace [char]0xF519, "ti" | Set-Content "D:\Resultats_MD ichier.md" -Encoding UTF8
```

**Vider le cache d'accès rapide de l'Explorateur Windows 11 (si figé) :** ouvre le dossier caché à vider (`Ctrl+A` puis `Suppr`, sans risque pour les fichiers).

```
%AppData%\Microsoft\Windows\Recent\AutomaticDestinations
```

**Réparer les fichiers système Windows (Terminal en mode Administrateur) :** vérifie et répare l'image Windows et le disque C:.

```
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
chkdsk C: /f /r
```

2. **Python & Docling (Conversion PDF → Markdown + Images WebP)**

**Installer les outils nécessaires :** installe Docling, le moteur OCR rapide et la bibliothèque d'images Pillow.

```
pip install docling rapidocr-onnxruntime pillow
```

**Conversion Docling standard (recommandée pour PDF natifs) :** préserve les paragraphes, les liens hypertextes et extrait les images.

```
docling "D:\PDF_a_convertir\mon_fichier.pdf" --to md --image-export-mode referenced --output "D:\Resultats_MD"
```

**Conversion Docling avec OCR forcé (pour PDF scannés ou colonnes mal ordonnées) :** relit visuellement les pages avec RapidOCR.

```
docling "D:\PDF_a_convertir\mon_fichier.pdf" --to md --image-export-mode referenced --force-ocr --ocr-engine rapidocr --output "D:\Resultats_MD"
```

**Script Python de conversion automatique PNG/JPG → WebP (**`D:\convertir_webp.py`**) :** convertit les images extraites en WebP léger et met à jour les liens dans le fichier `.md`.

```
import os, glob
from PIL import Image
dossier = r"D:\Resultats_MD"
for chemin_img in glob.glob(os.path.join(dossier, "**", "*.png"), recursive=True):    chemin_webp = os.path.splitext(chemin_img)[0] + ".webp"
    Image.open(chemin_img).save(chemin_webp, "WEBP", quality=85)    os.remove(chemin_img)
for chemin_md in glob.glob(os.path.join(dossier, "*.md")):    with open(chemin_md, "r", encoding="utf-8") as f:
        contenu = f.read()
    contenu = contenu.replace(".png)", ".webp)")
    with open(chemin_md, "w", encoding="utf-8") as f:        f.write(contenu)
```

**Exécuter le script de conversion WebP :** lance le traitement sur tous les fichiers de `D:` `\Resultats_MD`.

```
python D:\convertir_webp.py
```

3. **GitHub (Dépôts, Limites de stockage, Stats & URLs)**

| **Dépôt GitHub (Compteddaubin)** | **Rôle** | **Plafond recommandé** |
| --- | --- | --- |
| **ddaubin/le\_jardin** | Site web Digital Garden déployé sur Vercel +Discussions (Giscus) | 1 Go recommandé (5 Gomax) |
| **ddaubin/pdf\_webp** | Hébergement public des images WebP légères | 1 Go recommandé (5 Gomax) |

- **Consulter la taille occupée sur GitHub :** sur la page d'un dépôt, cliquer sur **Insights** → **Traffic** ou vérifier le poids via **Settings** (ou l'API `https://api.github.com/repos/ddaubin/pdf_webp` à la ligne `"size"` en Ko). Note : supprimer un fichier via l'interface web le retire du site Vercel mais le garde dans l'historique Git.
- **Créer un sous-dossier sur GitHub :** cliquer sur _Add file → Create new file_ et taper `nom-dossier/` `fichier.txt` (le slash / crée le dossier).
- **Déplacer un fichier existant :** ouvrir le fichier → icône crayon (_Edit_) → ajouter `sous-dossier/` devant le nom dans la barre de chemin → _Commit changes_.
- **Anonymat du profil :** _Settings → Emails_ → cocher **Keep my email addresses private**.

**Format exact des URLs d'images à coller dans Obsidian :** lien direct rapide vers le dépôt public `ddaubin/pdf_webp`.

```
![Description](https://raw.githubusercontent.com/ddaubin/pdf_webp/main/nom-image.webp)
```

4. **Obsidian (Modules complémentaires & Paramètres clés)**

- **6 Modules complémentaires actifs :** _Auto Note Mover_ (classement auto par tags/propriétés), _BRAT_ (installation de versions bêta), _Clear Unused Images_ (nettoyage des images orphelines), _Dataview_ (listes dynamiques), _Digital Garden_ (publication vers GitHub/Vercel), _Image Converter_ (conversion/ redimensionnement local).

<div></div>

- **Paramètres de liaison Digital Garden :** renseigner _GitHub Repo Name_ (`le_jardin`), _GitHub_ _Username_ (`ddaubin`) et le _GitHub Token_.
- **Propriétés YAML obligatoires en tête de fiche :** `dg-publish: true` (pour publier la note) et `dg-` `home: true` (sur la fiche d'accueil uniquement).
- **Mise à jour du thème Digital Garden :** dans _Paramètres → Digital Garden_, cliquer sur **Update site** **template** puis valider la _Pull Request_ sur GitHub (**Merge pull request**). Attention : réappliquer ensuite les 3 scripts ci-dessous dans `note.njk` et `index.njk`.
- **Liens et Rétroliens :** activer _Fichiers et liens → Mettre à jour automatiquement les liens internes_ et _Modules principaux → Rétroliens → Rétroliens dans le document_.

**Lister automatiquement les fiches enfants dans une fiche parente (Dataview) :** insérer au bas de la fiche parente (activer _Enable Dataview_ dans Digital Garden).

```
```dataviewLIST
FROM [[]]
SORT file.name ASC
```
```

**Afficher et centrer une image à 500 px dans Obsidian et Vercel :**

```
<p align="center">
  <img src="https://raw.githubusercontent.com/ddaubin/pdf_webp/main/entete.webp" width="500" alt="Entete" />
</p>
```

5. **Vercel / Digital Garden : Les 3 scripts à conserver (**`note.njk` **&** `index.njk`**)**

**Emplacement dans le dépôt** `ddaubin/le_jardin` **:** fichiers `src/site/_includes/layouts/note.njk` et `src/site/_includes/layouts/index.njk`. 

**Bloc A — Commentaires Giscus (à coller juste AVANT** `</main>` **dans** `note.njk` **et** `index.njk`**) :**

```
<div class="giscus-wrapper" style="margin-top: 3rem; max-width: 100%;">  <script src="https://giscus.app/client.js"
          data-repo="ddaubin/le_jardin"          data-repo-id="R_kgDOWM3wJw"
          data-category="Ideas"
          data-category-id="DIC_kwDOWM3wJ84DNR-R"
          data-mapping="pathname"          data-strict="0"
          data-reactions-enabled="1"          data-emit-metadata="0"
          data-input-position="top"          data-theme="dark_dimmed"
          data-lang="fr"
          data-loading="lazy"
          crossorigin="anonymous"          async>
  </script></div>
```

### Bloc B — Maintien de la position du menu de gauche (à coller juste AVANT \</body\> dans note.njk et index.njk) :

\<script\> window.addEventListener("load", () =\> {

 setTimeout(() =\> { const leftPanel = document.querySelector('.filetree-sidebar, nav.filetree-sidebar, aside'); const scrollable = leftPanel && leftPanel.scrollHeight \> leftPanel.clientHeight ? leftPanel 

 : Array.from(document.querySelectorAll('nav, aside, div')).find(el =\> el.getBoundingClientRect().left \< 100 && 

 el.getBoundingClientRect().width \> 150 && el.getBoundingClientRect().width \< 450 && el.scrollHeight \> el.clientHeight

 ); if (scrollable) {

 const saved = sessionStorage.getItem('dg\_left\_scroll'); if (saved) scrollable.scrollTop = parseInt(saved, 10); scrollable.addEventListener('scroll', () =\> {

 sessionStorage.setItem('dg\_left\_scroll', scrollable.scrollTop); }, { passive: true });

 } }, 150);

 }); \</script\>

### Bloc C — Lecteur PDF natif + bouton discret « Ouvrir dans un nouvel onglet » (à coller juste AVANT \</body\> dans note.njk) :

\<script\> document.addEventListener("DOMContentLoaded", () =\> { document.querySelectorAll('iframe\[src\*="gview"\]').forEach(iframe =\> { try {

 const urlObj = new URL(iframe.src); const pdfUrl = urlObj.searchParams.get('url'); if (pdfUrl) {

 const cleanUrl = decodeURIComponent(pdfUrl); iframe.src = cleanUrl;

 const btnContainer = document.createElement('div'); btnContainer.style.cssText = 'margin: 6px 0; text-align: right;'; const openBtn = document.createElement('a'); openBtn.href = cleanUrl;

 openBtn.target = '\_blank'; openBtn.rel = 'noopener noreferrer';

 openBtn.textContent = '↗ Ouvrir dans un nouvel onglet'; openBtn.style.cssText = 'display: inline-block; padding: 3px 10px; background-color: transparent; color: #d4af37; border: 1px solid rgba(212, 175, 55, 0.45); border-radius: 4px; font- size: 0.8em; text-decoration: none; transition: all 0.2s;'; openBtn.onmouseover = () =\> {

 openBtn.style.backgroundColor = 'rgba(212, 175, 55, 0.15)'; openBtn.style.borderColor = '#d4af37';

 }; openBtn.onmouseout = () =\> {

 openBtn.style.backgroundColor = 'transparent'; openBtn.style.borderColor = 'rgba(212, 175, 55, 0.45)'; };

 btnContainer.appendChild(openBtn); iframe.parentNode.insertBefore(btnContainer, iframe); }

 } catch (e) {} });

 }); \</script\>
