---
{"dg-publish":true,"permalink":"/public/03-physique-ordi-quantique/ordinateur/quantique-ibm/","dg-note-properties":{}}
---

Dans ma jeunesse j’ai construit des processeurs que j’ai programmé en langage machine et assembleur. Je viens de lire un compte rendu sur les progrès d’IBM en informatique quantique. Comment programme-t-on un ordinateur quantique.
-=- Votre expérience avec le langage machine, les registres et l'assembleur classique vous donne d'ailleurs d'excellentes fondations pour comprendre cette transition.
-=- Pour faire simple : **on ne programme pas un ordinateur quantique de manière autonome, mais via un ordinateur classique qui lui envoie des instructions sous forme de circuits de portes logiques quantiques.**
-=- Voici comment se traduit l'équivalent du "langage machine" et de "l'assembleur" dans le monde quantique.
-=-  
-=- **1. Le niveau physique (Votre "Langage Machine")**
-=- Dans un processeur classique (x86, 6502, 8086), le langage machine est une suite de 0 et de 1 qui activent des transistors pour manipuler des bits de données stables. 
-=- Dans un processeur quantique (comme ceux d'IBM), **il n'y a pas de mémoire vive (RAM) ni de registres de stockage**. L'information physique est portée par des **qubits** (par exemple, des circuits supraconducteurs maintenus à -273 °C). 
* Le langage machine quantique n'est pas un code binaire rigide. C'est **une séquence d'impulsions physiques** (généralement des micro-ondes ou des lasers calibrés au millième de degré). 
* Ces impulsions modifient l'état physique du qubit pour le mettre en état de **superposition** (être à la fois 0 et 1) ou d'**intrication** (lier son état à un autre qubit). 
-=- **2. Le niveau intermédiaire (Votre "Assembleur")**
-=- En informatique classique, l'assembleur utilise des opcodes comme MOV, AND ou ADD pour manipuler les registres. En informatique quantique, l'équivalent s'appelle un **circuit quantique** composé de **portes logiques quantiques**. 
-=- Il existe un langage standard de type assembleur appelé [OpenQASM](https://openqasm.com/) (Open Quantum Assembly Language), fortement soutenu par IBM. Au lieu de manipuler des octets, on applique des transformations géométriques et probabilistes aux qubits.
-=- Voici une comparaison directe pour faire le pont avec vos connaissances :
|-=- **Concept**|-=- **Informatique Classique (Votre univers)**|-=- **Informatique Quantique**|:(table="column-widths:-1,0,0,0"):
|-=- **Unité de base**|-=- Bit (0 ou 1, stable et déterministe)|-=- Qubit (0, 1 ou une superposition linéaire des deux)|
|-=- **Portes Logiques**|-=- AND, OR, NOT, XOR|-=- H (Hadamard pour créer la superposition), CNOT (Intrication conditionnelle), X, Y, Z|
|-=- **Mémoire**|-=- Registres (AX, BX), Cache, RAM|-=- **Aucune**. Les qubits portent le calcul en temps réel et s'effondrent à la fin.|
|-=- **Fin du programme**|-=- Lecture d'un registre ou d'une adresse mémoire|-=- **Mesure** (le système quantique s'effondre en bits classiques 0 ou 1 avec une certaine probabilité).|
-=- ![Image du graphique](/img/user/md-images/37f69516-1c04-533e-bf71-773fedd7cb60.png)
-=- **3. Comment code-t-on concrètement aujourd'hui ?**
-=- Rassurez-vous, on n'écrit plus les impulsions micro-ondes à la main. IBM a développé un framework très populaire appelé **[Qiskit](https://www.ibm.com/fr-fr/think/topics/quantum-computing)**, basé sur le langage **Python**. 
-=- Un programme quantique se déroule ainsi :
1. **On écrit du code classique (Python)** sur son PC pour définir un framework de circuit.
2. **On y injecte des portes quantiques** (ex: *« Applique une porte Hadamard sur le qubit 0 pour le rendre probabiliste »*).
3. **On envoie le script via le Cloud** aux supercalculateurs d'IBM. 
4. Le compilateur traduit ce Python en **OpenQASM** (l'assembleur), puis en **impulsions micro-ondes** physiques envoyées dans le processeur refroidi. 
5. La machine exécute le circuit des milliers de fois (car le résultat est probabiliste), puis vous renvoie un graphique des résultats classiques (des 0 et des 1). 
-=- **La grande différence philosophique**
-=- Dans votre jeunesse, programmer consistait à dicter une suite d'instructions logiques et chronologiques à une flèche d'exécution.
-=- En quantique, vous ne donnez pas d'ordres étape par étape. Vous configurez une **interférence d'ondes de probabilités**. Vous créez un état de départ complexe où toutes les fausses réponses s'annulent mutuellement (interférence destructive) et où la bonne réponse s'amplifie (interférence constructive). Quand on "mesure" à la fin, la bonne réponse apparaît avec un taux de certitude maximal. 
-=- Si la logique derrière ces étapes vous intrigue, nous pouvons regarder ensemble à quoi ressemble un **vrai bloc de code Qiskit (Python)** pour créer une superposition, ou approfondir le rôle d'une **porte logique quantique** par rapport aux portes AND / OR traditionnelles. Qu'en pensez-vous ?
-=-  
-=- L'objectif est d'atteindre une efficacité de 99 % dans les résultats. Pour obtenir des résultats fiables, on utilise la redondance...
-=-  L'ordinateur quantique français enfin prêt ?
-=- La puce photonique est programmée avec des portes logiques où … et le résultat est mesuré par des détecteurs à la sortie de la puc...


---
**Parents :** [[-Public/03 Physique Ordi Quantique/Quantique/_Quantique\|_Quantique]]
