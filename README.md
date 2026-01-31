# 📘 Mini-Projet

🖼️ Projet de Reconnaissance d’Images par Classification

Ce mini-projet consiste à construire un modèle de classification d’images sur le dataset CIFAR-10 en utilisant un EfficientNetB0 pré-entraîné. Le modèle est optimisé pour être rapide tout en conservant une bonne performance.

---

# 📌 Objectif

Construire un modèle de reconnaissance d’images capable de classer des images en 10 catégories.

- Utiliser le transfert learning avec EfficientNetB0.

- Appliquer une augmentation légère pour améliorer la robustesse.

- Évaluer les performances via une accuracy, un rapport de classification et une matrice de confusion.

---

# 🧠 Dataset

- Le dataset utilisé est CIFAR-10, contenant :

- 60 000 images couleur 32x32

- 10 classes :

  - Avion, Auto, Oiseau, Chat, Cerf, Chien, Grenouille, Cheval, Bateau, Camion
---
# 🧩 Structure du projet
```text
.
├── README.md
├── cifar10_fast_efficientnet.ipynb
├── cifar10_fast_model.h5
└── test-model.ipynb
```
---

# 🧠 Modèle

Le modèle utilise :

- EfficientNetB0 (pré-entraîné sur ImageNet)

- Bloc de data augmentation

- GlobalAveragePooling

- Dense + Dropout

- Softmax (10 classes)

Le réseau est entraîné sur 20 000 images pour accélérer l’exécution.

---

# 🧪 Résultats

Le modèle affiche :

- Accuracy sur le dataset test

- Rapport de classification (precision, recall, f1-score)

- Matrice de confusion

- Prédiction visuelle sur une image aléatoire

---

# 📦 Sauvegarde du modèle

Le modèle est sauvegardé sous :

```
cifar10_fast_model.h5
```

---

# 🔥 Améliorations possibles

- Débloquer une partie de EfficientNet pour fine-tuning

- Ajouter une augmentation plus forte (rotation, zoom, etc.)

- Entraîner sur tout le dataset (50 000 images)

- Utiliser un scheduler de learning rate

---

## Clone
Clonez le projet :
```
https://github.com/Abdessamad-SAFIH/Projet-de-Reconnaissance-d-Images-par-Classification
```
---
## Auteur

🧠 Author: Abdessamad SAFIH

📅 Year: 2025-2026