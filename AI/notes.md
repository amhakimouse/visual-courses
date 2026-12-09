
## KNN

1. **Calcul de la distance** : On calcule la distance entre le point $x$ et tous les points du jeu d'entraînement $\{(x_i, y_i)\}_{i=1}^m$.
    
2. **Sélection des $k$ voisins** : On retient les $k$ points ayant les distances les plus faibles.
    
3. **Agrégation des résultats** :
    
    - **Classification** : Vote à la majorité parmi les $k$ voisins.
        
        $$\hat{y} = \arg\max_c \sum_{i \in \mathcal{N}_k(x)} \mathbb{I}(y_i = c)$$
        
    - **Régression** : Moyenne des valeurs cibles des $k$ voisins.
        
        $$\hat{y} = \frac{1}{k} \sum_{i \in \mathcal{N}_k(x)} y_i$$
        

#### Les Métriques de Distance Principales

| **Métrique**            | **Formule Mathématique**                                                        | **Utilisation Principale**                       |
| ----------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------ |
| **Euclidienne** ($L_2$) | $d(x, y) = \sqrt{\sum_{j=1}^p (x_j - y_j)^2}$                                   | Données continues standard                       |
| **Manhattan** ($L_1$)   | $d(x, y) = \sum_{j=1}^p \Vert{}x_j - y_j\Vert{}$                                | Données en grille / forte dimensionnalité        |
| **Minkowski** ($L_p$)   | $d(x, y) = \left( \sum_{j=1}^p \Vert{}x_j - y_j\Vert{}^p \right)^{\frac{1}{p}}$ | Généralisation de $L_1$ ($p=1$) et $L_2$ ($p=2$) |

## **Fonction de Coût**

Pour entraîner un modèle, il faut un moyen objectif de savoir s'il se trompe et à quel point. C'est exactement le rôle de la fonction de coût.
`calcule l'erreur` quadratique moyenne sur les $N$ exemples d'apprentissage

$$J(\theta) = \text{MSE} = \frac{1}{N} \sum_{i=1}^{N} (y_i - \hat{y}_i)^2$$
## **Moindres Carrés**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 550 200" width="100%" height="100%">
  <rect width="550" height="200" fill="#f8f9fa" rx="8" />
  <text x="275" y="25" fill="#1e293b" font-family="sans-serif" font-size="14" font-weight="bold" text-anchor="middle">Principe des Moindres Carrés (Minimisation des Carrés des Erreurs)</text>
  
  
  <line x1="80" y1="160" x2="480" y2="50" stroke="#0284c7" stroke-width="3" />
  
  
  
  <circle cx="150" cy="110" r="5" fill="#ef4444" />
  <line x1="150" y1="110" x2="150" y2="140" stroke="#ef4444" stroke-width="2" stroke-dasharray="3" />
  <rect x="150" y="110" width="30" height="30" fill="#ef4444" fill-opacity="0.2" stroke="#ef4444" />
  
  
  <circle cx="300" cy="70" r="5" fill="#ef4444" />
  <line x1="300" y1="70" x2="300" y2="99" stroke="#ef4444" stroke-width="2" stroke-dasharray="3" />
  <rect x="271" y="70" width="29" height="29" fill="#ef4444" fill-opacity="0.2" stroke="#ef4444" />
  
  
  <circle cx="420" cy="85" r="5" fill="#ef4444" />
  <line x1="420" y1="85" x2="420" y2="66" stroke="#ef4444" stroke-width="2" stroke-dasharray="3" />
  <rect x="420" y="66" width="19" height="19" fill="#ef4444" fill-opacity="0.2" stroke="#ef4444" />
  
  <text x="350" y="165" fill="#0f172a" font-family="sans-serif" font-size="11" font-weight="bold">Carré de l'erreur = (y - ŷ)²</text>
</svg>

Pour $m$ exemples d'entraînement avec des résidus $e_i = y^{(i)} - \hat{y}^{(i)}$ :

$$\text{Somme des Carrés des Erreurs (SSE)} = \sum_{i=1}^{m} (y^{(i)} - h_\theta(x^{(i)}))^2$$

