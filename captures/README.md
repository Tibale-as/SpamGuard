# Captures d'écran — Release v1.0

Déposer ici les **4 captures** prises sur l'émulateur, avec exactement ces noms :

| Fichier | Écran à capturer |
| :--- | :--- |
| `spam.png` | Écran principal après analyse du SMS d'exemple « Arnaque » (carte rouge « Arnaque probable »). |
| `fiable.png` | Écran principal après analyse du SMS d'exemple « Message normal » (carte verte « Message fiable »). |
| `historique.png` | Écran **Historique** avec au moins 2 analyses dans la liste. |
| `modele.png` | Écran **À propos du modèle** (métriques chargées depuis `/api/modele`). |

## Comment les prendre

1. Démarrer l'API : `uvicorn main:app --reload --host 0.0.0.0 --port 8000`.
2. Lancer l'application dans un émulateur Android Studio.
3. Sur l'écran de l'émulateur : bouton **Capture** (icône appareil photo) ou `Ctrl + S`.
4. Enregistrer l'image dans ce dossier avec le nom indiqué ci-dessus.
5. Puis committer :

```bash
git add captures
git commit -m "docs: ajout des captures d'ecran"
```
