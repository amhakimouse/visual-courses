# De la Recherche Locale (RL) à la Descente à Voisinages Variables (DVV)

**Recherche Locale Classique (RL)** : Explore un seul voisinage $N(S)$ à partir d'une solution $S$ et s'arrête dès qu'elle rencontre le premier optimum local (où aucun voisin dans $N(S)$ n'améliore la fonction objectif).

- **Le problème ("Why")** : Un minimum local par rapport à une structure de voisinage $N^1$ n'est pas nécessairement un minimum local par rapport à une autre structure de voisinage $N^2$. La RL classique bloque inutilement car elle s'en tient à un seul type de transformation.
    
- **La Descente à Voisinages Variables (DVV / VND)** : Enchaîne séquentiellement plusieurs structures de voisinage $N^1, N^2, \dots, N^T$. Lorsqu'un optimum local est atteint dans $N^t$, au lieu de stopper la recherche, DVV passe au voisinage suivant $N^{t+1}$ pour tenter de débloquer la situation. Si une amélioration est trouvée dans $N^{t+1}$, l'algorithme réinitialise l'exploration et revient immédiatement au premier voisinage $N^1$.

###### Comparaison : Recherche Locale (RL) vs Descente à Voisinages Variables (DVV)

| **Caractéristique**       | **Recherche Locale (RL)**         | **Descente à Voisinages Variables (DVV)**           |
| ------------------------- | --------------------------------- | --------------------------------------------------- |
| **Nombre de Voisinages**  | 1 seul voisinage $N(S)$           | $T$ voisinages ordonnés $N^1, N^2, \dots, N^T$      |
| **Point d'arrêt**         | Premier optimum local dans $N(S)$ | Minimum local commun à **tous** les $T$ voisinages  |
| **Ordre d'exploration**   | Fixe sur une seule transformation | Du voisinage le plus simple/rapide au plus complexe |
| **Qualité des solutions** | Souvent bloquée prématurément     | Nettement supérieure à la RL simple                 |
| **Coût en temps**         | Très rapide                       | Plus coûteux (explore plusieurs voisinages)         |
![[Pasted image 20261207162051.png|1017]]

## La Métaheuristique RVV de Base (RVVB)


- **Limites de la DVV classique** : La Descente à Voisinages Variables (DVV) est purement déterministe. Elle s'arrête inévitablement dès qu'elle atteint un optimum local commun à l'ensemble de ses voisinages $\mathcal{N}$.
    
- **Le rôle de la RVV de base (RVVB)** : Pour franchir les barrières entre les bassins d'attraction et s'échapper des optima locaux profonds, la RVVB introduit un principe stochastique clé : la **perturbation** (ou _shaking_).
    
- **Pourquoi coupler Perturbation et Recherche Locale ?** :
    
    1. La **Perturbation** force l'exploration stochastique de régions de plus en plus éloignées de la solution courante (mécanisme de **diversification**).
        
    2. La **Recherche Locale** ramène immédiatement la solution perturbée au fond de son nouveau bassin d'attraction (mécanisme d'**intensification**).
### Structure des Mécanismes : Perturbation vs Recherche Locale

| **Composante**             | **Type de Mouvement**               | **Rôle Algorithmique**                          | **Condition de Mise à Jour de kkk**                 |
| -------------------------- | ----------------------------------- | ----------------------------------------------- | --------------------------------------------------- |
| **Perturbation (Shaking)** | Choix **aléatoire** dans $N_k(S^*)$ | Diversification (Saut vers une région distante) | Augmente $k \leftarrow k+1$ si pas d'amélioration   |
| **Recherche Locale**       | Choix **déterministe** (Descente)   | Intensification (Trouve l'optimum du bassin)    | N/A                                                 |
| **Bascule de Voisinage**   | Décision d'acceptation de $S'$      | Équilibre Exploration / Exploitation            | Réinitialise $k \leftarrow 1$ si $S'$ est meilleure |


![[Pasted image 20261207163808.png|967]]

## RVV Générale - RVVG, RVV Réduite - RVVR

- **RVV Générale (RVVG / General VNS)** : Dans la RVV de base (RVVB), la phase d'exploitation repose sur une recherche locale simple utilisant un seul voisinage. La RVVG remplace cette recherche locale simple par la **Descente à Voisinages Variables (DVV)**. Ce couplage permet une intensification maximale au fond de chaque bassin d'attraction en combinant la puissance de la DVV avec la diversification stochastique de la perturbation.
    
- **RVV Réduite (RVVR / Reduced VNS)** : Pour les instances de très grande taille où la recherche locale devient prohibitivement coûteuse en temps de calcul, la RVVR **supprime complètement la phase de recherche locale**. La recherche est guidée uniquement par des perturbations stochastiques successives de tailles variables $k \in \{1, \dots, k_{max}\}$, jouant simultanément le rôle d'exploration stochastique et de diversification.

###### Comparaison : RVVB vs RVVG vs RVVR

|**Caractéristique**|**RVV de Base (RVVB)**|**RVV Générale (RVVG)**|**RVV Réduite (RVVR)**|
|---|---|---|---|
|**Phase d'Intensification**|Recherche Locale simple|Descente à Voisinages Variables (DVV)|Aucune (Pas de RL)|
|**Rôle de la Perturbation**|Diversification|Diversification|Diversification + Exploration stochastique|
|**Temps de Calcul / Iter.**|Modéré|Élevé (Explore $T$ voisinages en DVV)|Très faible (Évaluation directe de $S'$)|
|**Complexité Algorithmique**|Intermédiaire|La plus élaborée|La plus simple|
|**Taille d'Instance Cible**|Moyenne à Grande|Moyenne (Haute précision visée)|Très Grande / Fortes contraintes de temps|
![[Pasted image 20261207164409.png]]