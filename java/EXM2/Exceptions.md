### Hiérarchie des Exceptions en Java

Toutes les exceptions dérivent de `Throwable` :

| **Catégorie**                           | **Description**                                                    | **Vérification Compilateur**                               | **Exemples**                                                                    |
| --------------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Checked Exception** (Contrôlée)       | Situations imprévisibles mais prévisibles (accès fichier, réseau). | **Oui** (Obligation de gérer via `try-catch` ou `throws`). | `IOException`, `SQLException`, `FileNotFoundException`                          |
| **Unchecked Exception** (Non contrôlée) | Erreurs de logique ou de programmation.                            | **Non** (Évitables par de bonnes pratiques).               | `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException` |
| **Error**                               | Erreurs système graves de la JVM.                                  | **Non** (Ne doivent pas être interceptées).                | `StackOverflowError`, `OutOfMemoryError`                                        |

`try - catch - finally`

```java
// === SYNTAXE GÉNÉRALE ===
try {
    // Instructions susceptibles de lever une exception
} catch (TypeException e) {
    // Traitement de l'exception
} finally {
    // Code toujours exécuté (ex: libération de ressources)
}

// === EXEMPLE DU COURS ===
try {
    int val = Integer.parseInt("5A"); // Lève NumberFormatException
} catch (NumberFormatException nfe) {
    System.out.println("L'un des arguments n'est pas un entier");
} finally {
    System.out.println("Bloc de nettoyage exécuté.");
}
```

## Déclaration de propagation (`throws`)

**Utilisation :** Indique au compilateur qu'une méthode ne traite pas une _Checked Exception_ et délègue sa gestion à la méthode appelante.

```java
// === SYNTAXE GÉNÉRALE ===
public typeRetour nomMethode() throws NomException {
    // Code pouvant lever NomException
}

// === EXEMPLE DU COURS ===
public String lireString() throws IOException {
    BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
    return reader.readLine(); // Peut lever IOException
}
```

## Lancement explicite d'une exception (`throw`)

```java
// === SYNTAXE GÉNÉRALE ===
if (conditionErreur) {
    throw new TypeException("Message d'erreur");
}

// === EXEMPLE DU COURS ===
if (!email.contains("@")) {
    throw new IllegalArgumentException("Adresse email invalide : " + email);
}
```

## Exceptions Personnalisées (_Custom Exceptions_)

**Utilisation :** Création d'une exception spécifique au besoin métier de l'application en étendant `Exception` (contrôlée) ou `RuntimeException` (non contrôlée).

```java
// === SYNTAXE GÉNÉRALE ===
public class MaClasseException extends Exception {
    public MaClasseException() { super(); }
    public MaClasseException(String message) { super(message); }
}

// === EXEMPLE DU COURS ===
class NotEmailException extends RuntimeException {
    public NotEmailException() {}
    public NotEmailException(String msg) { super(msg); }
}

// Utilisation :
if (!email.contains("@")) {
    throw new NotEmailException(email + " n'est pas un email valide");
}
```

## Try-With-Resources (Gestion automatique des ressources)

- **Utilisation :** Ferme automatiquement tout flux implémentant `AutoCloseable` sans avoir besoin d'un bloc `finally` explicite avec `.close()`

```java
// === SYNTAXE GÉNÉRALE ===
try (Ressource res = new Ressource()) {
    // Utilisation de la ressource
} catch (IOException e) {
    // Traitement
}

// === EXEMPLE DU COURS ===
try (BufferedReader in = new BufferedReader(new FileReader("source.txt"))) {
    String line = in.readLine();
} catch (IOException e) {
    System.out.println("Erreur de lecture : " + e.getMessage());
}
```

### Tableau Récapitulatif pour l'Examen

| **Mécanisme / Mot-Clé** | **Portée**                                      | **Obligation de la gérer ?**          | **Effet principal**                                                      |
| ----------------------- | ----------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------ |
| `Checked Exception`     | Hérite de `Exception` (hors `RuntimeException`) | **Oui** (Vérifiée par le compilateur) | Force l'utilisation d'un `try-catch` ou `throws`.                        |
| `Unchecked Exception`   | Hérite de `RuntimeException`                    | **Non**                               | Erreur de logique évitable par un bon code (ex: `NullPointerException`). |
| `throws`                | Signature de la méthode                         | N/A                                   | a fun may throw an Excp                                                  |
| `throw`                 | Dans le corps du code                           | N/A                                   | Déclenche immédiatement une exception.                                   |
| `finally`               | Après `try-catch`                               | N/A                                   | Exécuté **systématiquement** avant de quitter le bloc                    |
