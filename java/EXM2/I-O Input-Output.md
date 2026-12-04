### Pourquoi utiliser les Flux (Streams) en Java ?

En Java, l'ensemble des échanges de données entre un programme et une source/destination (fichier, mémoire, console, réseau) s'effectue via des **Streams (Flux)**. Un flux est une séquence ordonnée d'octets ou de caractères de longueur indéterminée.

Le package `java.io` sépare strictement deux catégories d'E/S :

1. **Les flux binaires (Octets / Bytes) :** gérés sur 8 bits par `InputStream` et `OutputStream`.
    
2. **Les flux de caractères (Texte) :** gérés sur 16 bits (Unicode) par `Reader` et `Writer`.

![[Pasted image 20261204145425.png|958]]

#### Lecture de fichier ligne par ligne (`BufferedReader` + `FileReader`)

- **Utilisation :** La classe `BufferedReader` permet de lire des blocs de caractères grâce à un tampon (buffer), réduisant l'accès disque. Sa méthode `readLine()` renvoie `null` lorsque la fin du fichier est atteinte.

```java
// === SYNTAXE GÉNÉRALE D'EXAMEN ===
try (BufferedReader br = new BufferedReader(new FileReader("chemin/fichier.txt"))) {
    String ligne;
    while ((ligne = br.readLine()) != null) {
        // Traitement de la ligne
    }
} catch (IOException e) {
    e.printStackTrace();
}

// === EXEMPLE DU COURS ===
import java.io.*;

public class LectureTexte {
    public static void main(String[] args) {
        try (BufferedReader in = new BufferedReader(new FileReader("source.txt"))) {
            String ligne;
            while ((ligne = in.readLine()) != null) {
                System.out.println(ligne);
            }
        } catch (IOException e) {
            System.out.println("Erreur d'E/S : " + e.getMessage());
        }
    }
}
```

#### Écriture de fichier texte avec Tampon (`BufferedWriter` + `FileWriter`)

- **Utilisation :** Écrit des caractères dans un fichier texte. La méthode `newLine()` écrit un saut de ligne propre au système d'exploitation. `flush()` permet d'imposer le vidage immédiat du tampon sur le disque.

```java
// === SYNTAXE GÉNÉRALE D'EXAMEN ===
try (BufferedWriter bw = new BufferedWriter(new FileWriter("destination.txt"))) {
    bw.write("Texte à écrire");
    bw.newLine(); // Saut de ligne
    bw.flush();   // Vidage du tampon
} catch (IOException e) {
    e.printStackTrace(); // Prints the error details and line number
}

// === EXEMPLE DU COURS ===
import java.io.*;

public class CopieFichier {
    public static void main(String[] args) {
        try (BufferedReader in = new BufferedReader(new FileReader("source.txt"));
             BufferedWriter out = new BufferedWriter(new FileWriter("dist.txt"))) {
            
            String ligne;
            while ((ligne = in.readLine()) != null) {
                out.write(ligne);
                out.newLine();
            }
            out.flush(); // Garantit l'écriture sur disque avant fermeture "SAVE"
        } catch (IOException e) {
            System.out.println("Erreur de copie : " + e.getMessage());
        }
    }
}
```

#### Le Pont entre Flux Binaire et Caractère (`InputStreamReader`)

- **Utilisation :** Convertit un flux d'octets (ex: `System.in`) en flux de caractères. C'est la méthode classique d'acquisition d'entrées au clavier avant l'arrivée de `Scanner` ou `Console`.

```java
// === SYNTAXE GÉNÉRALE D'EXAMEN ===
BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
String saisie = reader.readLine();

// === EXEMPLE DU COURS ===
import java.io.*;

public class SaisieConsole {
    public static void main(String[] args) throws IOException {
        BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        System.out.print("Entrez votre nom : ");
        String nom = reader.readLine();
        System.out.println("Bonjour " + nom);
    }
}
```

#### Flux Binaires Structurés (`DataOutputStream` / `DataInputStream`)

- **Utilisation :** Permet d'écrire et de lire des types primitifs Java (`int`, `boolean`, `double`, etc.) dans un format binaire portable.

```java
// === SYNTAXE GÉNÉRALE D'EXAMEN (ÉCRITURE / LECTURE) ===
// Écriture :
try (DataOutputStream dos = new DataOutputStream(new FileOutputStream("donnees.bin"))) {
    dos.writeInt(100);
    dos.writeBoolean(true);
}

// Lecture :
try (DataInputStream dis = new DataInputStream(new FileInputStream("donnees.bin"))) {
    int nombre = dis.readInt();
    boolean flag = dis.readBoolean();
}

// === EXEMPLE DU COURS ===
import java.io.*;

public class TestDataStream {
    public static void main(String[] args) {
        // Écriture binaire
        try (DataOutputStream out = new DataOutputStream(new FileOutputStream("sortie.bin"))) {
            out.writeBoolean(true);
            out.writeInt(42);
        } catch (IOException e) { e.printStackTrace(); }

        // Lecture binaire (dans le même ordre !)
        try (DataInputStream in = new DataInputStream(new FileInputStream("sortie.bin"))) {
            boolean boolVal = in.readBoolean();
            int intVal = in.readInt();
            System.out.println("Lu : " + boolVal + ", " + intVal);
        } catch (IOException e) { e.printStackTrace(); }
    }
}
```