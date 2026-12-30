---
{"dg-publish":true,"permalink":"/prive2/aide-memoire/obsidian/stabiliser-menu/","dg-note-properties":{}}
---

2. **Pour que le menu garde sa position de défilement après chaque clic :**

- Ouvrez vos fichiers **src/site/_includes/layouts/index.njk** et **note.njk** sur GitHub (ceux où nous avons mis Umami hier).
- Collez ce bloc juste avant la balise fermante **</body>** tout en bas de chacun des deux fichiers :

html
<script>
  document.addEventListener("DOMContentLoaded", function () {
    const sidebar = document.querySelector(".filetree-sidebar");
    if (!sidebar) return;
    const savedScroll = sessionStorage.getItem("dg-sidebar-scroll");
    if (savedScroll) {
      sidebar.scrollTop = parseInt(savedScroll, 10);
    }
    window.addEventListener("beforeunload", function () {
      sessionStorage.setItem("dg-sidebar-scroll", sidebar.scrollTop);
    });
  });
</script>

Utilisez le code avec précaution.

**Comment empêcher ce bug même quand vous zoomez (correctif définitif)**

Si vous aimez garder un léger zoom sur Chrome ou que votre écran est un peu étroit, il suffit de cibler **.filetree-wrapper** dans votre fichier src/site/styles/custom-style.scss (à la place de .filetree-sidebar que nous avions mis tout en bas) :

scss
/* Force le conteneur du menu (.filetree-wrapper) à rester visible et fixe */
@media (min-width: 800px) {
  .filetree-wrapper {
    display: flex !important;
    position: fixed !important;
    left: 0 !important;
    top: 0 !important;
    height: 100vh !important;
    z-index: 10 !important;
  }
  .filetree-sidebar {
    width: 300px !important;
    transform: none !important;
  }
  .content {
    margin-left: 340px !important;
    max-width: calc(100vw - 380px) !important;
  }
}

**2. Empêcher le menu de remonter tout en haut après chaque clic (JavaScript)**

Pour que la barre de défilement blanche visible dans votre menu garde exactement sa position lorsque vous cliquez sur une note :

1. **Ouvrez vos fichiers src/site/_includes/layouts/index.njk et note.njk** sur GitHub (ceux-là mêmes où nous avons ajouté Umami hier soir).
2. **Collez ce petit script juste avant </body>** (tout en bas du fichier) :

html

<script>

  document.addEventListener("DOMContentLoaded", function () {

    const sidebar = document.querySelector(".filetree-sidebar");

    if (!sidebar) return;

    // Restaure la position sauvegardée

    const savedScroll = sessionStorage.getItem("dg-sidebar-scroll");

    if (savedScroll) {

      sidebar.scrollTop = parseInt(savedScroll, 10);

    }

    // Sauvegarde la position avant de quitter la page

    window.addEventListener("beforeunload", function () {

      sessionStorage.setItem("dg-sidebar-scroll", sidebar.scrollTop);

    });

  });

</script>