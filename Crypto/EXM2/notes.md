# Multiplication GF(2⁸) : {D2} × {A3}

Décompose le second opérande ($\{A3\}$) en somme de puissances de $2$ (ses bits à $1$), calcule en cascade les décalages `xtime` du premier opérande ($\{D2\}$) — **décalage à gauche de 1 bit, puis $\oplus \{1B\}$ uniquement si le bit sortant (MSB) vaut $1$** — et fais le XOR final des lignes sélectionnées.

- $\{D2\} = (1101\,0010)_2$
    
- $\{A3\} = (1010\,0011)_2 = \{80\} \oplus \{20\} \oplus \{02\} \oplus \{01\}$

- **Calcul des multiplications successives par $\{02\}$ (`xtime`) :**
    
    - $\{01\} \cdot \{D2\} = \mathbf{\{D2\}} = (1101\,0010)_2$
        
    - $\{02\} \cdot \{D2\} = (1010\,0100)_2 \oplus (0001\,1011)_2 = \{A4\} \oplus \{1B\} = \mathbf{\{BF\}}$ _(car $\text{MSB}=1$)_
        
    - $\{04\} \cdot \{D2\} = \text{xtime}(\{BF\}) = \{7E\} \oplus \{1B\} = \{65\}$ _(car $\text{MSB}=1$)_
        
    - $\{08\} \cdot \{D2\} = \text{xtime}(\{65\}) = \{CA\}$ _(car $\text{MSB}=0$)_
        
    - $\{10\} \cdot \{D2\} = \text{xtime}(\{CA\}) = \{94\} \oplus \{1B\} = \{8F\}$ _(car $\text{MSB}=1$)_
        
    - $\{20\} \cdot \{D2\} = \text{xtime}(\{8F\}) = \{1E\} \oplus \{1B\} = \mathbf{\{05\}}$ _(car $\text{MSB}=1$)_
        
    - $\{40\} \cdot \{D2\} = \text{xtime}(\{05\}) = \{0A\}$ _(car $\text{MSB}=0$)_
        
    - $\{80\} \cdot \{D2\} = \text{xtime}(\{0A\}) = \mathbf{\{14\}}$ _(car $\text{MSB}=0$)_
        
- **Somme ($\text{XOR}$) des termes correspondant aux bits à $1$ de $\{A3\}$ :**
    
    $$\begin{array}{rcl} \{D2\} &=& 1101\,0010_2 \\ \oplus \; \{BF\} &=& 1011\,1111_2 \\ \oplus \; \{05\} &=& 0000\,0101_2 \\ \oplus \; \{14\} &=& 0001\,0100_2 \\ \hline \text{Résultat} &=& \mathbf{0111\,1100_2 = \{7C\}} \end{array}$$

# Calcul de $\varphi(n)$
| **Décomposition de n**                          | **Formule de φ(n)**                                 | **Contexte d'examen**                       |
| ----------------------------------------------- | --------------------------------------------------- | ------------------------------------------- |
| $n = p$ ($p$ premier)                           | $\varphi(p) = p - 1$                                | Petit théorème de Fermat                    |
| $n = p \cdot q$ ($p \neq q$ premiers distincts) | $\varphi(p \cdot q) = (p - 1)(q - 1)$               | Module RSA standard                         |
| **$n = p^k$ (puissance d'un même premier)**     | **$\varphi(p^k) = p^k - p^{k-1} = p^{k-1}(p - 1)$** | **Piège classique d'examen (cas de $121$)** |
$$\varphi(121) = \varphi(11^2) = 11^2 - 11^1 = 121 - 11 = \mathbf{110}$$


# Démonstration du petit Théorème de Fermat

Soit $p$ un nombre premier et $a \in \mathbb{Z}$ tel que $p \nmid a$ (donc $\operatorname{pgcd}(a, p) = 1$).

$$S = S' =>  a \cdot (2a) \cdot (3a) \cdots ((p-1)a) \equiv 1 \cdot 2 \cdot 3 \cdots (p-1) \pmod p$$
$$a^{p-1} \cdot (p-1)! \equiv (p-1)! \pmod p$$
$$\mathbf{a^{p-1} \equiv 1 \pmod p} \quad \blacksquare$$
# Montrer que $n = \dfrac{a^{2p} - 1}{a^2 - 1}$ est un entier composé si $p \ge 3$ est impair

Utilise $a^{2p} - 1 = (a^p - 1)(a^p + 1)$ et $a^2 - 1 = (a - 1)(a + 1)$.

$$n = \frac{(a^p - 1)(a^p + 1)}{(a - 1)(a + 1)} = \underbrace{\left(\frac{a^p - 1}{a - 1}\right)}_{A} \times \underbrace{\left(\frac{a^p + 1}{a + 1}\right)}_{B} \ \  \ =>n = A \times B \ \ \ \ d'ou \ n \ est \ composé$$

# Confidentialité vs Signature

1. **Confidentialité (Chiffrement) $\rightarrow$ Clé du RÉCEPTEUR (Bob) :**
    
    - _Logique :_ N'importe qui peut m'écrire, mais **moi seul (Bob)** dois pouvoir lire.

    - **Chiffrer :** Clé **publique** de Bob ($PU_{\text{Bob}}$) $\rightarrow C = M^{e_B} \bmod n_B$. 
    - $C = E(PU_{Bob}, M)$
        
    - **Déchiffrer :** Clé **privée** de Bob ($PR_{\text{Bob}}$) $\rightarrow M = C^{d_B} \bmod n_B$.
    - $M = D(PR_{Bob}, C)$
    
2. **Authentification / Intégrité (Signature) $\rightarrow$ Clé de l'ÉMETTEUR (Alice) :**
    
    - _Logique :_ **Moi seule (Alice)** dois pouvoir produire cette signature, mais tout le monde doit pouvoir la vérifier.
        
    - **Signer :** Clé **privée** d'Alice ($PR_{\text{Alice}}$) $\rightarrow S = M^{d_A} \bmod n_A$ _(ou sur le condensat $H(M)$)_. $S = E(PR_{Alice}, M)$
        
    - $BoB$ **Vérifier :** avec Clé **publique** d'Alice ($PU_{\text{Alice}}$) $\rightarrow M = S^{e_{A}} \bmod n_A$.
    - $M = D(PU_{Alice}, S)$
        
3. **Chiffré ET Signé $\rightarrow$ Règle de l'oignon (On ouvre dans l'ordre inverse de la fermeture) :**
    
    - **Alice (Envoi) :** Elle **signe d'abord** avec sa clé privée ($PR_{\text{Alice}}$), puis **chiffre le tout** avec la clé publique de Bob ($PU_{\text{Bob}}$).
        
    - **Bob (Réception) :** Il **déchiffre d'abord** l'enveloppe externe avec sa clé privée ($PR_{\text{Bob}}$), puis **vérifie la signature** interne avec la clé publique d'Alice ($PU_{\text{Alice}}$).