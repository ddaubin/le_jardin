---
{"dg-publish":true,"permalink":"/prive/09-windows11-aides/01-obsidian/guide-obsidian/","dg-note-properties":{}}
---


# Aide-mémoire : Chaîne PDF → Markdown → Obsidian → GitHub → Vercel

Synthèse des seules commandes validées et fonctionnelles sur votre poste Windows (disque D:), avec leur rôle exact.

1. **Routine courante sur le disque D: (PowerShell ou terminal)**

**Étape 1 — Se placer à la racine du disque D:** À taper en premier à l'ouverture de PowerShell pour travailler dans vos dossiers D:\\PDF\_a\_convertir et D: \\Resultats\_MD.

```
cd D:\
```

**Étape 2A — Convertir un lot de PDF propres (conserve les liens et paragraphes)** Mode recommandé par défaut pour les PDF numériques standard : extrait le texte, les tableaux et les images sans fusionner les paragraphes.

```
docling "D:\PDF_a_convertir" --to md --image-export-mode referenced --output "D:\Resultats_MD"
```

**Étape 2B — Convertir des PDF scannés ou mal ordonnés (mode OCR forcé)** À réserver aux PDF dont la première page manque ou dont les lignes sont mélangées. Utilise le moteur rapidocr (compatible PyTorch).

```
docling "D:\PDF_a_convertir" --to md --force-ocr --ocr-engine rapidocr --image-export-mode referenced --output "D:\Resultats_MD"
```

**Étape 3 — Convertir toutes les images extraites (.png) en .webp** Transforme tous les PNG des sous-dossiers \_artifacts en WebP légers (qualité 82 %), supprime les PNG et met à jour les liens dans les fichiers .md.

```
python D:\convertir_webp.py
```

2. **Scripts de nettoyage et de maintenance (PowerShell)**

**Nettoyer les ligatures typographiques (carrés à la place de ti, fi, fl)** Corrige en une seconde les caractères spéciaux issus de vieux PDF dans tous les fichiers .md de D: \\Resultats\_MD.

```
Get-ChildItem "D:\Resultats_MD\*.md" | ForEach-Object {    (Get-Content $_.FullName -Raw -Encoding UTF8) `
        -replace " ", "ti" `        -replace "ﬁ", "fi" `
        -replace "ﬂ", "fl" |
    Set-Content $_.FullName -Encoding UTF8
}
```

**Recréer le script D:\\convertir\_webp.py (en cas de besoin)** Génère le fichier Python sur D: (ne renvoie aucun message à l'écran quand la création réussit).

```
@'
from pathlib import Path
from PIL import Image
d = Path(r"D:\Resultats_MD")
for p in d.rglob("*.png"):
    Image.open(p).save(p.with_suffix(".webp"), "WEBP", quality=82)    p.unlink()
for m in d.rglob("*.md"):
    texte = m.read_text(encoding="utf-8")
    m.write_text(texte.replace(".png", ".webp"), encoding="utf-8")
print("Termine !")
'@ | Set-Content -Path "D:\convertir_webp.py" -Encoding UTF8
```

3. **Architecture Obsidian → GitHub → Vercel (Digital Garden)**

| **Élément** | **Règle et format exact** |
| --- | --- |
| **Dépôt images GitHub**( `ddaubin/pdf_webp` ) | Dépôt public séparé (limite recommandée : 1 Go par dépôt, 100 Mo max parfichier). Renommer les dossiers et images sans espaces ni accents avantl'envoi. |
| **Format des liens images**(Obsidian & Vercel) | `![nom-image](https://raw.githubusercontent.com/ddaubin/pdf_webp/main/nom-image.webp)`_(Ajouter le nom du sous-dossier après_ `main/` _si l'image est rangée dans unsous-dossier.)_ |
| **Ménage Digital Garden**(Dépôt principal) | Ne modifier que l'intérieur de `src/site/notes/` (ou via le _Publication Center_dans Obsidian). Garder une note avec `dg-home: true` . Ne jamais toucheraux fichiers de configuration à la racine. |
| **Raccourcis Obsidian** | `Ctrl + H` : Rechercher/remplacer dans la note ouverte.`Ctrl + Maj + H` : Rechercher/remplacer dans tout le coffre.`Ctrl + P` : Ouvrir la palette de commandes (Publication Center). |

4. **Commandes d'installation de base (déjà installées sur votre PC)**

Vérifier Python, installer Docling et le moteur RapidOCR (uniquement utiles en cas de réinstallation sur un nouvel ordinateur) :

```
python --version
pip install docling
pip install rapidocr-onnxruntime
```
