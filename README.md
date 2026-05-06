# 🧠 Travaux Pratiques — Réseaux de Neurones

Collection de 5 TPs progressifs sur les réseaux de neurones, allant de l'implémentation from scratch avec NumPy jusqu'aux architectures CNN et RNN avec TensorFlow/Keras.

---

## 📂 Structure du repo

| Notebook | Sujet | Librairies |
|---|---|---|
| `TP1_classification.ipynb` | Perceptron Multicouches — Classification MNIST (from scratch) | NumPy |
| `TP1_regression.ipynb` | Perceptron Multicouches — Régression (from scratch) | NumPy, Matplotlib |
| `TP2_autoencoder.ipynb` | Autoencodeur sur MNIST | TensorFlow / Keras |
| `TP3_CNN.ipynb` | Réseau Convolutif (CNN) sur CIFAR-10 | TensorFlow / Keras |
| `TP4_RNN.ipynb` | Génération musicale avec un RNN/LSTM | TensorFlow |

---

## 📋 Détail des TPs

### TP1 — Perceptron Multicouches (from scratch)
Implémentation d'un MLP en utilisant **uniquement NumPy**, sans framework de deep learning.
- **Classification** : reconnaissance de chiffres manuscrits sur le dataset MNIST (70 000 images, 10 classes)
- **Régression** : approximation d'une fonction bruitée par un MLP
- Concepts couverts : forward pass, backpropagation, descente de gradient, fonctions d'activation

### TP2 — Autoencodeur
Construction d'un autoencodeur avec Keras pour la reconstruction et la compression de données sur MNIST.
- Architecture encoder / decoder avec couches denses
- Visualisation de l'espace latent

### TP3 — CNN (Convolutional Neural Network)
Classification d'images sur le dataset **CIFAR-10** (60 000 images 32×32, 10 classes).
- Couches Conv2D, MaxPooling, Flatten, Dense
- Entraînable sur GPU (Google Colab recommandé)

### TP4 — RNN (Recurrent Neural Network) — Génération musicale
Entraînement d'un RNN/LSTM sur des partitions en notation ABC pour **générer de nouvelles mélodies**.
- Modélisation de séquences temporelles
- Génération de texte caractère par caractère

---

## 🚀 Lancer les notebooks

### En local

```bash
# Cloner le repo
git clone https://github.com/valgentille/tp-reseaux-neurones.git
cd tp-reseaux-neurones

# Installer les dépendances
pip install -r requirements.txt

# Lancer Jupyter
jupyter notebook
```

### Sur Google Colab
Ouvre directement n'importe quel notebook depuis GitHub avec le bouton **Open in Colab** (pensez à activer le GPU dans *Édition > Paramètres du notebook > Accélérateur matériel > GPU*).

---

## 🛠️ Prérequis

- Python 3.8+
- Voir `requirements.txt` pour les dépendances complètes

---

## 📚 Datasets utilisés

| Dataset | Description | Taille |
|---|---|---|
| [MNIST](https://fr.wikipedia.org/wiki/Base_de_donn%C3%A9es_MNIST) | Chiffres manuscrits (0–9) | 70 000 images 28×28 |
| [CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html) | Images couleur (10 classes) | 60 000 images 32×32 |
| ABC Notation | Partitions musicales encodées en texte | — |
