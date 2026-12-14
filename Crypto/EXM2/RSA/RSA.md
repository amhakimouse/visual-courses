- **Une clé publique ($PU$ ou $K_{pu}$) :** diffusée librement à tout le monde (dans un annuaire ou un trousseau de clés publiques).
    
- **Une clé privée ($PR$ ou $K_{pr}$) :** conservée secrètement par son propriétaire (impossible à déduire de $PU$).

##### Les Deux Modes de Fonctionnement

Un système à clé publique repose sur **6 ingrédients** : le texte clair ($X$), l'algorithme de chiffrement ($E$), la clé publique ($PU$), la clé privée ($PR$), le texte chiffré ($Y$) et l'algorithme de déchiffrement ($D$). Selon la clé utilisée pour chiffrer, on obtient deux services de sécurité distincts :

| **Mode d'utilisation**   | **Chiffrement (Émetteur)**        | **Déchiffrement (Récepteur)**     | **Service de sécurité garanti**                                                     |
| ------------------------ | --------------------------------- | --------------------------------- | ----------------------------------------------------------------------------------- |
| **(a) Par Clé Publique** | $Y = E(PU_{\text{Récepteur}}, X)$ | $X = D(PR_{\text{Récepteur}}, Y)$ | **Confidentialité** : seul le récepteur possède $PR$ pour lire le message.          |
| **(b) Par Clé Privée**   | $Y = E(PR_{\text{Émetteur}}, X)$  | $X = D(PU_{\text{Émetteur}}, Y)$  | **Authentification (Signature)** : seul l'émetteur a pu produire $Y$ avec son $PR$. |

##### Exemple Pratique Pas à Pas

Supposons que **Bob** veuille envoyer un contrat $M$ à **Alice** en garantissant à la fois **l'authenticité** (ça vient bien de Bob) et la **confidentialité** (seule Alice peut le lire) :

1. **Étape 1 (Signature par Bob) :** Bob applique d'abord sa propre **clé privée** $PR_B$ :
    
    $$S = E(PR_B, M)$$
    
2. **Étape 2 (Chiffrement pour Alice) :** Bob chiffre le résultat $S$ avec la **clé publique d'Alice** $PU_A$ :
    
    $$C = E(PU_A, S) = E\big(PU_A, E(PR_B, M)\big)$$
    
3. **Étape 3 (Réception par Alice) :**
    
    - Alice déchiffre l'enveloppe externe avec sa **clé privée** $PR_A$ : $S = D(PR_A, C)$.
        
    - Alice vérifie la signature avec la **clé publique de Bob** $PU_B$ : $M = D(PU_B, S)$.

![[Pasted image 20261209151506.png|943]]

# L'Algorithme RSA (Génération des Clés, Chiffrement & Déchiffrement)

|**Phase**|**Étape / Formule**|**Règle & Condition**|
|---|---|---|
|**1. Choix premiers**|Choisir deux nombres premiers distincts $p$ et $q$|Gardés strictement secrets|
|**2. Module RSA**|$n = p \times q$|Définit la taille maximale d'un bloc ($M < n$)|
|**3. Indicatrice d'Euler**|$\phi(n) = (p - 1)(q - 1)$|Gardée secrète|
|**4. Exposant public**|Choisir $e$ tel que $\operatorname{pgcd}\big(e, \phi(n)\big) = 1$|$1 < e < \phi(n)$ (souvent petit et premier : $3, 11, 17, 65537$)|
|**5. Exposant privé**|Calculer $d \equiv e^{-1} \pmod{\phi(n)}$|Via Euclide étendu : $e \cdot d \equiv 1 \pmod{\phi(n)}$|
|**6. Paire de clés**|**Clé publique :** $K_{pu} = \{e, n\}$<br><br>  <br><br>**Clé privée :** $K_{pr} = \{d, n\}$|$K_{pu}$ est diffusée ; $K_{pr}$ reste secrète|
|**7. Opérations**|**Chiffrement :** $C = M^e \bmod n$<br><br>  <br><br>**Déchiffrement :** $M = C^d \bmod n$|Valide uniquement si $0 \le M < n$|

## Exemple Complet de la Page 15 : Chiffrer et Déchiffrer `How_are_you?`

###### Étape A : Génération des clés (données de l'exercice 3)

1. **Nombres premiers :** $p = 73$ et $q = 151$.
    
2. **Module $n$ :**
    
    $$n = 73 \times 151 = \mathbf{11023}$$
    
3. **Indicatrice d'Euler $\phi(n)$ :**
    
    $$\phi(11023) = (73 - 1)(151 - 1) = 72 \times 150 = \mathbf{10800}$$
    
4. **Exposant public :** On choisit $e = \mathbf{11}$, car $\operatorname{pgcd}(11, 10800) = 1$.
    
5. **Calcul de l'exposant privé $d = 11^{-1} \bmod 10800$ (Euclide étendu) :**
    
    - $10800 = 981 \times 11 + 9$
        
    - $11 = 1 \times 9 + 2$
        
    - $9 = 4 \times 2 + 1$
        
    - Remontée de Bézout :
        
        $$1 = 9 - 4(11 - 9) = 5 \times 9 - 4 \times 11 = 5(10800 - 981 \times 11) - 4 \times 11 = 5 \times 10800 - 4909 \times 11$$
        
    - On ramène modulo $10800$ :
        
        $$d \equiv -4909 \equiv 10800 - 4909 = \mathbf{5891} \pmod{10800}$$
        
        _(Vérification : $11 \times 5891 = 64801 = 6 \times 10800 + 1 \equiv 1 \pmod{10800}$)._
        

- **Clé publique :** $K_{pu} = \{11, 11023\}$
    
- **Clé privée :** $K_{pr} = \{5891, 11023\}$
    

###### Étape B : Codage du message et découpage en blocs ($P_i < n$)

Le cours utilise une table de codage à **2 chiffres par caractère** (`a=00..z=25`, `A=26..Z=51`, `0..9=52..61`, `_ (espace)=62`, `?=66`) :

- `H`=**33**, `o`=**14**, `w`=**22**, `_`=**62**, `a`=**00**, `r`=**17**, `e`=**04**, `_`=**62**, `y`=**24**, `o`=**14**, `u`=**20**, `?`=**66**
    

**Règle de découpage :** Chaque bloc $P_i$ doit vérifier **$P_i < n$** ($11023$, qui a 5 chiffres). On regroupe donc les chiffres par **blocs de 4 chiffres** (2 caractères par bloc, donc $P_i \le 9999 < 11023$) :

$$\underbrace{3314}_{P_1} \;\; \underbrace{2262}_{P_2} \;\; \underbrace{0017}_{P_3} \;\; \underbrace{0462}_{P_4} \;\; \underbrace{2414}_{P_5} \;\; \underbrace{2066}_{P_6}$$

###### Étape C : Détail du calcul d'exponentiation rapide pour $C_1 = 3314^{11} \bmod 11023$

Pour calculer $3314^{11} \bmod 11023$ sans calculatrice scientifique géante, on décompose l'exposant en binaire : **$11 = 8 + 2 + 1 = 2^3 + 2^1 + 2^0$** :

1. $3314^1 \equiv \mathbf{3314} \pmod{11023}$
    
2. $3314^2 = 10\,982\,596 \equiv \mathbf{3688} \pmod{11023}$
    
3. $3314^4 \equiv 3688^2 = 13\,601\,344 \equiv \mathbf{9985} \pmod{11023}$
    
4. $3314^8 \equiv 9985^2 = 99\,700\,225 \equiv \mathbf{8213} \pmod{11023}$
    
5. Assemblage :
    
    $$C_1 = (3314^8 \cdot 3314^2 \cdot 3314^1) \bmod 11023 = (8213 \times 3688 \times 3314) \bmod 11023$$
    
    $$(8213 \times 3688) \bmod 11023 = 9363 \implies (9363 \times 3314) \bmod 11023 = \mathbf{10260}$$
    

###### Étape D : Tableau complet du Chiffrement et Déchiffrement des 6 blocs

|**Bloc**|**Texte**|**Clair Pi​**|**Chiffrement : Ci​=Pi11​mod11023**|**Déchiffrement : Pi​=Ci5891​mod11023**|
|---|---|---|---|---|
|**Bloc 1**|`Ho`|`3314`|$3314^{11} \bmod 11023 = \mathbf{10260}$|$10260^{5891} \bmod 11023 = \mathbf{3314}$|
|**Bloc 2**|`w_`|`2262`|$2262^{11} \bmod 11023 = \mathbf{9489}$|$9489^{5891} \bmod 11023 = \mathbf{2262}$|
|**Bloc 3**|`ar`|`0017`|$17^{11} \bmod 11023 = \mathbf{1782}$|$1782^{5891} \bmod 11023 = \mathbf{0017}$|
|**Bloc 4**|`e_`|`0462`|$462^{11} \bmod 11023 = \mathbf{0727}$|$727^{5891} \bmod 11023 = \mathbf{0462}$|
|**Bloc 5**|`yo`|`2414`|$2414^{11} \bmod 11023 = \mathbf{10032}$|$10032^{5891} \bmod 11023 = \mathbf{2414}$|
|**Bloc 6**|`u?`|`2066`|$2066^{11} \bmod 11023 = \mathbf{2253}$|$2253^{5891} \bmod 11023 = \mathbf{2066}$|

![[Pasted image 20261209155825.png]]

## Échange de Clés de Diffie-Hellman

ce protocole permet à deux utilisateurs (Alice et Bob) de **construire un secret  K** sur un canal public non sécurisé, sans jamais transmettre cette clé sur le réseau.

Deux paramètres globaux publics sont fixés au départ : un grand nombre premier **$q$** et une racine primitive **$\alpha < q$** _(notés respectivement $n$ et $g$ dans certaines diapositives)_.

| **Étape**                        | **Alice (Utilisateur A)**                             | **Canal Public (Échange)**                                                      | **Bob (Utilisateur B)**                               |
| -------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **1. Clé Privée** _(secrète)_    | Choisit un entier aléatoire $X_A < q$ _(ou $a$)_      | —                                                                               | Choisit un entier aléatoire $X_B < q$ _(ou $b$)_      |
| **2. Clé Publique** _(calculée)_ | $Y_A = \alpha^{X_A} \bmod q$ _(ou $A = g^a \bmod n$)_ | $\xrightarrow{\quad Y_A \quad}$<br><br>  <br><br>$\xleftarrow{\quad Y_B \quad}$ | $Y_B = \alpha^{X_B} \bmod q$ _(ou $B = g^b \bmod n$)_ |
| **3. Secret Partagé $K$**        | $K = (Y_B)^{X_A} \bmod q$                             | —                                                                               | $K = (Y_A)^{X_B} \bmod q$                             |

- **Preuve de l'égalité du secret :**
$$K_A = (Y_B)^{X_A} \bmod q = \left(\alpha^{X_B}\right)^{X_A} \bmod q = \alpha^{X_A \cdot X_B} \bmod q = \left(\alpha^{X_A}\right)^{X_B} \bmod q = (Y_A)^{X_B} \bmod q = K_B$$![[Pasted image 20261213160400.png]]

# Chiffrement Asymétrique d'ElGamal

cet algorithme à clé publique transpose l'échange de clés de Diffie-Hellman en un système complet de chiffrement et de signature numérique reposant sur la difficulté du **Problème du Logarithme Discret (DLP)**.

| **Phase**                          | **Étapes & Formules Mathématiques**                                                                                                                                                                                                                               | **Rôle des Variables**                                                            |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **1. Génération des clés (Alice)** | • Choisir un grand nombre premier **$q$** et une racine primitive **$\alpha < q$**<br><br>• Choisir aléatoirement la clé privée **$X_A$** telle que $1 < X_A < q - 1$<br><br>• Calculer **$Y_A = \alpha^{X_A} \bmod q$ ou $g^{X_A}$**                             | **Clé publique :** $PU = \{q, \alpha, Y_A\}$<br><br>**Clé privée :** $PR = X_A$   |
| **2. Chiffrement (Bob)**           | Pour un message clair **$M < q$** :<br><br>• Choisir un entier aléatoire **$k$** tel que $1 < k < q - 1$<br><br>• Calculer la clé de session **$K = (Y_A)^k \bmod q$**<br><br>• Calculer **$C_1 = \alpha^k \bmod q$ ou $g^k$** et **$C_2 = (K \cdot M) \bmod q$** | **Cryptogramme :** $(C_1, C_2)$<br><br>_(Masque $M$ par multiplication avec $K$)_ |
| **3. Déchiffrement (Alice)**       | • Reconstituer **$K = (C_1)^{X_A} \bmod q$**<br><br>• Calculer l'inverse modulaire **$K^{-1} \bmod q$**<br><br>• Extraire le message **$M = (C_2 \cdot K^{-1}) \bmod q$**                                                                                         | Retrouve le message clair **$M$**                                                 |

- **Preuve de fonctionnement :**
    
    $$C_1^{X_A} \equiv \left(\alpha^k\right)^{X_A} \equiv \left(\alpha^{X_A}\right)^k \equiv Y_A^k \equiv K \pmod q \implies C_2 \cdot K^{-1} \equiv (K \cdot M) \cdot K^{-1} \equiv M \pmod q$$