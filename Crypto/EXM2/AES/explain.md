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

$\{A3\} = (1010\,0011)_2 = \{80\} \oplus \{20\} \oplus \{02\} \oplus \{01\}$

# La Transformation `SubBytes`

## Étape 1 : Calcul de l'inverse dans $GF(2^8)$ via $m(x)$

L'octet d'entrée $A = (XY)_{16} = (b_7 b_6 b_5 b_4 b_3 b_2 b_1 b_0)_2$ est représenté sous forme d'un polynôme de degré $\le 7$ :

$$A(x) = b_7 x^7 + b_6 x^6 + b_5 x^5 + b_4 x^4 + b_3 x^3 + b_2 x^2 + b_1 x + b_0$$

### Algorithme d'Euclide Étendu

On cherche le polynôme inverse $B(x) = A^{-1}(x)$ satisfaisant l'identité de Bézout :

$$A(x) \cdot B(x) + m(x) \cdot V(x) = 1 \implies A(x) \cdot B(x) \equiv 1 \pmod{m(x)}$$

- **Polynôme irréductible de l'AES :** $m(x) = x^8 + x^4 + x^3 + x + 1$ (soit $\{11B\}_{16}$).
    
- **Cas particulier :** Par convention algébrique AES, l'inverse de l'élément nul est fixé à lui-même : $\{00\}^{-1} = \{00\}$.
    

L'algorithme effectue des divisions polynômiales successives modulo 2 ($\text{XOR}$) pour isoler le reste $1$, fournissant les 8 bits du polynôme inverse $B(x) = b_7 x^7 + \dots + b_0$.

## 2. Étape 2 : Application de la Transformation Affine pour obtenir $S(XY)$

Une fois l'inverse $B(x)$ trouvé, ses bits sont ordonnés du **bit de poids faible $b_0$ (LSB)** au **bit de poids fort $b_7$ (MSB)** pour former un vecteur colonne $b$.

On applique une multiplication par la matrice binaire fixe $M$ (de taille $8 \times 8$), suivie d'une addition ($\text{XOR}$) avec le vecteur constant $c = \{63\}_{16} = (1, 1, 0, 0, 0, 1, 1, 0)^T$ :

$$\begin{pmatrix} b'_0 \\ b'_1 \\ b'_2 \\ b'_3 \\ b'_4 \\ b'_5 \\ b'_6 \\ b'_7 \end{pmatrix} = \begin{pmatrix} 1 & 0 & 0 & 0 & 1 & 1 & 1 & 1 \\ 1 & 1 & 0 & 0 & 0 & 1 & 1 & 1 \\ 1 & 1 & 1 & 0 & 0 & 0 & 1 & 1 \\ 1 & 1 & 1 & 1 & 0 & 0 & 0 & 1 \\ 1 & 1 & 1 & 1 & 1 & 0 & 0 & 0 \\ 0 & 1 & 1 & 1 & 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 & 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 & 1 & 1 & 1 & 1 \end{pmatrix} \begin{pmatrix} b_0 \\ b_1 \\ b_2 \\ b_3 \\ b_4 \\ b_5 \\ b_6 \\ b_7 \end{pmatrix} \oplus \begin{pmatrix} 1 \\ 1 \\ 0 \\ 0 \\ 0 \\ 1 \\ 1 \\ 0 \end{pmatrix}$$

Le résultat $b'$ est reconstitué en octet pour donner la valeur finale **$S(XY) = (b'_7 b'_6 b'_5 b'_4 b'_3 b'_2 b'_1 b'_0)_2$**.

![[Pasted image 20261201231223.png]]

## `ShiftRows`

- **Ligne 0 :** Décalage de **0** position vers la gauche.
    
- **Ligne 1 :** Décalage de **1** position vers la gauche.
    
- **Ligne 2 :** Décalage de **2** positions vers la gauche.
    
- **Ligne 3 :** Décalage de **3** positions vers la gauche.

Ex: 
Soit la séquence d'octets : `2A 64 D5 CA E4 4C AA ED 1F 35 5A 37 94 4E F0 84`

1. Placer en Matrice $4 \times 4$ (colonne par colonne) :
    
    $$\begin{pmatrix} 2A & E4 & 1F & 94 \\ 64 & 4C & 35 & 4E \\ D5 & AA & 5A & F0 \\ CA & ED & 37 & 84 \end{pmatrix}$$
    
2. **Appliquer ShiftRows :**
    
    $$\begin{pmatrix} 2A & E4 & 1F & 94 \\ 4C & 35 & 4E & 64 \\ 5A & F0 & D5 & AA \\ 84 & CA & ED & 37 \end{pmatrix}$$

# `MixColumns`

La transformation `MixColumns` agit colonne par colonne de manière indépendante. Chaque colonne de la matrice d'état est considérée comme un polynôme de degré $< 4$ à coefficients dans $GF(2^8)$, multiplié modulo $x^4 + 1$ par un polynôme fixe $c(x) = \{03\}x^3 + \{01\}x^2 + \{01\}x + \{02\}$.

En termes matriciels, cela revient à multiplier chaque colonne $C = \begin{pmatrix} s_0 \\ s_1 \\ s_2 \\ s_3 \end{pmatrix}$ de l'état par la matrice constante suivante :

$$\begin{pmatrix} s'_0 \\ s'_1 \\ s'_2 \\ s'_3 \end{pmatrix} = \begin{pmatrix} \{02\} & \{03\} & \{01\} & \{01\} \\ \{01\} & \{02\} & \{03\} & \{01\} \\ \{01\} & \{01\} & \{02\} & \{03\} \\ \{03\} & \{01\} & \{01\} & \{02\} \end{pmatrix} \begin{pmatrix} s_0 \\ s_1 \\ s_2 \\ s_3 \end{pmatrix}$$

Ce qui se traduit par le système d'équations algébriques dans $GF(2^8)$ :

$$\begin{cases} s'_0 = (\{02\} \cdot s_0) \oplus (\{03\} \cdot s_1) \oplus s_2 \oplus s_3 \\ s'_1 = s_0 \oplus (\{02\} \cdot s_1) \oplus (\{03\} \cdot s_2) \oplus s_3 \\ s'_2 = s_0 \oplus s_1 \oplus (\{02\} \cdot s_2) \oplus (\{03\} \cdot s_3) \\ s'_3 = (\{03\} \cdot s_0) \oplus s_1 \oplus s_2 \oplus (\{02\} \cdot s_3) \end{cases}$$

EX: $S_{\text{entrée}} = \begin{pmatrix} 87 \\ 6E \\ 46 \\ A6 \end{pmatrix} \  s'_0 = (\{02\} \cdot 87) \;\oplus\; (\{03\} \cdot 6E) \;\oplus\; 46 \;\oplus\; A6$
1. **Calculate $\{02\} \cdot 87$:**
    
    - $87_{16} = 10000111_2$ (MSB = 1 $\implies$ shift left and XOR with $1B_{16}$)
        
    - $(10000111_2 \ll 1) \oplus 00011011_2 = 00001110_2 \oplus 00011011_2 = 00010101_2 = \mathbf{15_{16}}$
        
2. **Calculate $\{03\} \cdot 6E$:**
    
    - $6E_{16} = 01101110_2$ (MSB = 0 $\implies$ simple shift left for $\{02\} \cdot 6E$)
        
    - $\{02\} \cdot 6E = 01101110_2 \ll 1 = 11011100_2 = DC_{16}$
        
    - $\{03\} \cdot 6E = (\{02\} \cdot 6E) \oplus 6E = DC_{16} \oplus 6E_{16} = 11011100_2 \oplus 01101110_2 = 10110010_2 = \mathbf{B2_{16}}$
        
3. **XOR all four terms together:**
    
    $$s'_0 = 15_{16} \;\oplus\; B2_{16} \;\oplus\; 46_{16} \;\oplus\; A6_{16}$$
    
    - $15_{16} \oplus B2_{16} = 00010101_2 \oplus 10110010_2 = 10100111_2 = A7_{16}$
        
    - $A7_{16} \oplus 46_{16} = 10100111_2 \oplus 01000110_2 = 11100001_2 = E1_{16}$
        
    - $E1_{16} \oplus A6_{16} = 11100001_2 \oplus 10100110_2 = 01000111_2 = \mathbf{47_{16}}$
        

Thus, $s'_0 = \mathbf{47_{16}}$
