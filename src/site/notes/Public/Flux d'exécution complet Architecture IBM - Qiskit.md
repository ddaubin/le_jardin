---
{"dg-publish":true,"permalink":"/public/flux-d-execution-complet-architecture-ibm-qiskit/","dg-note-properties":{}}
---


# Flux d'exécution complet Architecture IBM \- Qiskit

**3. Flux d'exécution complet (Architecture IBM / Qiskit)**  
1. **Code source (PC classique) :** Écriture du circuit en Python via le framework **Qiskit**.  
2. **Compilation Cloud :** Traduction en **OpenQASM** et optimisation selon la topologie physique de la puce visée.  
3. **Interface Classique \rightarrow Quantique :** Des FPGA et convertisseurs numérique-analogique traduisent les opcodes en impulsions micro-ondes (\~5 GHz, quelques nanosecondes).  
4. **Réfrigérateur à dilution :** Descente des signaux par câbles coaxiaux jusqu'à 0,015 Kelvin pour éliminer toute agitation thermique.  
5. **Mesure et Échantillonnage (*Shots*) :** Répétition du circuit 1 000 à 4 000 fois pour obtenir une distribution statistique classique.  
   


---
**Parents :** [[Public/03_Informatique_Quantique_Physique_Fondamentale\|03_Informatique_Quantique_Physique_Fondamentale]]