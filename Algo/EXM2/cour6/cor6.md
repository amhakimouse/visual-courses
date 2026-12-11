# Le Problème MCMC (Multichemins sous Contraintes de Capacité)

###### Formulation Mathématique

Soit un graphe non-orienté $G = (V, E)$ :

- $c_e > 0$ : longueur (coût) de l'arête $e \in E$.
    
- $u_e \in \mathbb{N}^*$ : capacité maximale de l'arête $e \in E$.
    
- $C = \{ \{s_k, t_k\} \mid k = 1, \dots, K \}$ : ensemble des $K$ liaisons à relier

Une solution $s = (p_1, p_2, \dots, p_K)$ attribue à chaque liaison $k$ un chemin $p_k$ reliant $s_k$ à $t_k$.

$$\min F_1(s) = \sum_{k=1}^{K} \text{Longueur}(p_k) = \sum_{k=1}^{K} \sum_{e \in p_k} c_e$$

**Sous contraintes de capacité** :

$$\text{charge}(e) = \sum_{k: e \in p_k} 1 \le u_e \quad \forall e \in E$$

![[Pasted image 20261210100030.png|912]]

## Application de la Recherche Tabou (RT) au MCMC

###### Formulation Mathématique & Composantes Clés

- **Représentation de la Solution** : Un $K$-uplet de chemins elementaires $s = (p_1, p_2, \dots, p_K)$.
    
- **Solution Initiale ($s_0$)** : Routage de chaque liaison $k$ sur son plus court chemin individuel dans $G$ sans tenir compte des contraintes de capacité $u_e$.
    
- **Fonction Objectif Pénalisée ($F_2$)** :
    
    $$F_2(s) = F_1(s) + \alpha \cdot D(s)$$
    
    - $F_1(s) = \sum_{k=1}^{K} \text{Longueur}(p_k)$ : Longueur totale cumulée des $K$ chemins.
        
    - $D(s) = \sum_{e \in E} \max(0, \, \text{charge}(e) - u_e)$ : Dépassement total des capacités sur le réseau.
        
    - $\alpha > 0$ : Coefficient de pénalité.
        
- **Structure de Voisinage $N(s)$** : Un voisin $s'$ s'obtient en remplaçant l'itinéraire d'une **seule liaison** $k$ par un nouveau chemin $p'_k$.

    
- **Gestion de la Liste Taboue ($T$)** :
    
    - **Attribut gardé en mémoire** : On interdit de modifier à nouveau l'itinéraire de la liaison $k$.
        
    - **Durée Taboue ($L$)** : Choisie aléatoirement dans l'intervalle $[K/6, K/3]$ itérations.


- **Critères d'Aspiration** (pour lever le statut tabou) :
    
    1. Si $s'$ est **admissible** ($D(s')=0$) et $F_1(s') < F_1^*$ (meilleure solution globale admissible).
        
    2. Si $s'$ est **non-admissible** ($D(s')>0$) et $F_2(s') < F_2^*$ (meilleure solution globale pénalisée).

**Condition d'arrêt**: Temps CPU max ou nombre max d'itérations sans amélioration

![[Pasted image 20261210101152.png|805]]

## Application de la Recherche à Voisinage Variable de Base (RVVB) au MCMC

###### Application de la Recherche à Voisinage Variable de Base (RVVB) au MCMC

###### 1. Définition & Rôle ("Why")

- **Motivation ("Why")** : Sur des instances MCMC complexes, une recherche locale à voisinage fixe risque de se bloquer prématurément dans des minima locaux.
    
- **Principe de la RVVB pour le MCMC** : Pour s'échapper de ces optima locaux, la RVVB fait varier systématiquement le niveau de perturbation en modifiant simultanément $i$ chemins de câbles ($i = 1, \dots, i_{\max}$).
    
- **Gestion de l'infaisabilité** : Comme pour la Recherche Tabou, l'algorithme explore les solutions non-admissibles en utilisant la fonction objectif pénalisée $F_2(s) = F_1(s) + \alpha D(s)$ pour traverser les zones saturees.
    

### 2. Formulation Mathématique & Opérateurs de Voisinage

- **Solution Initiale ($s_0$)** : Chaque câble $k$ est routé sur son plus court chemin individuel dans $G$, sans tenir compte des contraintes de capacité $u_e$.
    
- **Métrique de Distance $\rho(s, s')$** :
    
    $$\rho(s, s') = i \iff s \text{ et } s' \text{ diffèrent en exactement } i \text{ chemins de câbles}$$
    
    Le $i$-ième voisinage est défini par $V_i(s) = \{s' \in S \mid \rho(s, s') = i\}$.
    
- **Opérateur de Modification d'un Chemin $p_k$** :
    
    1. Une arête du chemin courant $p_k$ est retirée du graphe.
        
    2. Toutes les arêtes dont la capacité résiduelle est insuffisante pour le câble $k$ subissent un surcoût pénalisé : $c_e \leftarrow c_e + \alpha$.
        
    3. $p_k$ est remplacé par le nouveau plus court chemin pour le câble $k$ dans ce graphe pénalisé.
        
- **Exploration Partielle** : Dans chaque voisinage $V_i(s)$, l'algorithme ne visite qu'un sous-ensemble de voisins générés aléatoirement. Un changement d'état est accepté uniquement si $F_2(s') < F_2(s)$.


