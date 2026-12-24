# 📈 M4 Time Series Forecasting — Quarterly Benchmark

Benchmark comparatif de **7 approches de prévision de séries temporelles** (statistiques, Machine Learning et Deep Learning) évaluées sur un échantillon de 100 séries trimestrielles (*Quarterly*) issues de la compétition internationale **M4**.

![Aperçu des prévisions](forecast_demo.gif)

---

## 🎯 Objectif du projet
L'objectif est d'évaluer la capacité de généralisation de différentes familles d'algorithmes sur des séries économiques et démographiques à faible fréquence (trimestrielle) avec un horizon de prévision de **8 trimestres (2 ans)**.

---

## 📊 Résultats & Analyse (sMAPE)

La métrique principale utilisée est le **sMAPE** (*Symmetric Mean Absolute Percentage Error* — plus le score est bas, plus la prévision est précise).

| Rang | Modèle | Famille | sMAPE (%) | Écart vs Naive2 |
| :---: | :--- | :--- | :---: | :---: |
| 🏆 | **Naive2 (Benchmark M4)** | Baseline statistique | **10.91** | — |
| 1 | **Transformer** | Deep Learning (PyTorch) | **31.68** | +20.77 pts |
| 2 | **SARIMA** | Statistique | **34.87** | +23.96 pts |
| 3 | **MLP** | Deep Learning (Keras) | **35.17** | +24.26 pts |
| 4 | **ARIMA** | Statistique | **35.26** | +24.35 pts |
| 5 | **LSTM** | Deep Learning (Keras) | **36.10** | +25.19 pts |
| 6 | **Gradient Boosting** | Machine Learning | **43.31** | +32.40 pts |
| 7 | **Random Forest** | Machine Learning | **47.66** | +36.75 pts |

### 💡 Enseignements clés
* **Meilleur modèle entraîné :** Le **Transformer** surpasse les approches récurrentes (LSTM) et statistiques classiques (SARIMA) grâce à son mécanisme d'attention qui capte mieux les dépendances globales.
* **Pourquoi Naive2 reste devant :** Ce résultat illustre un enseignement majeur du Challenge M4 : sur des séries trimestrielles courtes (souvent < 50 points), les modèles complexes souffrent de sur-apprentissage (*overfitting*) et peinent à extrapoler les tendances non stationnaires, contrairement à une baseline désaisonnalisée robuste.
* **Limites des arbres de décision :** Random Forest et Gradient Boosting ne peuvent pas extrapoler de tendance en dehors de la plage des valeurs d'entraînement sans différenciation préalable.

---

## 🛠️ Architecture & Modèles implémentés

* **Approches Statistiques :** `ARIMA`, `SARIMA` avec recherche automatique d'hyperparamètres (`pmdarima`).
* **Machine Learning Tabulaire :** `Random Forest`, `Gradient Boosting` via création de fenêtres glissantes (*lag features*).
* **Deep Learning :** 
  * `MLP` (Perceptron Multicouche) et `LSTM` sous **TensorFlow / Keras**.
  * Architecture `Transformer` (Encoder-Decoder / Self-Attention) implémentée sous **PyTorch**.

---

## 🚀 Installation & Utilisation

```bash
# Cloner le dépôt
git clone https://github.com
cd M4-TimeSeries-Forecasting

# Installer les dépendances
pip install -r requirements.txt
```

Ouvrez ensuite le notebook principal `ChallengeM4_.ipynb` pour reproduire le prétraitement, l'entraînement et l'évaluation.

---

## 🧰 Stack Technique
`Python` · `PyTorch` · `TensorFlow / Keras` · `Scikit-learn` · `Statsmodels` · `pmdarima` · `Pandas` · `NumPy`

## 📂 Source des données
Les jeux de données officiels M4 Quarterly proviennent du dépôt [Mcompetitions/M4-methods](https://github.com).
