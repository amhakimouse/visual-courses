
# Merkle-hellman

### Construction des Clés

1. **Suite Super-Croissante (Clé Privée) :** $S = (s_1, s_2, \dots, s_n)$ où chaque terme est strictement supérieur à la somme des précédents ($\sum_{j=1}^{i-1} s_j < s_i$).
    
2. **Choix des Paramètres :** Un module $M > \sum s_i$ et un multiplicateur, Il faut choisir un entier $A$ tel que $1 \le A < M$ tel que $\operatorname{pgcd}(A, M) = 1$.
    
3. **Clé Publique :** $K_{\text{pub}} = (a_1, a_2, \dots, a_n)$ avec $a_i = (A \cdot s_i) \bmod M$.
    

### Opérations

- **Chiffrement :** Pour un message binaire $m = (m_1, m_2, \dots, m_n)_2$ :
    
    $$C_i = \sum_{j=1}^{n} m_j \cdot a_j$$
    
- **Déchiffrement :**
    
    1. Calcul de l'inverse $A^{-1} \pmod M$.
        
    2. Transformation du cryptogramme : $C' = (A^{-1} \cdot C) \bmod M$.
        
    3. **Résolution gloutonne ($\mathcal{O}(n)$) :** Parcours de la suite $S$ de droite à gauche (du plus grand $s_n$ au plus petit $s_1$) : si $C' \ge s_i$, alors $m_i = 1$ et $C' \leftarrow C' - s_i$, sinon $m_i = 0$.


## Théorie des Nombres pour la Cryptographie

| **Concept**                                | **Énoncé Mathématique**                                                                                                                     | **Utilisation Cryptographique**                                                                                          |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Factorisation Première**                 | $a = \prod p^{a_p}, \quad b = \prod p^{b_p}$                                                                                                | Décomposition unique des entiers. $\operatorname{pgcd}(a, b) = \prod p^{\min(a_p, b_p)}$.                                |
| **Petit Théorème de Fermat**               | $a^{p-1} \equiv 1 \pmod p$ (pour $p$ premier et $\operatorname{pgcd}(a, p)=1$)                                                              | Réduction rapide de puissances mod $p$ et calcul d'inverse $a^{-1} \equiv a^{p-2} \pmod p$.                              |
| **Lemme de Fermat (Preuve par l'absurde)** | $a \cdot i \equiv a \cdot j \pmod P \implies P \mid a(i-j) \implies P \mid (i-j)$, absurde car $0 < \mid i-j \mid < P$.                     | Prouve que la multiplication par $a \bmod P$ permute de façon bijective l'ensemble $\{1, \dots, P-1\}$.                  |
| **Indicatrice d'Euler $\phi(n)$**          | $\phi(p) = p-1$<br><br>  <br><br>$\phi(p \cdot q) = (p-1)(q-1)$                                                                             | Nombre d'entiers $< n$ et premiers avec $n$. Taille du groupe des éléments inversibles mod $n$.                          |
| **Théorème d'Euler**                       | $a^{\phi(n)} \equiv 1 \pmod n$ (si $\operatorname{pgcd}(a, n) = 1$)                                                                         | Généralisation de Fermat à tout module $n$. Permet la réduction d'exposants $a^k \bmod n = a^{k \bmod \phi(n)} \bmod n$. |
| **Tests de Primalité**                     | **Fermat :** Teste $a^{n-1} \equiv 1 \pmod n$.<br><br>  <br><br>**Miller-Rabin :** $n-1 = 2^s \cdot d$, vérifie les racines carrées de $1$. | Algorithmes probabilistes ultra-rapides pour trouver de grands nombres premiers $p$ et $q$.                              |

## Théorème des Restes Chinois (CRT)

### Principe

Permet de résoudre un système de congruences linéaires modulo des nombres premiers entre eux deux à deux :

$$\begin{cases} x \equiv a_1 \pmod{m_1} \\ x \equiv a_2 \pmod{m_2} \\ \vdots \\ x \equiv a_k \pmod{m_k} \end{cases}$$

### Résolution Algorithmique

1. Calcul du produit global : $M = m_1 \times m_2 \times \dots \times m_k$.
    
2. Calcul des termes partiels : $M_i = \frac{M}{m_i}$.
    
3. Calcul des inverses modulaires : $y_i = M_i^{-1} \pmod{m_i}$.
    
4. Solution unique modulo $M$ :
    
    $$x = \left( \sum_{i=1}^{k} a_i \cdot M_i \cdot y_i \right) \bmod M$$

