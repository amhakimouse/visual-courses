## Détection de coins avec Harris

En vision par ordinateur, un point d'intérêt doit être identifiable de façon unique même si l'image subit une translation ou une rotation.

- **Région plate** : L'intensité ne varie dans aucune direction.
    
- **Bord / Contours** : L'intensité varie fortement dans une direction, mais reste constante le long de la ligne.
    
- **Coin** : L'intensité varie fortement dans **toutes les directions**.

**second moment)** $M$ :

$$M = \begin{pmatrix} g(I_x^2) & g(I_x I_y) \\ g(I_x I_y) & g(I_y^2) \end{pmatrix} \quad \text{[cite: 3]}$$

Où :

- $I_x = \frac{\partial I}{\partial x}$ et $I_y = \frac{\partial I}{\partial y}$ sont les dérivées partielles de l'image en $x$ et $y$.
    
- $g()$ est un filtre gaussien appliqué pour lisser les dérivées au carré et intégrer l'information locale autour du pixel.

Le **score de réponse de coin** $C$ (ou $R$) s'obtient sans calculer directement les valeurs propres de $M$ :

$$C = \det(M) - \alpha \, \text{trace}(M)^2 \quad \text{[cite: 3]}$$

$$\det(M) = g(I_x^2) \cdot g(I_y^2) - \left(g(I_x I_y)\right)^2 \quad \text{[cite: 3]}$$

$$\text{trace}(M) = g(I_x^2) + g(I_y^2) \quad \text{[cite: 3]}$$

## Comparaison Harris / Good Features to Track (Shi-Tomasi)
