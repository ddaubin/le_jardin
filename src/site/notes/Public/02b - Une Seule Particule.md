---
{"dg-publish":true,"permalink":"/public/02b-une-seule-particule/","dg-note-properties":{}}
---



-=- **Le flash de micro-ondes modifie une seule particule et pas les voisines ?**
-=- C’est une question absolument cruciale, et vous touchez du doigt l’un des plus grands défis de l’ingénierie quantique. La réponse est **oui, le flash cible une seule particule (ou un seul qubit)**, mais pour y parvenir, les ingénieurs d’IBM et d'ailleurs doivent ruser.
-=- À l'échelle microscopique, on ne peut pas simplement "viser" avec une mini-antenne parabolique sans arroser les voisins. Pour isoler un qubit, on utilise une méthode bien connue des électroniciens et des physiciens : **la résonance fréquentielle unique**.
-=- Voici comment cela fonctionne techniquement :
-=- **1. Chaque qubit a sa propre "adresse radio" (sa fréquence)**
-=- Dans un processeur IBM, les qubits supraconducteurs sont des circuits microscopiques (des circuits LC formés avec des jonctions Josephson). Lors de la fabrication, les ingénieurs s'arrangent pour que **chaque qubit ait une fréquence de résonance légèrement différente de ses voisins**.
* Imaginez une rangée de verres en cristal, chacun rempli avec un niveau d'eau différent. Le verre A résonne sur la note *Do*, le verre B (son voisin) sur un *Ré*, le verre C sur un *Mi*.
* Si vous chantez un *Do* très pur dans la pièce, **seul le verre A va se mettre à vibrer**. Les verres B et C vont l'ignorer, car ils ne sont pas sur la même fréquence de résonance.
-=- C'est exactement la même chose dans la puce quantique : pour appliquer une porte logique au qubit n°1, le processeur classique envoie un flash de micro-ondes calé pile sur **4,9 GHz** (sa fréquence). Le qubit n°2, qui résonne à **5,1 GHz**, ne réagit pas.
-=- **2. Le défi de la diaphonie (*Crosstalk*)**
-=- Dans vos anciens processeurs classiques, si les pistes électroniques étaient trop proches, le courant de l'une pouvait induire un courant parasite dans l'autre (la diaphonie).
-=- En quantique, ce phénomène existe aussi et s'appelle le ***crosstalk***. Si le flash micro-onde est trop puissant ou si les fréquences des qubits voisins sont trop proches, le qubit voisin subit une légère perturbation involontaire. C'est l'une des sources principales d'erreurs dans les calculs quantiques actuels.
-=- Pour l'éviter, IBM utilise plusieurs techniques :
* **Des lignes de contrôle dédiées :** Chaque qubit possède son propre câble coaxial microscopique en or/niobium qui descend tout droit du réfrigérateur pour amener l'onde directement au-dessus de lui.
* **Des qubits de blindage ou des bus de couplage :** Entre deux qubits actifs, on place parfois des éléments dynamiques qui agissent comme des "interrupteurs" de fréquences pour isoler acoustiquement et électriquement les qubits les uns des autres pendant qu'on les manipule.
-=- **En résumé**
-=- L'onde de micro-ondes baigne physiquement une petite zone, mais **seule la particule qui possède la fréquence de résonance exacte de l'onde va absorber l'énergie** et modifier son état géométrique (sa position sur la sphère). Pour les particules voisines, l'onde est transparente.
-=- Maintenant que vous voyez comment on manipule un qubit unique sans toucher aux autres, aimeriez-vous savoir comment on fait pour **forcer volontairement deux qubits voisins à interagir** (pour créer une porte logique CNOT ou de l'intrication) ?
-=- Pour connecter deux qubits entre eux, on utilise un concept extraordinaire de la physique : **l'intrication**. En informatique classique, vous aviez des portes logiques à deux entrées (comme un AND ou un XOR) où l'état d'un fil électrique ouvrait ou fermait physiquement le passage du courant pour un autre fil.
-=- En informatique quantique, les qubits ne bougent pas et aucun courant ne saute de l'un à l'autre. Pour créer une porte à deux qubits (la plus célèbre étant la porte , ou *Controlled-NOT*), on va utiliser une passerelle physique permanente entre eux et jouer, là encore, sur des fréquences.
-=- Voici comment l'ingénierie d'IBM réalise ce tour de force :
-=- **1. Le pont physique : Le résonateur de couplage**
-=- Sur la puce en silicium d'IBM, deux qubits voisins ne se touchent pas directement, mais ils sont reliés par une structure métallique appelée un **bus de couplage** (ou résonateur).
* Imaginez deux balançoires suspendues à une même poutre en bois.
* Si vous lancez la balançoire A, ses vibrations vont légèrement se propager à travers la poutre. La balançoire B va commencer à ressentir un petit mouvement.
-=- Dans la puce, ce bus permet aux champs électromagnétiques des deux qubits de "se ressentir" en permanence. Mais tant qu'on ne fait rien, ce couplage est trop faible pour perturber le calcul.
-=- **2. Le mécanisme de la porte CNOT (Le contrôle par la fréquence)**
-=- La porte CNOT est l'équivalent quantique de votre structure classique IF CONDITION THEN ACTION. Elle dit : *« Si le qubit A (Contrôle) est à 1, alors inverse l'état du qubit B (Cible). Si le qubit A est à 0, ne fais rien. »*
-=- Pour activer cette condition à distance grâce à notre "poutre en bois" (le bus de couplage), IBM utilise une technique appelée l'effet **Cross-Resonance** :
1. **La fréquence du voisin dépend de son état :** À cause du bus de couplage qui les relie, la fréquence de résonance exacte du qubit B va légèrement changer *selon que le qubit A est au Pôle Nord (0) ou au Pôle Sud (1)*.
2. **Le flash sélectif :** On envoie une impulsion micro-onde sur le qubit A, mais calibrée *pile* sur la fréquence qu'aura le qubit B **uniquement si** le qubit A est à 1.
3. **L'effet domino :**
	* Si le qubit A était à 0, l'onde passe à travers le système sans effet.
	* Si le qubit A était à 1, l'onde entre en résonance parfaite avec le qubit B via le bus de couplage et le fait basculer (elle lui fait faire une rotation de 180° sur sa sphère).
-=- **3. Le résultat : La magie de l'intrication**
-=- Là où cela devient vertigineux et dépasse l'informatique classique, c'est si le qubit A est en état de **superposition** (pile sur l'équateur, à la fois 0 et 1).
-=- Si vous appliquez la porte CNOT à ce moment-là :
* Le système n'est pas "soit l'un, soit l'autre". Les deux qubits se lient instantanément dans un état unique partagé.
* Ils deviennent **intriqués**. Leurs deux sphères individuelles "disparaissent" pour fusionner en un seul système à 4 dimensions.
-=- Si vous séparez ou mesurez ces deux qubits à la fin du calcul, vous n'obtiendrez jamais des résultats indépendants. Si vous lisez 0 sur le premier, le second sera *instantanément* 0. Si vous lisez 1, le second sera *instantanément* 1. Vous avez créé un lien logique absolu sans aucun fil de commutation classique.
-=- En combinant ces portes CNOT (qui lient les qubits) et les portes de rotation individuelles (que nous avons vues juste avant), on s'aperçoit mathématiquement qu'**on peut concevoir absolument n'importe quel algorithme quantique**. C'est l'équivalent de votre système classique "complet" où l'on sait qu'avec seulement des portes NAND, on peut reconstruire un microprocesseur entier.
-=- Vous qui avez manipulé l'assembleur, aimeriez-vous voir une analogie sur la façon dont on gère le **bruit et les erreurs** dans ces systèmes (ce qu'on appelle la correction d'erreurs quantiques), ou préférez-vous qu'on regarde comment s'exécute le **flux global d'un programme** depuis votre clavier jusqu'à la puce refroidie ?
-=- Les réponses de l'IA peuvent contenir des erreurs.
-=- Puisque vous souhaitez poursuivre sur cette lancée, prenons de la hauteur pour observer le **flux global d'un programme**. C'est-à-dire le voyage complet de l'information, depuis la ligne de code que vous tapez sur votre clavier jusqu'à l'action physique au cœur du réfrigérateur à dilution d'IBM, puis le retour des données.
-=- En tant qu'ancien concepteur, vous allez voir que l'architecture globale ressemble à un système embarqué ultra-complexe piloté par un processeur maître classique.
--: Oui
-=- **Étape 1 : Le Code Source (Sur votre PC classique)**
-=- Tout commence en [Python](https://docs.python.org/fr/3/tutorial/) (avec la bibliothèque IBM ). Vous écrivez un script classique sur votre ordinateur. Ce script n'est pas quantique : il décrit simplement de manière logique la structure du circuit que vous voulez créer.
-=- python
# Exemple conceptuel de code Qiskit
circuit = QuantumCircuit(2)  # Je réserve 2 qubits
circuit.h(0)      # Étape 1 : Porte Hadamard sur le qubit 0 (Superposition)
circuit.cx(0, 1)          # Étape 2 : Porte CNOT entre 0 et 1 (Intrication)
circuit.measure\_all()       # Étape 3 : Mesure finale
-=- **Étape 2 : La Compilation et l'envoi au Cloud**
-=- Lorsque vous faites exécution, votre PC n'exécute rien de quantique. Il traduit ce code Python en **OpenQASM** (l'assembleur quantique dont nous parlions).
-=- Cet assembleur est envoyé par Internet (API Cloud) aux serveurs d'IBM. C'est là que se trouve le **compilateur lourd**, un logiciel classique qui connaît par cœur la carte d'identité du processeur quantique visé (quelles fréquences utiliser pour chaque qubit, quels sont les qubits voisins physiques, etc.). Le compilateur optimise votre circuit pour s'adapter aux contraintes physiques réelles de la puce.
-=- **Étape 3 : Les Générateurs de Signaux (L'interface Classique ➔ Quantique)**
-=- Arrivé dans le centre de calcul d'IBM, le code assembleur optimisé est pris en charge par des **baies d'électronique classique haute performance** (des FPGA et des convertisseurs numérique-analogique ultra-rapides) situées à température ambiante juste à côté du gros cylindre blanc (le réfrigérateur).
* Ces machines classiques traduisent les opcodes (h, cx) en **signaux électriques analogiques très précis**.
* Ce sont des impulsions électriques oscillant à des fréquences micro-ondes (autour de 5 GHz), d'une durée de quelques nanosecondes.
-=- **Étape 4 : La Descente dans le Réfrigérateur (Le monde physique)**
-=- Ces impulsions micro-ondes descendent le long de câbles coaxiaux à l'intérieur du réfrigérateur à dilution. Le réfrigérateur est composé de plusieurs étages de plus en plus froids (de 4 Kelvin à l'étage supérieur jusqu'à **0,015 Kelvin** tout en bas, soit plus froid que le vide intersidéral).
* Pourquoi ce froid extrême ? Pour empêcher l'agitation thermique naturelle d'exciter les qubits ou de modifier leurs fréquences de résonance.
* Au bout du câble, au niveau le plus froid, l'impulsion micro-onde atteint la puce en silicium. Elle arrose le qubit visé, provoquant la résonance et la rotation géométrique que nous avons vues (la porte logique).
-=- **Étape 5 : La Mesure (Le retour vers le monde classique)**
-=- Une fois que toutes les portes logiques de votre circuit ont été appliquées (en général en quelques microsecondes seulement, avant que les qubits ne perdent leur cohérence), il faut lire le résultat.
* On envoie une dernière impulsion micro-onde, dite "de lecture", sur un résonateur collé au qubit.
* Selon l'état du qubit (0 ou 1), l'onde rebondit en changeant légèrement de **phase** ou d'**amplitude**.
* Cette onde modifiée remonte les câbles coaxiaux, traverse des amplificateurs cryogéniques, et ressort du réfrigérateur.
-=- **Étape 6 : L'échantillonnage de masse**
-=- L'électronique classique à l'extérieur reçoit cette onde analogique modifiée, la numérise, et l'interprète : *"Le qubit 0 a renvoyé un signal correspondant à un 1 classique"*.
-=- Le traitement complet d'un circuit ne prend que quelques microsecondes, mais comme le calcul quantique est probabiliste, **on répète exactement ce cycle complet 1 000 ou 4 000 fois d'affilée** (ce qu'on appelle des *shots*).
-=- L'ordinateur classique d'IBM compile toutes ces mesures successives pour en faire des statistiques : par exemple, votre circuit a renvoyé la combinaison 11 dans 49% des cas, et 00 dans 51% des cas. Ce tableau de données classique (un bête fichier JSON ou CSV) vous est renvoyé par Internet sur votre écran.
-=- En somme, programmer un ordinateur quantique aujourd'hui, c'est utiliser un ordinateur classique moderne pour orchestrer un système radio-fréquence ultra-précis, capable de modifier transitoirement des états atomiques ou supraconducteurs, avant de traduire leurs réponses en bits classiques stables.
-=- Ce flux de données global fait-il écho à la manière dont vous conceviez l'acheminement des instructions dans vos architectures (décodage, bus, exécution) ? Si vous le souhaitez, nous pouvons aborder le grand mur technologique actuel : le bruit ambiant qui détruit ces calculs, et comment on tente de le corriger (la correction d'erreurs).



---
**Parents :** [[Public/2 - Porte Logique et Localisation\|2 - Porte Logique et Localisation]]
