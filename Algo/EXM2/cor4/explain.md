# la Recherche Locale, Carences et Naissance de la Recherche Tabou (RT)



|**Caractéristique**|**Descente Locale Pure (Hill Climbing)**|**Recherche Tabou (RT)**|
|---|---|---|
|**Sélection du voisin**|Strictement améliorant ($f(s') < f(s)$)|Meilleur voisin non tabou (même dégradant)|
|**Condition d'arrêt**|Premier optimum local rencontré|Limite d'itérations, temps ou stagnation|
|**Gestion de la mémoire**|Amnésique (sans mémoire)|Mémoire à court terme (Liste Taboue FIFO)|
|**Gestion du cyclage**|Vulnérable aux boucles infinies dès qu'on dégrade|Interdiction temporaire des mouvements inverses|

![[Pasted image 20261124115809.png|700]]

## La Liste Taboue

Pour éviter de révisiter les mêmes configurations (cyclage) tout en explorant l'espace d'état, la Recherche Tabou s'appuie sur une mémoire à court terme nommée **Liste Taboue ($T$)**.

## le Critère d'Aspiration

levée exceptionnelle d'une interdiction taboue si le voisin $s'$ améliore la meilleure solution connue jusqu'alors ($f(s') < f(s^*)$).

![[Pasted image 20261201101419.png]]

**Nombre de voisins 2-opt** :
$$\frac{n(n-3)}{2}$$

