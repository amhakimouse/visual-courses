L'AES est un algorithme de chiffrement symétrique par bloc non basé sur une structure de Feistel, mais sur un **Réseau de Substitution-Permutation (SPN)**

- **Taille du bloc :** Toujours **128 bits** (16 octets).
    
- **Tailles de clé & Nombre de tours ($N_r$)** :
    
    - **AES-128 :** Clé de 128 bits (16 octets) $\rightarrow \mathbf{N_r = 10 \text{ rondes}}$
        
    - **AES-192 :** Clé de 192 bits (24 octets) $\rightarrow \mathbf{N_r = 12 \text{ rondes}}$
        
    - **AES-256 :** Clé de 256 bits (32 octets) $\rightarrow \mathbf{N_r = 14 \text{ rondes}}$


### Organisation de la Matrice d'État (`State`)

Le message clair de 16 octets $(B_0, B_1, \dots, B_{15})$ est arrangé dans une matrice $4 \times 4$ d'octets. ⚠️ **Attention :** Le remplissage se fait **colonne par colonne (column-major order)** :

$$S = \begin{pmatrix} S_{0,0} & S_{0,1} & S_{0,2} & S_{0,3} \\ S_{1,0} & S_{1,1} & S_{1,2} & S_{1,3} \\ S_{2,0} & S_{2,1} & S_{2,2} & S_{2,3} \\ S_{3,0} & S_{3,1} & S_{3,2} & S_{3,3} \end{pmatrix} = \begin{pmatrix} B_0 & B_4 & B_8 & B_{12} \\ B_1 & B_5 & B_9 & B_{13} \\ B_2 & B_6 & B_{10} & B_{14} \\ B_3 & B_7 & B_{11} & B_{15} \end{pmatrix}$$

![[Pasted image 20261123213421.png]]

## Arithmétique dans le Corps Fini $GF(2^8)$ & Fonction `xtime`

### 1. Représentation Polynômiale

Chaque octet $(b_7 b_6 b_5 b_4 b_3 b_2 b_1 b_0)_2$ représente un polynôme de degré $\le 7$ dans $GF(2^8)$ :

$$b(x) = b_7 x^7 + b_6 x^6 + b_5 x^5 + b_4 x^4 + b_3 x^3 + b_2 x^2 + b_1 x + b_0$$

Exemple : `{57}` en hexadécimal $= (01010111)_2 = x^6 + x^4 + x^2 + x + 1$.

## Arithmétique $GF(2^8)$ & Fonction `xtime`

### 1. Opération de base : Addition et Soustraction

Dans $GF(2^8)$, l'addition et la soustraction sont identiquement la même opération : un **XOR bit à bit ($\oplus$)**. Il n'y a **jamais de retenue**.

$$\text{Exemple : } \{57\} \oplus \{83\}$$

- $\{57\} = 01010111_2$  `(5=0101 , 7=0111)`
    
- $\{83\} = 10000011_2$
    

$$\begin{array}{rl} 01010111_2 \\ \oplus \; 10000011_2 \\ \hline 11010100_2 & = \mathbf{\{D4\}} \end{array}$$

### C'est quoi la "Multiplication par $\{02\}$" (`xtime`) ?

L'octet $\{02\}$ représente le polynôme $P(x) = x = (00000010)_2$. Multiplier un octet $A$ par $\{02\}$ équivaut à **multiplier son polynôme par $x$**.

En binaire, multiplier un nombre par $x$ (ou par 2) revient à **décaler tous ses bits d'un rang vers la gauche** (`<< 1`).

#### Le problème du débordement :

Un octet ne contient que 8 bits (du bit $b_0$ au bit $b_7$).

- Si le bit le plus à gauche ($b_7$, appelé **MSB**) vaut **0**, le décalage rentre parfaitement dans l'octet.
    
- Si le bit le plus à gauche ($b_7$) vaut **1**, le décalage fait sortir ce bit (débordement $x^8$). Pour rester dans $GF(2^8)$, on réduit modulo le polynôme irréductible de l'AES $m(x) = x^8 + x^4 + x^3 + x + 1$, ce qui équivaut mathématiquement à effectuer un **XOR avec la valeur fixe `{1B}`** ($00011011_2$).

#### Exemple 1 : Sans débordement ($\text{MSB} = 0$)

Calculer **$\{02\} \cdot \{47\}$**

1. Convertir `{47}` en binaire : $01000111_2$.
    
2. Le bit $b_7$ est **0** (le premier chiffre hexa `4` est $< 8$).
    
3. Effectuer un décalage d'un bit vers la gauche :
    
    $$01000111_2 \ll 1 = 10001110_2$$
    
1. Convertir en hexadécimal : $10001110_2 = \mathbf{\{8E\}}$.
#### Exemple 2 : Avec débordement ($\text{MSB} = 1$)

Calculer **$\{02\} \cdot \{87\}$**

1. Convertir `{87}` en binaire : $10000111_2$.
    
2. Le bit $b_7$ est **1** (le premier chiffre hexa `8` est $\ge 8$).
    
3. Décaler vers la gauche (le bit $b_7$ sort, on garde 8 bits) :
    
    $$10000111_2 \ll 1 = 00001110_2 \quad (\text{soit } \{0E\})$$
    
4. Appliquer le XOR avec **`{1B}`** ($00011011_2$) :
    
    $$\begin{array}{rl} 00001110_2 & (\{0E\}) \\ \oplus \; 00011011_2 & (\{1B\}) \\ \hline 00010101_2 & = \mathbf{\{15\}} \end{array}$$
### Multiplication par $\{03\}$
$$\{03\} \cdot A = (\{02\} \oplus \{01\}) \cdot A = \text{xtime}(A) \oplus A$$
# La Transformation `SubBytes`


