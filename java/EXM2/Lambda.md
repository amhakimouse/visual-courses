les expressions Lambda permettent de traiter le code comme une donnée, en passant des fonctions en paramètres de méthodes.
Avant les Lambdas, pour passer un comportement (par exemple l'action d'un bouton ou l'exécution d'un Thread), il fallait créer une **Classe Anonyme** réimplémentant une interface à la volée. Les Lambdas permettent de simplifier considérablement cette syntaxe verbose.

![[Pasted image 20261204164654.png|956]]

## Classe Anonyme vs Expression Lambda

```java
// === SYNTAXE CLASSE ANONYME ===
Runnable r1 = new Runnable() {
    @Override
    public void run() {
        System.out.println("Exécution via classe anonyme");
    }
};

// === SYNTAXE EXPRESSION LAMBDA ===
// (parametres) -> { corps_de_la_fonction }
Runnable r2 = () -> System.out.println("Exécution via Lambda");

// Lancement des threads
new Thread(r1).start();
new Thread(r2).start();
```

## Lambda

```java
// 1. Sans paramètre et 1 seule instruction (les acolades et le point-virgule interne sont facultatifs)
Runnable r = () -> System.out.println("Hello");

// 2. Avec 1 paramètre (les parenthèses autour du paramètre sont facultatives)
// Exemple : Gestionnaire d'événement JavaFX (ex: e -> ...)
btn.setOnAction(e -> System.out.println("Bouton cliqué"));

// 3. Avec plusieurs paramètres et plusieurs instructions (accolades et return obligatoires)
BiFunction<Integer, Integer, Integer> addition = (a, b) -> {
    int res = a + b;
    return res;
};
```

#### Classes Internes (Inner Classes)

Une classe peut être définie à l'intérieur d'une autre classe.

```java
// === SYNTAXE GÉNÉRALE D'EXAMEN ===
public class Externe {
    private int secret = 42;

    // Classe interne membre
    public class Interne {
        public void afficher() {
            // Accès direct aux membres privés de la classe externe !
            System.out.println("Secret = " + secret); 
        }
    }
}

// Instanciation de la classe interne dans le main :
Externe ext = new Externe();
Externe.Interne in = ext.new Interne(); // Syntaxe spéciale ext.new
in.afficher();
```
