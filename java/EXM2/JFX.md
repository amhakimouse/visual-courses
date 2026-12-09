
## Structure de Base d'une Application JavaFX (Stage, Scene, Node)

Toute interface graphique JavaFX repose sur le modèle de théâtre :

- **Stage** : La fenêtre principale du système d'exploitation (ex: la fenêtre "Banque en Ligne").
    
- **Scene** : Le conteneur de contenu occupant la fenêtre à un instant donné (ex: l'écran de Login vs le Dashboard).
    
- **Node** : Chaque composant ou conteneur graphique visible dans la scène (Boutons, Champs de saisie, Labels).
- Pour créer une application bancaire sécurisée, la classe principale doit **hériter de `Application`** et redéfinir la méthode **`start(Stage stage)`**

![[Pasted image 20261204220209.png|700]]

```java
import javafx.application.Application;
import javafx.geometry.Pos;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.PasswordField;
import javafx.scene.control.TextField;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

// 1. Toute application JavaFX hérite obligatoirement de javafx.application.Application
public class BankingAppLauncher extends Application {

    // 2. Redéfinition de la méthode obligatoire start(Stage stage)
    @Override
    public void start(Stage primaryStage) {
        // Création des composants (Nodes)
        Label titleLabel = new Label("Espace Client - Banque Nationale");
        TextField accountNumField = new TextField();
        accountNumField.setPromptText("Numéro de Compte (ex: ACC-1092)");
        
        PasswordField pinField = new PasswordField();
        pinField.setPromptText("Code PIN");
        
        Button loginButton = new Button("Connexion Sécurisée");

        // 3. Conteneur racine (Layout) organisant les enfants en colonne (VBox)
        VBox root = new VBox(15); // Espacement de 15px entre composants
        root.setAlignment(Pos.CENTER);
        root.getChildren().addAll(titleLabel, accountNumField, pinField, loginButton);

        // 4. Création de la Scène avec le conteneur racine et dimensions (largeur, hauteur)
        Scene scene = new Scene(root, 400, 300);

        // 5. Configuration et affichage du Stage (la Fenêtre)
        primaryStage.setTitle("Banque - Authentification Client");
        primaryStage.setScene(scene);
        primaryStage.show(); // Déclenche l'affichage de la fenêtre
    }

    // 6. Point d'entrée principal qui appelle launch()
    public static void main(String[] args) {
        launch(args); // Démarre le runtime JavaFX
    }
}
```