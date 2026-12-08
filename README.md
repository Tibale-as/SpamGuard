# SpamGuard

Application Android de **détection de SMS indésirables (spam / arnaque)**.
L'application mobile ne contient aucune intelligence artificielle : elle envoie le SMS à une
API Python (FastAPI), qui interroge un modèle **TF-IDF + Naive Bayes** entraîné sur le dataset
*SMS Spam Collection* (UCI), puis affiche un verdict vert ou rouge.

**Binôme**

1. TIBALE ASSER (IR)
2. KODA XAVIER (IR)

---

## 1. Architecture du dépôt

| Dossier | Rôle |
| :--- | :--- |
| `ml/` | Entraînement et évaluation du modèle (scikit-learn), sauvegarde du vectoriseur et du classifieur. |
| `api/` | Serveur web **FastAPI** exposant `/api/analyser`, `/api/modele` et `/api/sante`. |
| `android/` | Application Android (Java) : Retrofit, Repository, ViewModel/LiveData, RecyclerView. |

Flux d'une analyse :

```
SMS saisi → MainActivity → AnalyseViewModel → AnalyseRepository → Retrofit → API FastAPI → modèle
                                                                              ↓
                                   carte verte/rouge  ←  LiveData  ←  JSON {spam, label, probabilite_spam}
```

L'historique est conservé **en mémoire** dans `AnalyseRepository` (`MutableLiveData<List<Analyse>>`)
et affiché par l'écran Historique (`RecyclerView` + `ListAdapter`).

---

## 2. Résultats du modèle

Dataset *SMS Spam Collection* : **5 574** messages, dont **86,6 %** de `ham` et **13,4 %** de `spam`.
Découpage : **4 459** messages d'entraînement / **1 115** messages de test.

| Modèle | Exactitude | Précision spam | Rappel spam | F1 spam |
| :--- | ---: | ---: | ---: | ---: |
| **Naive Bayes** (retenu) | **0,987** | **0,993** | 0,913 | **0,951** |
| Régression logistique | 0,983 | 0,939 | 0,933 | 0,936 |

Matrices de confusion (lignes = réalité, colonnes = prédiction `[ham, spam]`) :

* Naive Bayes : `[[965, 1], [13, 136]]`
* Régression logistique : `[[957, 9], [10, 139]]`

Le **Naive Bayes** est retenu : meilleure exactitude, meilleure précision spam et meilleur F1.

---

## 3. Lancer l'API Python

```bash
# depuis la racine SpamGuard/
python -m venv .venv
.venv\Scripts\activate            # Windows
pip install -r requirements.TXT

cd api
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

* Documentation interactive : <http://127.0.0.1:8000/docs>
* Test de santé : <http://127.0.0.1:8000/api/sante>

> Le serveur doit **rester démarré** pendant les tests de l'application Android.

---

## 4. Lancer l'application Android

1. Ouvrir le dossier `android/` dans **Android Studio**.
2. Laisser Gradle faire le **Sync**.
3. Lancer un émulateur puis cliquer sur **Run**.

Adresse du serveur :

* **Émulateur Android** : `http://10.0.2.2:8000/` (déjà configuré dans `RetrofitClient`).
* **Téléphone réel en Wi-Fi** : remplacer par `http://IP_DU_PC:8000/` dans `RetrofitClient`
  et ajouter cette IP dans `res/xml/network_security_config.xml`.

---

## 5. Fonctionnalités de l'application

* **Écran d'analyse** : saisie ou collage du message, deux exemples prêts à l'emploi
  (« Arnaque » / « Message normal »), indicateur de chargement.
* **Carte de résultat** : verdict **Arnaque probable** (rouge) ou **Message fiable** (vert),
  pourcentage de confiance, conseil de sécurité, animation d'apparition.
* **Historique** : liste défilante des analyses (texte, verdict, heure, confiance),
  bouton **Tout effacer**, écran vide illustré.
* **À propos du modèle** : algorithme, date d'entraînement, exactitude, précision, rappel,
  F1 (tuiles avec barres de progression), tailles des jeux d'entraînement et de test.

---

## 6. Captures d'écran

| Analyse d'un spam | Analyse d'un message fiable |
| :---: | :---: |
| ![Spam](captures/spam.png) | ![Fiable](captures/fiable.png) |

| Historique | À propos du modèle |
| :---: | :---: |
| ![Historique](captures/historique.png) | ![Modèle](captures/modele.png) |

---

## 7. Limites connues

* L'historique est **perdu à la fermeture** de l'application (stockage en RAM uniquement) ;
  une persistance via **Room** ou des SharedPreferences serait nécessaire.
* Le modèle est entraîné uniquement sur des SMS **anglais** : un message d'arnaque en français
  est souvent classé `ham`.
* La connexion HTTP locale n'est autorisée que pour l'émulateur (`10.0.2.2`) et l'IP déclarée
  dans `network_security_config.xml`.

---

## 8. Réponses aux questions de cours

Voir le fichier [`REPONSES.md`](REPONSES.md).
