---
{"dg-publish":true,"permalink":"/public/03-physique-ordi-quantique/ordinateur/porte-logique-et-localisation/","dg-note-properties":{}}
---

-=- J'ai du mal a me représenter 2 choses
-=- **1 une porte logique quantique** 
-=- **2 la localisation visée par l onde.**
-=- C’est tout à fait normal : notre intuition logique, forgée par des décennies d’informatique classique où tout est soit ouvert, soit fermé, est ici bousculée.
-=- Puisque vous avez conçu des processeurs, oubliez un instant le courant électrique qui traverse un transistor. Pour vous représenter ces deux concepts, il faut changer de modèle mental et imaginer de la **géométrie** et de la **résonance**.
-=-  
-=- **1. Comment se représenter une Porte Logique Quantique ?**
-=- En informatique classique, une porte (AND, NOT) prend des tensions électriques en entrée (0V ou 5V) et recrache une tension en sortie.
-=- En quantique, une porte logique n'est pas un composant gravé sur le silicium que l'information traverse. Le qubit reste fixe. **La porte logique est une action physique externe qui modifie l'état géométrique du qubit.**
-=- **L'analogie de la Sphère (La sphère de Bloch)**
-=- Imaginez qu'un qubit est une **sphère** (un globe terrestre) :
* Le **Pôle Nord** représente l'état 
* Le **Pôle Sud** représente l'état 
* Tout point à la surface de la sphère (l'équateur, les tropiques) représente un état de **superposition** (une combinaison de 0 et de 1).
-=- Dans cette représentation, **une porte logique quantique est une rotation géométrique de la sphère.**
* **La Porte NOT (appelée porte X) :** C'est une rotation de 180° autour de l'axe horizontal. Si le qubit est au Pôle Nord (0), il bascule au Pôle Sud (1). C'est l'équivalent parfait de votre inverseur classique.
* **La Porte Hadamard (porte H) :** C'est une rotation de 90°. Elle prend le qubit au Pôle Nord (0) et l'amène pile sur **l'Équateur**. À cet endroit, le qubit n'est ni en haut ni en bas : il est dans une superposition parfaite (50% de chance d'être 0, 50% de chance d'être 1 si on le mesure).
-=- **Physiquement, comment fait-on cette rotation ?** On envoie un flash de micro-ondes (ou un laser) d'une fréquence, d'une puissance et d'une durée ultra-précises. Envoyer une porte Hadamard, c'est envoyer une impulsion micro-onde calibrée pour faire tourner l'état du qubit de 90°.
-=-  
-=- **2. Comment se représenter "la localisation visée par l'onde" ?**
-=- Quand on parle "d'onde" en informatique quantique, il ne s'agit pas d'une onde radio qui voyage dans l'espace pour chercher une antenne. L'onde, c'est **l'état mathématique interne du processeur**, et sa "localisation" est un **espace de probabilités**.
-=- **L'analogie du Piano et des Accords**
-=- Imaginez que votre processeur quantique (disons de 3 qubits) est un piano magique.
-=- Avec 3 bits classiques, vous ne pouvez stocker qu'**un seul nombre** à la fois entre 0 et 7 (par exemple 101, qui fait 5). Vous appuyez sur une seule touche du piano.
-=- Avec 3 qubits en état de superposition, le processeur contient **les 8 combinaisons simultanément**. Vous jouez un **accord** de 8 notes en même temps.
-=- L'onde, c'est la vibration globale de cet accord. "Viser" avec l'onde ne signifie pas cibler un endroit géographique dans la puce, mais **ajuster le volume de chaque note dans l'accord**.
* Au début du calcul, toutes les notes (toutes les solutions possibles) résonnent au même volume.
* Pendant le calcul, vos portes quantiques vont faire interagir les notes entre elles. C'est le phénomène d'**interférence**.
* Le but de l'algorithme est de faire en sorte que les fausses pistes s'annulent entre elles (comme des écouteurs à réduction de bruit active : une crête d'onde classique rencontre un creux et le son s'éteint).
* À l'inverse, la bonne réponse (la note recherchée) va s'additionner avec les autres ondes pour devenir **extrêmement forte**.
-=- **Où est la "localisation" à la fin ?**
-=- La "localisation visée", c'est la **crête de probabilité la plus haute**.
-=- Quand le calcul est fini, on effectue la "mesure" : l'accord de piano s'arrête net et **une seule note classique résonne**. Comme vous avez configuré vos portes pour amplifier la bonne réponse, c'est elle qui a 99% de chances d'apparaître lors de la lecture.
-=- En résumé : la porte est une **impulsion physique** qui fait tourner un état géométrique, et l'onde est une **vibration de probabilités** dont on modifie la forme pour faire émerger la solution.
-=- Est-ce que cette image géométrique de la sphère et de l'accord de piano vous aide à faire le lien avec l'électricité de vos anciens processeurs, ou souhaitez-vous qu'on détaille comment deux qubits se lient entre eux (l'intrication) ?


---
**Parents :** [[-Public/03 Physique Ordi Quantique/03 Physique Ordi Quantique s\|03 Physique Ordi Quantique s]]
**Enfants :** [[-Public/03 Physique Ordi Quantique/Ordinateur/Une Seule Particule\|Une Seule Particule]]
