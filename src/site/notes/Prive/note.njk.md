---
{"dg-publish":true,"permalink":"/prive/note-njk/","dg-note-properties":{}}
---




---

198 lignes
1. [le_jardin](https://github.com/ddaubin/le_jardin/tree/main)
2. /[src](https://github.com/ddaubin/le_jardin/tree/main/src)
3. /[site](https://github.com/ddaubin/le_jardin/tree/main/src/site)
4. /[_includes](https://github.com/ddaubin/le_jardin/tree/main/src/site/_includes)
5. /[layouts](https://github.com/ddaubin/le_jardin/tree/main/src/site/_includes/layouts)

/

# note.njk
à partir de là
---
permalink: "notes/{{ page.fileSlug | slugify }}/"
---
$!DOCTYPE html>
$html lang="{{ meta.mainLanguage }}" style="color-scheme: only {{ meta.baseTheme }}">
  $head>
    $title>{% if title %}{{ title }}{% else %}{{ page.fileSlug }}{% endif %}$/title>
    {%include "components/pageheader.njk"%}
    {% set slotName = "common.head" %}{% include "components/pluginSlot.njk" %}
    {% set slotName = "notes.head" %}{% include "components/pluginSlot.njk" %}
    {% for imp in dynamics.common.head %}
      {% include imp %}
    {% endfor %}
    {% for imp in dynamics.notes.head %}
      {% include imp %}
    {% endfor %}
  $/head>
  $body class="theme-{{meta.baseTheme}} markdown-preview-view markdown-rendered markdown-preview-section {% if settings.dgShowFileTree !== true %}no-filetree{% endif %} {% if settings.dgHomeLink === true and settings.dgShowFileTree !== true %}has-navbar{% endif %} {{meta.bodyClasses}}">
    {%include "components/notegrowthhistory.njk"%}

    {% set regionName = "navigation" %}
    {% set regionFallback = "components/navbar.njk" %}
    {% include "components/pluginRegion.njk" %}

    $main class="content cm-s-obsidian print {{contentClasses}}">
      $header>
        {% if settings.dgShowInlineTitle === true %}
          $h1 data-note-icon="{% if noteIcon %}{{noteIcon}}{% else %}{{meta.noteIconsSettings.default}}{% endif %}">{% if title %}{{ title }}{% else %}{{ page.fileSlug }}{% endif %}$/h1>
        {% endif %}
        $div class="header-meta">
          {% if settings.dgShowTags === true and tags %}
            $div class="header-tags">
              {% for tag in tags %}
                {% if tag != 'gardenEntry' and tag !='note' %}
                  $a class="tag">
                    #{{tag}}
                  $/a>
                {% endif %}
              {% endfor %}
            $/div>
          {% endif %}
        $/div>
      {% set slotName = "common.header" %}{% include "components/pluginSlot.njk" %}
      {% set slotName = "notes.header" %}{% include "components/pluginSlot.njk" %}
      {% for imp in dynamics.common.header %}
        {% include imp %}
      {% endfor %}
      {% for imp in dynamics.notes.header %}
        {% include imp %}
      {% endfor %}
      $/header>
      {% set slotName = "common.beforeContent" %}{% include "components/pluginSlot.njk" %}
      {% set slotName = "notes.beforeContent" %}{% include "components/pluginSlot.njk" %}
      {% for imp in dynamics.common.beforeContent %}
        {% include imp %}
      {% endfor %}
      {% for imp in dynamics.notes.beforeContent %}
        {% include imp %}
      {% endfor %}
      {{ content | hideDataview | taggify | link | resolveMdLinks | safe}}
      {% set slotName = "common.afterContent" %}{% include "components/pluginSlot.njk" %}
      {% set slotName = "notes.afterContent" %}{% include "components/pluginSlot.njk" %}
      {% for imp in dynamics.common.afterContent %}
        {% include imp %}
      {% endfor %}
      {% for imp in dynamics.notes.afterContent %}
        {% include imp %}
      {% endfor %}
$script src="https://giscus.app/client.js"
        data-repo="ddaubin/le_jardin"
        data-repo-id="R_kgDOWM3wJw"
        data-category="Ideas"
        data-category-id="DIC_kwDOWM3wJ84DNR-R"
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="top"
        data-theme="dark_dimmed"
        data-lang="fr"
        data-loading="lazy"
        crossorigin="anonymous"
        async>
$/script>
    $/main>

    {% if settings.dgShowBacklinks === true or settings.dgShowLocalGraph === true or settings.dgShowToc === true or dynamics.sidebar.top.length > 0 or dynamics.sidebar.bottom.length > 0 or plugins.slots["sidebar.top"] or plugins.slots["sidebar.bottom"] %}
      {%include "components/sidebar.njk"%}
    {% endif %}
    {% include "components/floatingActions.njk" %}

    {% include "components/references.njk" %}
    {% set slotName = "common.footer" %}{% include "components/pluginSlot.njk" %}
    {% set slotName = "notes.footer" %}{% include "components/pluginSlot.njk" %}
    {% for imp in dynamics.common.footer %}
      {% include imp %}
    {% endfor %}
    {% for imp in dynamics.notes.footer %}
      {% include imp %}
    {% endfor %}
    {%include "components/lucideIcons.njk"%}
    {% if contentClasses and "canvas-page" in contentClasses %}
      {%include "components/canvasScript.njk"%}
    {% endif %}
    {% include "components/basesScript.njk" %}
    {% include "components/excalidrawScript.njk" %}
$script>
  window.addEventListener("load", () => {
    setTimeout(() => {
      // Cherche le conteneur de la colonne gauche qui possède une barre de défilement
      const leftPanel = document.querySelector('.filetree-sidebar, nav.filetree-sidebar, aside');
      const scrollable = leftPanel && leftPanel.scrollHeight > leftPanel.clientHeight 
        ? leftPanel 
        : Array.from(document.querySelectorAll('nav, aside, div')).find(el => 
            el.getBoundingClientRect().left $ 100 && 
            el.getBoundingClientRect().width > 150 && 
            el.getBoundingClientRect().width $ 450 && 
            el.scrollHeight > el.clientHeight
          );

      if (scrollable) {
        const saved = sessionStorage.getItem('dg_left_scroll');
        if (saved) scrollable.scrollTop = parseInt(saved, 10);

        scrollable.addEventListener('scroll', () => {
          sessionStorage.setItem('dg_left_scroll', scrollable.scrollTop);
        }, { passive: true });
      }
    }, 40);
  });
$/script>
$script>
  document.addEventListener("DOMContentLoaded", () => {
    document.querySelectorAll('iframe[src*="gview"]').forEach(iframe => {
      try {
        const urlObj = new URL(iframe.src);
        const pdfUrl = urlObj.searchParams.get('url');
        if (pdfUrl) {
          const cleanUrl = decodeURIComponent(pdfUrl);
          iframe.src = cleanUrl;

          // Conteneur discret aligné à droite
          const btnContainer = document.createElement('div');
          btnContainer.style.cssText = 'margin: 6px 0; text-align: right;';

          // Lien stylisé en bouton fin et sobre
          const openBtn = document.createElement('a');
          openBtn.href = cleanUrl;
          openBtn.target = '_blank';
          openBtn.rel = 'noopener noreferrer';
          openBtn.textContent = '↗ Ouvrir dans un nouvel onglet';
          openBtn.style.cssText = 'display: inline-block; padding: 3px 10px; background-color: transparent; color: #d4af37; border: 1px solid rgba(212, 175, 55, 0.45); border-radius: 4px; font-size: 0.8em; text-decoration: none; transition: all 0.2s;';

          openBtn.onmouseover = () => {
            openBtn.style.backgroundColor = 'rgba(212, 175, 55, 0.15)';
            openBtn.style.borderColor = '#d4af37';
          };
          openBtn.onmouseout = () => {
            openBtn.style.backgroundColor = 'transparent';
            openBtn.style.borderColor = 'rgba(212, 175, 55, 0.45)';
          };

          btnContainer.appendChild(openBtn);
          iframe.parentNode.insertBefore(btnContainer, iframe);
        }
      } catch (e) {}
    });
  });
$/script>
html
{% if "/prive/" in page.url %}
$div id="verrou-page" style="position:fixed; top:0; left:0; width:100%; height:100%; background:#ffffff; z-index:99999; display:flex; flex-direction:column; align-items:center; justify-content:center; font-family:sans-serif; color:#1e293b;">
  $h2 style="margin-bottom:15px;">🔒 Page protégée$/h2>
  $input type="password" id="saisie-mdp" placeholder="Entrez le mot de passe" style="padding:10px; font-size:16px; border:1px solid #cbd5e1; border-radius:6px; margin-bottom:10px;">
  $button onclick="verifierMdp()" style="padding:10px 20px; font-size:16px; background:#1e293b; color:#ffffff; border:none; border-radius:6px; cursor:pointer;">Ouvrir la page$/button>
  $p id="erreur-mdp" style="color:#dc2626; margin-top:10px; display:none;">Mot de passe incorrect$/p>
  $a href="/" style="margin-top:25px; font-size:14px; color:#64748b; text-decoration:none;">← Retourner à l'accueil du jardin$/a>
$/div>
$script>
  const MOT_DE_PASSE = "************";
  if (sessionStorage.getItem("acces_autorise") === MOT_DE_PASSE) {
    document.getElementById("verrou-page").style.display = "none";
  }
  function verifierMdp() {
    if (document.getElementById("saisie-mdp").value === MOT_DE_PASSE) {
      sessionStorage.setItem("acces_autorise", MOT_DE_PASSE);
      document.getElementById("verrou-page").style.display = "none";
    } else {
      document.getElementById("erreur-mdp").style.display = "block";
    }
  }
  document.getElementById("saisie-mdp").addEventListener("keypress", function(e) {
    if (e.key === "Enter") verifierMdp();
  });
$/script>
{% endif %}
  $/body>
$/html>