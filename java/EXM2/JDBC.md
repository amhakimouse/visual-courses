L'API **JDBC** (`java.sql`) permet à une application Java d'interagir de manière autonome avec une base de données relationnelle (MySQL, Access, PostgreSQL, Oracle).

![[Pasted image 20261204160144.png|958]]

#### 1. Chargement du Driver & Connexion


```java
// === SYNTAXE GÉNÉRALE ===
// Etape 1 : Charger le Driver (Lève ClassNotFoundException)
Class.forName("com.mysql.jdbc.Driver"); 

// Etape 2 : Récupérer la connexion (Lève SQLException)
Connection conn = DriverManager.getConnection(url, user, password);

// === EXEMPLE DU COURS ===
try {
    Class.forName("com.mysql.jdbc.Driver");
    Connection conn = DriverManager.getConnection(
        "jdbc:mysql://localhost/COURS_ENSAM", "root", "00001111");
} catch (ClassNotFoundException e) {
    System.out.println(e.getMessage());
} catch (SQLException e) {
    System.out.println("SQLException: " + e.getMessage());
}
```

#### 2. Modification / DDL (`executeUpdate`)

- **Utilisation :** Utilisé pour `INSERT`, `UPDATE`, `DELETE` ou des commandes DDL (`CREATE TABLE`).
    
- **Retour :** Renvoie un `int` représentant le nombre de lignes modifiées (ou `0` pour les instructions DDL).

```java
// === SYNTAXE GÉNÉRALE ===
Statement stmt = conn.createStatement();
int nbrLignes = stmt.executeUpdate("INSERT/UPDATE/DELETE/CREATE...");

// === EXEMPLE DU COURS ===
Statement req = conn.createStatement();
String sql = "INSERT INTO Livre (id, auteur, titre, nbrPages) VALUES (1, 'auteur1', 'titre1', 200);";
int retour = req.executeUpdate(sql);
System.out.println("Nombre de mises à jour = " + retour);
```

#### 3. Interrogation (`executeQuery` & `ResultSet`)

- **Utilisation :** Utilisé exclusivement pour les requêtes `SELECT`. Renvoie un objet `ResultSet`.
    
- **Parcours :** Le curseur est positionné **avant** le 1er enregistrement ; il faut appeler `next()` pour avancer.

```java
// === SYNTAXE GÉNÉRALE ===
Statement stmt = conn.createStatement();
ResultSet res = stmt.executeQuery("SELECT ...");
while (res.next()) {
    // Lecture des colonnes par nom ou par numéro (commençant à 1)
    String val = res.getString("nom_colonne"); 
}

// === EXEMPLE DU COURS ===
Statement req = conn.createStatement();
ResultSet res = req.executeQuery("SELECT * FROM Livre");
while (res.next()) {
    System.out.println("ID = " + res.getInt("id") + 
                       " | Auteur = " + res.getString("auteur") + 
                       " | Titre = " + res.getString("titre"));
}
conn.close(); // Fermeture de la connexion (Etape 5)
```