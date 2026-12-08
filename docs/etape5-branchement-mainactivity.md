# Étape 5 — Raccord à faire dès que l'étape 4 (Étudiant B) est mergée

L'écran Historique (`HistoriqueActivity`, `AnalyseAdapter`, layouts, menu) est terminé.
Il reste **une seule modification** prévue par le guide (section 5.5, point 2) : brancher
l'entrée de menu « Historique » dans `ui/MainActivity.java`.

Cette modification ne peut pas être écrite telle quelle aujourd'hui car le fichier
`ui/MainActivity.java` du dépôt est encore le squelette par défaut (aucune `MaterialToolbar`,
aucun `AnalyseViewModel`). Elle s'applique sur la version de `MainActivity` livrée par
l'Étudiant B à l'étape 4.

## 1. Vérifier l'import

En haut de `ui/MainActivity.java`, l'import doit être présent :

```java
import android.content.Intent;
```

## 2. Remplacer le listener provisoire

Repérer dans `onCreate()` :

```java
        // Menu de la barre (entrées ajoutées aux étapes 5 et 6)
        MaterialToolbar toolbar = findViewById(R.id.toolbar);
        toolbar.setOnMenuItemClickListener(item -> false);
```

et le remplacer par :

```java
        // Menu de la barre (entrées ajoutées aux étapes 5 et 6)
        MaterialToolbar toolbar = findViewById(R.id.toolbar);
        toolbar.setOnMenuItemClickListener(item -> {
            if (item.getItemId() == R.id.action_historique) {
                startActivity(new Intent(this, HistoriqueActivity.class));
                return true;
            }
            return false;
        });
```

## 3. Résultat attendu

Une fois ce raccord fait (et l'étape 6 de B mergée), le listener final contient les
**deux** entrées, comme décrit à la section 6.4 du guide :

```java
        MaterialToolbar toolbar = findViewById(R.id.toolbar);
        toolbar.setOnMenuItemClickListener(item -> {
            int id = item.getItemId();
            if (id == R.id.action_historique) {
                startActivity(new Intent(this, HistoriqueActivity.class));
                return true;
            } else if (id == R.id.action_modele) {
                startActivity(new Intent(this, ModeleActivity.class));
                return true;
            }
            return false;
        });
```

C'est exactement cette divergence du même bloc de code entre les branches
`feature/android-historique` (A) et `feature/android-modele` (B) qui provoque le
3ᵉ conflit Git de l'étape 6.4.
