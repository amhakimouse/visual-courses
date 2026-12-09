
Voici le calcul pas à pas de l'**Algorithme d'Euclide Étendu dans $GF(2^8)$** pour trouver l'inverse de $\text{EA}_{16}$ qui donne la valeur **$\text{D7}_{16}$**



On travaille modulo le polynôme irréductible de l'AES :

$$m(x) = x^8 + x^4 + x^3 + x + 1 \quad \Longleftrightarrow \quad (100011011)_2$$

L'octet $\text{EA}_{16} = (11101010)_2$ s'écrit sous forme de polynôme :

$$b(x) = x^7 + x^6 + x^5 + x^3 + x$$

On cherche le polynôme inverse $w(x)$ tel que $m(x) \cdot v(x) + b(x) \cdot w(x) = 1$, ce qui signifie $b(x) \cdot w(x) \equiv 1 \pmod{m(x)}$.

## 🧮 2. Tableau de Synthèse d'Euclide Étendu

|**Étape i**|**Reste ri​(x)**|**Quotient qi​(x)**|**Coefficient wi​(x)=wi−2​⊕qi​⋅wi−1​**|
|---|---|---|---|
|**-1**|$r_{-1} = x^8 + x^4 + x^3 + x + 1$|—|$w_{-1} = 0$|
|**0**|$r_0 = x^7 + x^6 + x^5 + x^3 + x$|—|$w_0 = 1$|
|**1**|$r_1 = x^5 + x^2 + 1$|$q_1 = x + 1$|$w_1 = x + 1$|
|**2**|$r_2 = x^4 + 1$|$q_2 = x^2 + x + 1$|$w_2 = x^3$|
|**3**|$r_3 = x^2 + x + 1$|$q_3 = x$|$w_3 = x^4 + x + 1$|
|**4**|$r_4 = x + 1$|$q_4 = x^2 + x$|$w_4 = x^6 + x^5 + x$|
|**5**|$r_5 = 1$ ($\gcd = 1$)|$q_5 = x$|$w_5 = x^7 + x^6 + x^4 + x^2 + x + 1$|

## 🔍 3. Détail des Calculs Étape par Étape

### 🔹 Étape 1 : Division de $r_{-1}$ par $r_0$

$$\begin{aligned} r_{-1}(x) &= (x+1) \cdot (x^7 + x^6 + x^5 + x^3 + x) + (x^5 + x^2 + 1) \\ \implies q_1(x) &= \mathbf{x + 1}, \quad r_1(x) = \mathbf{x^5 + x^2 + 1} \end{aligned}$$

Calcul de $w_1(x)$ :

$$w_1(x) = w_{-1} \oplus q_1 \cdot w_0 = 0 \oplus (x + 1) \cdot 1 = \mathbf{x + 1}$$

### 🔹 Étape 2 : Division de $r_0$ par $r_1$

Division polynômiale modulo 2 de $(x^7 + x^6 + x^5 + x^3 + x)$ par $(x^5 + x^2 + 1)$ :

1. $x^7 / x^5 = x^2 \implies x^2 (x^5 + x^2 + 1) = x^7 + x^4 + x^2$
    
2. Reste partiel 1 : $(x^7 + x^6 + x^5 + x^3 + x) \oplus (x^7 + x^4 + x^2) = x^6 + x^5 + x^4 + x^3 + x^2 + x$
    
3. $x^6 / x^5 = x \implies x (x^5 + x^2 + 1) = x^6 + x^3 + x$
    
4. Reste partiel 2 : $(x^6 + x^5 + x^4 + x^3 + x^2 + x) \oplus (x^6 + x^3 + x) = x^5 + x^4 + x^2$
    
5. $x^5 / x^5 = 1 \implies 1 (x^5 + x^2 + 1) = x^5 + x^2 + 1$
    
6. Reste final : $(x^5 + x^4 + x^2) \oplus (x^5 + x^2 + 1) = \mathbf{x^4 + 1}$
    

$$\implies q_2(x) = \mathbf{x^2 + x + 1}, \quad r_2(x) = \mathbf{x^4 + 1}$$

Calcul de $w_2(x)$ :

$$q_2(x) \cdot w_1(x) = (x^2 + x + 1)(x + 1) = x^3 + 1$$

$$w_2(x) = w_0 \oplus q_2 \cdot w_1 = 1 \oplus (x^3 + 1) = \mathbf{x^3}$$

### 🔹 Étape 3 : Division de $r_1$ par $r_2$

Division de $(x^5 + x^2 + 1)$ par $(x^4 + 1)$ :

$$\begin{aligned} x^5 + x^2 + 1 &= x \cdot (x^4 + 1) + (x^2 + x + 1) \\ \implies q_3(x) &= \mathbf{x}, \quad r_3(x) = \mathbf{x^2 + x + 1} \end{aligned}$$

Calcul de $w_3(x)$ :

$$w_3(x) = w_1 \oplus q_3 \cdot w_2 = (x + 1) \oplus x \cdot x^3 = \mathbf{x^4 + x + 1}$$

### 🔹 Étape 4 : Division de $r_2$ par $r_3$

Division de $(x^4 + 1)$ par $(x^2 + x + 1)$ :

$$\begin{aligned} x^4 + 1 &= (x^2 + x) \cdot (x^2 + x + 1) + (x + 1) \\ \implies q_4(x) &= \mathbf{x^2 + x}, \quad r_4(x) = \mathbf{x + 1} \end{aligned}$$

Calcul de $w_4(x)$ :

$$q_4(x) \cdot w_3(x) = (x^2 + x)(x^4 + x + 1) = x^6 + x^5 + x^3 + x$$

$$w_4(x) = w_2 \oplus q_4 \cdot w_3 = x^3 \oplus (x^6 + x^5 + x^3 + x) = \mathbf{x^6 + x^5 + x}$$

### 🔹 Étape 5 : Division de $r_3$ par $r_4$

Division de $(x^2 + x + 1)$ par $(x + 1)$ :

$$\begin{aligned} x^2 + x + 1 &= x \cdot (x + 1) + 1 \\ \implies q_5(x) &= \mathbf{x}, \quad r_5(x) = \mathbf{1} \quad (\text{PGCD } = 1 \text{ atteint !})[cite: 2] \end{aligned}$$

Calcul de $w_5(x)$ (Polynôme Inverse) :

$$q_5(x) \cdot w_4(x) = x \cdot (x^6 + x^5 + x) = x^7 + x^6 + x^2$$

$$w_5(x) = w_3 \oplus q_5 \cdot w_4 = (x^4 + x + 1) \oplus (x^7 + x^6 + x^2) = \mathbf{x^7 + x^6 + x^4 + x^2 + x + 1}$$

## 🎯 4. Conversion finale du polynôme $w_5(x)$ en Hexadécimal


- Mots de 4 bits de gauche (MSB) : $(1101)_2 = 13_{10} = \mathbf{D}_{16}$
    
- Mots de 4 bits de droite (LSB) : $(0111)_2 = 7_{10} = \mathbf{7}_{16}$
    

$$\mathbf{w_5(x) = (11010111)_2 = \text{D7}_{16}}$$