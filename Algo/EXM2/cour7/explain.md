
#### Pourquoi le Recuit Simulé ?

- Une recherche locale classique (descente pure) n'accepte que les mouvements qui améliorent la fonction objectif ($\Delta E < 0$) et s'arrête dès qu'elle atteint un **minimum local**.
    
- Pour franchir une barrière d'énergie et atteindre le **minimum global**, le RS autorise des **remontées occasionnelles** (acceptation de solutions moins bonnes, $\Delta E > 0$) avec une probabilité qui diminue progressivement au fil du temps.
![[Pasted image 20261210114057.png|793]]


###### Formulation Mathématique

Soit $s$ la configuration courante d'énergie $E(s)$, et $s'$ une configuration voisine obtenue par une modification élémentaire aléatoire d'énergie $E(s')$, avec $\Delta E = E(s') - E(s)$.

- **Distribution de Boltzmann** : À l'équilibre thermique à la température $T$, la probabilité $P(X)$ que le système occupe l'état $X$ d'énergie $E(X)$ vaut :
    
    $$P(X) = \frac{1}{Z_T} \exp\left(-\frac{E(X)}{K_B \, T}\right)$$
    
    où $K_B$ est la constante de Boltzmann (normalisée à $1$ en optimisation combinatoire) et $Z_T = \sum_{Y \in S} \exp\left(-\frac{E(Y)}{K_B T}\right)$ est la fonction de partition.
    
- **Règle d'acceptation de Metropolis** : La probabilité $P_{\text{accept}}(\Delta E, T)$ d'accepter le passage de $s$ vers $s'$ est définie par :
    
    $$P_{\text{accept}}(\Delta E, T) = \min\left(1, \; \exp\left(-\frac{\Delta E}{T}\right)\right) = \begin{cases} 1 & \text{si } \Delta E \le 0 \\ \exp\left(-\dfrac{\Delta E}{T}\right) & \text{si } \Delta E > 0 \end{cases}$$
    
    En pratique, lorsque $\Delta E > 0$, on tire un nombre pseudo-aléatoire $r \sim \mathcal{U}([0, 1])$ et on accepte $s \leftarrow s'$ si et seulement si $r < \exp(-\Delta E / T)$.

###### Rôle de la Température $T$ sur l'Exploration

Le comportement de la règle de Metropolis évolue radicalement selon le régime de température :

|**Régime de Température**|**Rapport ΔE/T\Delta E / TΔE/T (pour ΔE>0\Delta E > 0ΔE>0)**|**Probabilité exp⁡(−ΔE/T)\exp(-\Delta E / T)exp(−ΔE/T)**|**Comportement de l'Algorithme**|
|---|---|---|---|
|**Haute température** ($T \gg \Delta E$)|$\dfrac{\Delta E}{T} \to 0^+$|Proche de **$1$**|**Exploration globale (Diversification)** : presque tous les mouvements sont acceptés, même dégradants|
|**Température intermédiaire**|Modéré|Entre $0{,}1$ et $0{,}8$|**Transition sélective** : franchit les petites barrières d'énergie mais évite les très mauvaises configurations|
|**Basse température** ($T \to 0^+$)|$\dfrac{\Delta E}{T} \to +\infty$|Proche de **$0$**|**Exploitation locale (Intensification)** : n'accepte quasi plus que les descentes ($\Delta E \le 0$)|

## Processus de Refroidissement

| **Type de Loi**                                                 | **Formule de Récurrence**                                                  | **Paramètres Clés**                                                              | **Caractéristiques & Comportement**                                                                  |
| --------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Géométrique** _(notée « Linéaire » dans le tableau du cours)_ | $$T_{k+1} = \alpha \times T_k$$                                            | $\alpha \in ]0, 1[$ _(ex. $\alpha \approx 0{,}93$ ou $\mu \in ]0{,}5 ; 0{,}9[$)_ | La plus utilisée en pratique ; baisse rapide au début puis de plus en plus lente à basse température |
| **Discrète (Arithmétique)**                                     | $$T_{k+1} = T_k - \Delta T$$                                               | $\Delta T = \dfrac{T_0 - T_N}{N}$                                                | Diminution constante à chaque palier sur $N$ étapes                                                  |
| **Exponentielle Adaptative**                                    | $$T_{k+1} = T_k \times \exp\left(\frac{-\lambda \, T_k}{\sigma_k}\right)$$ | $\lambda > 0$, $\sigma_k$ : écart-type des coûts sous $T_k$                      | Adapte automatiquement la vitesse de baisse selon la dispersion des coûts observés au palier $k$     |

