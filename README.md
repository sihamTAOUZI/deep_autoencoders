#  Exploration des Autoencodeurs Profonds : Visualisation et Analyse

Ce projet propose un **tutoriel complet** sur la conception, l’entraînement et l’évaluation d’**autoencodeurs** à l’aide de **Keras** et du jeu de données **Fashion-MNIST**.  
Il met en œuvre plusieurs architectures — du modèle simple à l’autoencodeur profond — et illustre leurs performances via des visualisations et des analyses détaillées.

---

##  Contenu du projet

Le tutoriel couvre les étapes suivantes :

1. **Préparation des données**
   - Chargement et normalisation du dataset *Fashion-MNIST*.
   - Visualisation d’échantillons.

2. **Autoencodeur simple (Vanilla)**
   - Architecture monocouche.
   - Entraînement et reconstruction d’images.

3. **Autoencodeur régularisé (L1 Sparsity)**
   - Introduction de la régularisation L1 pour la parcimonie des activations.
   - Évaluation de l’impact sur la reconstruction.

4. **Autoencodeur profond (Deep Autoencoder)**
   - Réduction progressive de la dimension (784 → 128 → 64 → 32).
   - Reconstruction et représentation latente via **t-SNE**.

5. **Visualisation et évaluation**
   - Comparaison des images originales et reconstruites.
   - Analyse des embeddings produits par les encodeurs.

6. **Corrections et améliorations**
   - Ajustements de compatibilité avec les versions récentes de Keras/TensorFlow.
   - Corrections des callbacks, des chemins de sauvegarde, et des architectures.

