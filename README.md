# SpamGuard

Projet de détection de SMS indésirables.

NOMS DES MEMBRES

1. TIBALE ASSER (IR)
2. KODA XAVIER (IR)

===== Naive Bayes =====
              precision    recall  f1-score   support

         ham      0.987     0.999     0.993       966
        spam      0.993     0.913     0.951       149

    accuracy                          0.987      1115
   macro avg      0.990     0.956     0.972      1115
weighted avg      0.988     0.987     0.987      1115

Matrice de confusion (lignes = réalité, colonnes = prédiction) [ham, spam] :
[[965   1]
 [ 13 136]]

===== Régression logistique =====
              precision    recall  f1-score   support

         ham      0.990     0.991     0.990       966
        spam      0.939     0.933     0.936       149

    accuracy                          0.983      1115
   macro avg      0.964     0.962     0.963      1115
weighted avg      0.983     0.983     0.983      1115

Matrice de confusion (lignes = réalité, colonnes = prédiction) [ham, spam] :
[[957   9]
 [ 10 139]]

>>> Modèle retenu : Naive Bayes
{
  "algorithme": "Naive Bayes",
  "exactitude": 0.9874,
  "precision_spam": 0.9927,
  "rappel_spam": 0.9128,
  "f1_spam": 0.951,
  "nb_entrainement": 4459,
  "nb_test": 1115,
  "date_entrainement": "2026-12-05 15:08"
}

P(spam)  Message
100.0%  WINNER!! You have won a 1000 cash prize. Call 09061701461 now to claim.
  0.0%  Hey, are we still meeting at the library at 5pm?
 79.0%  URGENT: your account is blocked. Send your PIN to unlock it.
  0.1%  Can you buy some bread on your way home please


