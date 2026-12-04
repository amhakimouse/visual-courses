![[Pasted image 20261204114145.png|958]]

```java
public class DeadLockDemo {
    // Ressources partagées servant de verrous (locks)
    public static final Object cacheLock = new Object();
    public static final Object tableLock = new Object();

    // Méthode 1 : Acquiert d'abord cacheLock puis tableLock
    public void oneMethod() {
        synchronized (cacheLock) {
            System.out.println(Thread.currentThread().getName() + " : Verrou cacheLock acquis.");
            try { Thread.sleep(100); } catch (InterruptedException e) {} // Simule un traitement
            
            synchronized (tableLock) {
                System.out.println(Thread.currentThread().getName() + " : Verrou tableLock acquis.");
            }
        }
    }

    // Méthode 2 : Acquiert d'abord tableLock puis cacheLock (Ordre Inversé = DANGER)
    public void anotherMethod() {
        synchronized (tableLock) {
            System.out.println(Thread.currentThread().getName() + " : Verrou tableLock acquis.");
            try { Thread.sleep(100); } catch (InterruptedException e) {}
            
            synchronized (cacheLock) {
                System.out.println(Thread.currentThread().getName() + " : Verrou cacheLock acquis.");
            }
        }
    }
}
```

```java
public class DeadLockSolution {
    public static final Object cacheLock = new Object();
    public static final Object tableLock = new Object();

    // Première méthode corrigée
    public void oneMethod() {
        synchronized (cacheLock) { // 1er verrou : cacheLock
            synchronized (tableLock) { // 2ème verrou : tableLock
                System.out.println("T1 s'exécute en toute sécurité.");
            }
        }
    }

    // Deuxième méthode corrigée : même ordre d'acquisition !
    public void anotherMethod() {
        synchronized (cacheLock) { // 1er verrou : cacheLock (identique à oneMethod)
            synchronized (tableLock) { // 2ème verrou : tableLock
                System.out.println("T2 s'exécute en toute sécurité.");
            }
        }
    }
}
```

# Thread Daemon

![[Pasted image 20261204153858.png|839]]

- **Threads Utilisateur (User Threads) :** Threads standards (le thread `main` en est un). Tant qu'au moins un thread utilisateur est en cours d'exécution, la Machine Virtuelle Java (JVM) reste active et le programme continue.

- **Threads Démon (Daemon Threads) :** Threads d'arrière-plan destinés à fournir un service aux threads utilisateurs (par exemple, le Garbage Collector).

```java
Thread t = new Thread(runnable);
t.setDaemon(true); // OBLIGATOIRE : avant t.start() !
t.start();
```

```java
// Thread effectuant une boucle infinie
public class SimpleThread extends Thread {
    @Override
    public void run() {
        long i = 0;
        while (true) {
            System.out.println("I ran " + i++);
        }
    }
}

class Application {
    public static void main(String[] args) throws Exception {
        SimpleThread onceOnly = new SimpleThread();
        onceOnly.setPriority(10);
        
        // Conversion du thread en Démon
        onceOnly.setDaemon(true); // Doit être fait AVANT start()
        onceOnly.start();
        
        System.out.println("The End"); 
        // Dès que le main() termine ici, la JVM s'arrête. 
        // Le thread démon "onceOnly" est tué instantanément.
    }
}
```

# Synchronisation


![[Pasted image 20261204123407.png|882]]

#### 1. Problème sans synchronisation (Résultat incorrect)


```java
public class CompteurNonSynchro {
    private static long no = 0; // Variable partagée en mémoire

    public static void comptons() {
        for (int i = 0; i < 10000; i++) {
            // Section critique non protégée : concurrence sur l'incrémentation
            no++; 
        }
    }
}
```

#### Correction avec le bloc ou la méthode `synchronized`


```java
public class CompteurSynchro {
    private static long no = 0;
    // Objet servant de verrou explicite pour le bloc synchronisé
    private static final Object lock = new Object();

    // Option A : Synchronisation via un bloc explicite sur un verrou (Lock)
    public static void comptons() {
        for (int i = 0; i < 10000; i++) {
            synchronized (lock) {
                // Section critique protégée : exclusion mutuelle garantie
                no++; 
            }
        }
    }

    // Option B : Méthode entière synchronisée
    // Pour une méthode statique, le verrou est automatiquement l'objet Class (CompteurSynchro.class)
    public static synchronized void comptonsMethode() {
        no++;
    }

    public static long getNo() {
        return no;
    }
}
```

# Communication entre Threads (`wait` / `notify`) et Cycle de Vie

![[Pasted image 20261204140921.png]]


```java
// Consommateur (WaitNotify) qui dérive de Thread
public class WaitNotify extends Thread {
    private Producer producer;

    public WaitNotify() {
        System.out.println("Avant démarrage du 1er thread");
        // Le consommateur transmet une référence de lui-même (comme verrou) au producteur
        producer = new Producer(this);
        System.out.println("Entre démarrage du 1er et deuxième thread");
        producer.start(); // Lancement du thread Producteur
        System.out.println("Après démarrage du 2ième thread");
    }

    @Override
    public void run() {
        while (true) {
            showValue();
        }
    }

    // Méthode synchronisée sur 'this' (l'instance de WaitNotify)
    synchronized void showValue() {
        try {
            System.out.println("Avant wait()");
            // Relâche le verrou et attend une notification du producteur
            wait(); 
        } catch (InterruptedException e) {
            return;
        }
        
        // Exécuté après avoir été réveillé par notify()
        int value = producer.getValue();
        System.out.println("Après wait()");
        System.out.println("consumer : " + value);
    }

    public static void main(String[] args) {
        WaitNotify fc = new WaitNotify();
        fc.start(); // Lancement du thread Consommateur
    }
}

// Producteur qui notifie le consommateur
class Producer extends Thread {
    private int value;
    private final Object monitor; // Verrou partagé avec le consommateur

    public Producer(Object monitor) {
        this.monitor = monitor;
    }

    @Override
    public void run() {
        while (true) {
            try {
                // Simule une production toutes les 5 secondes
                Thread.sleep(5000);
            } catch (InterruptedException e) {
                return;
            }
            sendValue();
        }
    }

    private void sendValue() {
        value += 5;
        System.out.println("producer : " + value);
        
        // Invocations obligatoires de notify() à l'intérieur d'un bloc synchronisé
        synchronized (monitor) {
            monitor.notify(); // Réveille le consommateur en attente
        }
    }

    public int getValue() {
        return value;
    }
}
```
