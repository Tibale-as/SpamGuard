# Réponses aux questions de cours — TP SpamGuard

## 1. Exactitude trompeuse sur un dataset déséquilibré (Étape 1)
Le dataset *SMS Spam Collection* contient environ **86,6 %** de messages normaux (`ham`) et seulement **13,4 %** de spams. Un modèle naïf qui répondrait systématiquement `ham` sans analyser le texte obtiendrait une exactitude (*accuracy*) de **86,6 %**. L'exactitude seule est donc trompeuse sur des données déséquilibrées car elle masque l'incapacité totale du modèle à détecter la classe minoritaire (0 % des arnaques interceptées).

## 2. Faux positif vs Faux négatif en détection d'arnaques (Étape 1)
Pour un filtre anti-arnaque, l'erreur la plus grave est le **faux négatif** (laisser passer un vrai spam en le classant comme fiable), car l'utilisateur risque de cliquer sur un lien frauduleux ou de divulguer son code Mobile Money. Un **faux positif** (bloquer ou signaler à tort un SMS légitime) est moins critique tant que le message n'est pas supprimé automatiquement. Il faut donc surveiller en priorité le **rappel (*recall*)** sur la classe `spam`, tout en maintenant un bon **score F1** pour limiter les fausses alertes.

## 3. Persistance de l'historique après fermeture de l'application (Étape 5)
Lorsque l'on ferme complètement l'application et qu'on la rouvre, **l'historique devient vide**. En effet, dans `AnalyseRepository`, la liste des analyses est conservée uniquement en mémoire vive (RAM) dans un `MutableLiveData<List<Analyse>>`. Dès que le processus Android est détruit, cette mémoire est libérée. Pour conserver l'historique de façon permanente, il faut utiliser une base de données locale persistante comme **Room** (SQLite), ou sauvegarder la liste en JSON dans les **SharedPreferences** / un fichier local.

## 4. Test d'un SMS d'arnaque rédigé en français (Étape 4)
Lorsqu'on soumet un SMS frauduleux rédigé en français (ex. : *« Félicitations ! Vous avez gagné 500 000 FCFA. Envoyez votre code PIN Orange Money pour recevoir votre gain »*), le modèle le classe à tort comme **Message fiable (`ham`)**. Cela s'explique par le fait que le vectoriseur **TF-IDF** a été entraîné uniquement sur un corpus en anglais (*SMS Spam Collection*). Les mots français sont absents de son vocabulaire et sont donc ignorés lors de la vectorisation, ce qui pousse le classifieur à prédire la classe majoritaire (`ham`). Pour résoudre cette limite, il faudrait réentraîner le modèle avec un dataset francophone ou multilingue.
