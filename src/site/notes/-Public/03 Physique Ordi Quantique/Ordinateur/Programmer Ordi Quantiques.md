---
{"dg-publish":true,"permalink":"/public/03-physique-ordi-quantique/ordinateur/programmer-ordi-quantiques/","dg-note-properties":{}}
---

**2. Ingénierie & Programmation des Ordinateurs Quantiques**  
#Quantique #Architecture #Ingénierie  
**Analogie Classique vs Quantique (Pour concepteur de processeurs)**  

| **Concept** |  **Informatique Classique** |  **Informatique Quantique** |  
| **Unité de base** |  Bit déterministe (0 ou 1, tension 0V / 5V) |  Qubit (superposition linéaire sur la Sphère de Bloch) |  
| **Portes logiques** |  `AND`, `OR`, `NOT`, `XOR` (gravées sur silicium) |  Rotations géométriques sans contact (`X`, `H` Hadamard, `CNOT`) |  
| **Mémoire** |  Registres (`AX`, `BX`), Cache, RAM |  Aucune mémoire vive ; le calcul est porté par l'état en temps réel |  
| **Langage bas niveau** |  Langage machine & Assembleur (`MOV`, `ADD`) |  Impulsions micro-ondes / lasers calibrées \& **OpenQASM** |  
| **Fin d'exécution** |  Lecture d'un registre stable |  **Mesure** (effondrement probabiliste en bits classiques 0 ou 1) |  
  
   
**Mécanismes Physiques des Qubits Supraconducteurs (IBM / Google)**  
* **Sphère de Bloch :** Le Pôle Nord représente |0\rangle, le Pôle Sud |1\rangle, et l'Équateur une superposition équilibrée (50 % / 50 %).  
	* **Porte X (NOT) :** Rotation de 180° autour de l'axe horizontal.  
	* **Porte H (Hadamard) :** Rotation de 90° amenant l'état sur l'équateur.  
* **Adressage par Résonance Fréquentielle Unique :** Chaque qubit (circuit LC à jonction Josephson) possède une fréquence propre (ex : 4,9 GHz vs 5,1 GHz). Un flash micro-onde calibré sur 4,9 GHz ne fait résonner que le qubit ciblé sans perturber ses voisins.  
* **Lutte contre la diaphonie (*Crosstalk*) :** Utilisation de lignes coaxiales individuelles (or/niobium) et de bus de couplage dynamiques pour éviter les perturbations parasites entre qubits adjacents.  
* **Porte CNOT & Effet *Cross-Resonance* :** Deux qubits voisins sont reliés par un résonateur de couplage. La fréquence de résonance du qubit cible dépend de l'état (0 ou 1) du qubit de contrôle. Envoyer une impulsion sur la fréquence conditionnelle intrique les deux qubits en un état de Bell (\frac{1}{\sqrt{2}}|00\rangle + \frac{1}{\sqrt{2}}|11\rangle).  
* **Phase Kickback (Remontée de phase) :** Contrairement à une porte `XOR` classique unidirectionnelle, une modification de phase appliquée sur le qubit cible remonte instantanément vers le qubit de contrôle par interférence.  
**Chaîne d'Exécution Complète (Du clavier au cryostat)**  
1. **Code source classique :** Écriture du circuit en Python via **Qiskit** (ex : `circuit.h(0)`, `circuit.cx(0, 1)`, `circuit.measure_all()`).  
2. **Compilation Cloud :** Traduction en assembleur quantique **OpenQASM** et optimisation selon la topologie physique de la puce cible.  
3. **Électronique de contrôle (Température ambiante) :** Des baies **FPGA** et convertisseurs numérique-analogique traduisent les opcodes en impulsions micro-ondes (\~5 GHz, durée de quelques nanosecondes).  
4. **Réfrigérateur à dilution (Cryogénie) :** Descente le long des câbles coaxiaux jusqu'à **0,015 Kelvin** (-273,135 °C, plus froid que le vide intersidéral) pour supprimer tout bruit thermique.  
5. **Interférences & Mesure :** Les portes sculptent l'entonnoir probabiliste (interférences constructives sur la bonne solution, destructives sur les fausses). Une impulsion de lecture rebondit sur un résonateur et remonte vers des amplificateurs cryogéniques.  
6. **Échantillonnage (*Shots*) :** Répétition du cycle 1 000 à 4 000 fois en quelques microsecondes pour établir la distribution statistique finale (JSON/CSV).  
   


---
**Parents :** [[-Public/03 Physique Ordi Quantique/03 Physique Ordi Quantique s\|03 Physique Ordi Quantique s]]
