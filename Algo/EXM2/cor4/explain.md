# la Recherche Locale, Carences et Naissance de la Recherche Tabou (RT)



|**Caractéristique**|**Descente Locale Pure (Hill Climbing)**|**Recherche Tabou (RT)**|
|---|---|---|
|**Sélection du voisin**|Strictement améliorant ($f(s') < f(s)$)|Meilleur voisin non tabou (même dégradant)|
|**Condition d'arrêt**|Premier optimum local rencontré|Limite d'itérations, temps ou stagnation|
|**Gestion de la mémoire**|Amnésique (sans mémoire)|Mémoire à court terme (Liste Taboue FIFO)|
|**Gestion du cyclage**|Vulnérable aux boucles infinies dès qu'on dégrade|Interdiction temporaire des mouvements inverses|

![[Pasted image 20261124115809.png|700]]

## La Liste Taboue

Pour éviter de révisiter les mêmes configurations (cyclage) tout en explorant l'espace d'état, la Recherche Tabou s'appuie sur une mémoire à court terme nommée **Liste Taboue ($T$)**.

- **Pourquoi stocker des mouvements plutôt que des solutions complètes ?**
    
    1. **Taille mémoire** : Enregistrer la totalité des solutions visitées $s$ exige un espace mémoire considérable pour des problèmes complexes.
        
    2. **Capacité de filtrage** : Stocker le mouvement inverse (ex. annuler la permutation $(i, j)$) interdit un ensemble entier de solutions dérivées de cet attribut, ce qui empêche plus efficacement le cyclage tout en consommant une mémoire minime.
        
- **Le dilemme de la durée taboue ($L$ / _Tabu Tenure_)** :
    
    - Si la liste est **trop courte**, le risque de boucler indéfiniment augmente.
        
    - Si la liste est **trop longue**, l'algorithme est sur-contraint et contraint de choisir des voisins très dégradés.
## le Critère d'Aspiration

**Pourquoi le Critère d'Aspiration ?** L'interdiction par mouvement peut être excessive et éliminer de très bonnes solutions jamais visitées. Le **critère d'aspiration** autorise la levée exceptionnelle d'une interdiction taboue si le voisin $s'$ améliore la meilleure solution connue jusqu'alors ($f(s') < f(s^*)$).


###### 2. Formulation Mathématique et Gestion FIFO

La liste taboue $T$ de longueur fixe $L$ est gérée comme une file **FIFO** (First-In, First-Out / Liste circulaire).

- **Mouvement inverse interdit** : Si à l'itération $k$ on effectue le mouvement $m = u \to v$, l'opération inverse $m^{-1} = v \to u$ est injectée dans $T$ et reste taboue pendant $L$ itérations.
    
- **Condition de sélection du voisin $s' \in N(s)$** :
    
    $$\text{Sélectionner } s' = \arg\min_{\tilde{s} \in N(s)} f(\tilde{s}) \quad \text{scd} \quad \left( \tilde{s} \notin T \quad \text{OU} \quad f(\tilde{s}) < f(s^*) \right)$$
    
    _(où $f(\tilde{s}) < f(s^*)$ est le critère d'aspiration par excellence)_.
    

###### 3. Comparaison : Stockage des Solutions vs. Stockage des Mouvements

|**Caractéristique**|**Liste de Solutions Taboues**|**Liste de Mouvements / Attributs Tabous**|
|---|---|---|
|**Empreinte Mémoire**|Élevée ($\mathcal{O}(L \cdot \vert{}s\vert{})$)|Très faible ($\mathcal{O}(L)$)|
|**Effet d'interdiction**|Restreint (interdit uniquement la solution exacte)|Élargi (interdit toutes les solutions partageant l'attribut)|
|**Risque de sur-contrainte**|Nul|Présent $\Rightarrow$ Nécessite un **critère d'aspiration**|
|**Gestion**|File FIFO simple|File FIFO de mouvements inverses|
![[Pasted image 20261201101419.png]]

# **Nombre de voisins 2-opt** :
$$\frac{n(n-3)}{2} \  \ \  \ (n: nbr \ de \ sommet)$$



### Comparaison : Intensification vs. Diversification

| **Caractéristique**    | **Intensification**                                 | **Diversification**                            |
| ---------------------- | --------------------------------------------------- | ---------------------------------------------- |
| **Objectif principal** | Exploiter en profondeur une zone prometteuse        | Explorer de nouvelles régions inconnues        |
| **Type de Mémoire**    | Mémoire à **moyen terme** (durée/stabilité)         | Mémoire à **long terme** (fréquence globale)   |
| **Point de départ**    | Meilleure solution connue $s^*$                     | Solution modifiée avec attributs rares         |
| **Stratégie clé**      | Geler les bons attributs / restreindre le voisinage | Pénaliser la fréquence / sauter hors du bassin |

![[Pasted image 20261207153138.png|986]]