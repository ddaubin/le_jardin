---
{"dg-publish":true,"permalink":"/public/03-physique-ordi-quantique/ordinateur/adressage-intrication-controle-relations/","dg-note-properties":{}}
---

**2. Adressage, Intrication et Contrôle des Relations**  
* **Adressage par résonance fréquentielle :** Chaque qubit supraconducteur possède sa propre fréquence de résonance (ex. 4,9 GHz vs 5,1 GHz), à l'image de verres en cristal accordés sur des notes différentes. L'impulsion micro-onde n'affecte que le qubit ciblé, en limitant la diaphonie (*crosstalk*) par des lignes dédiées et des coupleurs.  
* **La Porte CNOT et l'Effet Cross-Resonance :** Deux qubits sont reliés par un bus de couplage. La fréquence de résonance du qubit cible dépend de l'état (0 ou 1) du qubit de contrôle. Un flash calibré sur la fréquence conditionnelle provoque le basculement et crée l'**intrication** (état de Bell : \frac{1}{\sqrt{2}}|00\rangle + \frac{1}{\sqrt{2}}|11\rangle).  
* **Programmer une relation (et non une valeur) :**  
	* On ne force pas un qubit à valoir 0 ou 1 ; on sculpte un entonnoir probabiliste (interférences constructives pour amplifier la bonne solution, destructives pour annuler les fausses pistes).  
	* **Phase Kickback (Remontée de phase) :** Contrairement à la porte classique `XOR` où le flux est unidirectionnel, une modification de phase sur la cible remonte instantanément vers le contrôle.  
   


---
**Parents :** [[-Public/03 Physique Ordi Quantique/03 Physique Ordi Quantique s\|03 Physique Ordi Quantique s]]
