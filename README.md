# M4 Time Series Forecasting — Prévision de séries temporelles

Projet de Data Science et d'Intelligence Artificielle réalisé en Python, comparant 7 modèles de prévision (statistiques, Machine Learning et Deep Learning) sur 100 séries trimestrielles du Challenge M4.

Le pipeline couvre le prétraitement des séries temporelles, l'entraînement des algorithmes et l'évaluation comparative des erreurs de prévision (sMAPE).

## Aperçu

![Aperçu des prévisions](apercu.gif)

---

## Résultats obtenus

| Modèle | Famille | sMAPE (%) |
| :--- | :--- | :---: |
| **Naive2 (Benchmark M4)** | Baseline statistique | **10.91** |
| **Transformer** | Deep Learning (PyTorch) | **31.68** |
| **SARIMA** | Statistique | **34.87** |
| **MLP** | Deep Learning (Keras) | **35.17** |
| **ARIMA** | Statistique | **35.26** |
| **LSTM** | Deep Learning (Keras) | **36.10** |
| **Gradient Boosting** | Machine Learning | **43.31** |
| **Random Forest** | Machine Learning | **47.66** |

### Analyse rapide
* **Meilleur modèle entraîné :** Le **Transformer** obtient la meilleure précision parmi les modèles appris (31.68 %) grâce au mécanisme d'attention.
* **Comparaison avec Naive2 :** Sur des séries trimestrielles courtes, les modèles complexes ont tendance à sur-apprendre, ce qui explique l'avance de la baseline désaisonnalisée `Naive2`.

## Modèles et technologies
* **Statistique :** ARIMA, SARIMA (`pmdarima`, `statsmodels`)
* **Machine Learning :** Random Forest, Gradient Boosting (`scikit-learn`)
* **Deep Learning :** MLP, LSTM (`TensorFlow / Keras`), Transformer (`PyTorch`)

## Source des données
Jeux de données officiels M4 Quarterly : [Mcompetitions/M4-methods](https://github.com)
