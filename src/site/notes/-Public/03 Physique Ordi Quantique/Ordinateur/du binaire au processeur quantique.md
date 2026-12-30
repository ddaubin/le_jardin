---
{"dg-publish":true,"permalink":"/public/03-physique-ordi-quantique/ordinateur/du-binaire-au-processeur-quantique/","dg-note-properties":{}}
---

**1. De l'électronique classique au processeur quantique**  
* **L'unité de base :** Passage du **Bit** classique (tension déterministe 0 ou 1) au **Qubit** (circuit supraconducteur refroidi à -273 °C, en état de superposition linéaire ou d'intrication).  
* **Le Langage Machine et l'Assembleur :**  
	* *Classique :* Opcodes (`MOV`, `AND`, `ADD`) agissant sur des registres (`AX`, `BX`) et de la mémoire vive (RAM).  
	* *Quantique :* **OpenQASM** (Open Quantum Assembly Language), traduit en séquences d'impulsions micro-ondes ou laser calibrées. Il n'y a pas de mémoire RAM : les qubits portent le calcul en temps réel jusqu'à l'effondrement lors de la mesure finale.  
* **La Sphère de Bloch (Portes logiques à 1 qubit) :**  
	* Une porte logique est une rotation géométrique de l'état du qubit sur une sphère (Pôle Nord = |0\rangle, Pôle Sud = |1\rangle).  
	* **Porte X (NOT) :** Rotation de 180° (inversion des pôles).  
	* **Porte H (Hadamard) :** Rotation de 90° amenant le qubit sur l'équateur (superposition équiprobable 50 % / 50 %).  
   


---
**Parents :** [[-Public/03 Physique Ordi Quantique/03 Physique Ordi Quantique s\|03 Physique Ordi Quantique s]]
