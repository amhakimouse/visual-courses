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


## PreparedStatement , Interface et Son Implementation

**`PreparedStatement`** précompile la requête SQL avec des marqueurs `?` et injecte les valeurs typées (`setInt`, `setString`, `setDouble`), ce qui protège contre les injections SQL

**executeUpdate()** renvoie un `int` indiquant le nombre de lignes affectées (ex: `1` si l'insertion ou la mise à jour a réussi, `0` si l'ID à modifier n'existe pas).

Lorsqu'on insère un produit dont la clé primaire (`id`) existe déjà en base, le SGBD rejette la requête et lève une **`SQLIntegrityConstraintViolationException`**

`SELECT ET DELETE EXAMPLE`
```java
// 1. L'Interface DAO (uniquement les signatures des méthodes)
public interface EntiteDao {
    Set<Entite> selectAll();
    void delete(String clePrimaire);
}

// 2. L'Implémentation JDBC
public class EntiteDaoImpl implements EntiteDao {
    private Connection getConnection() throws SQLException {
        return DriverManager.getConnection("jdbc:mysql://localhost:3306/ma_base", "root", "");
    }

    @Override
    public Set<Entite> selectAll() {
        Set<Entite> set = new HashSet<>();
        String sql = "SELECT * FROM table_entite";
        try (Connection conn = getConnection();
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            while (rs.next()) {
                // Extraire les colonnes avec rs.getString("col") / rs.getInt("col")
                rs.getString("col");
                rs.getInt("col2");
                // Ajouter l'objet au Set
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return set;
    }

    @Override
    public void delete(String id) {
        String sql = "DELETE FROM table_entite WHERE id = ?";
        try (Connection conn = getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, id); // Remplace le 1er '?'
            ps.executeUpdate();  // Exécute INSERT / UPDATE / DELETE
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

`INSERT` / `UPDATE`

```java
// 1. Insertion avec gestion de clé primaire dupliquée

    private Connection getConnection() throws SQLException {
        return DriverManager.getConnection(url, root, pass);
    }
@Override
public int add(Entite e) {
    String sql = "INSERT INTO table_entite (col1, col2) VALUES (?, ?)";
    try (Connection conn = getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setInt(1, e.getCol1());
        ps.setString(2, e.getCol2());
        return ps.executeUpdate(); // Retourne 1 si inséré
    } catch (SQLIntegrityConstraintViolationException ex) {
        System.err.println("Erreur : ID déjà existant !");
        return 0; // Ou -1 selon convention choisie
    } catch (SQLException ex) {
        ex.printStackTrace();
        return -1;
    }
}

// 2. Mise à jour (UPDATE)
public int update(Entite e) {
    String sql = "UPDATE table_entite SET col2 = ? WHERE col1 = ?";
    try (Connection conn = getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setString(1, e.getCol2());
        ps.setInt(2, e.getCol1()); // La clause WHERE est toujours le dernier '?'
        return ps.executeUpdate();  // Retourne le nombre de lignes modifiées
    } catch (SQLException ex) {
        ex.printStackTrace();
        return -1;
    }
}
```