# 🎵 Spotify Music Clustering Project  
Unsupervised Learning with K-Means, PCA & Exploratory Data Analysis

---

### 1. Introduction  
This project applies **unsupervised learning** to cluster Spotify tracks using their audio features. The goal is to uncover hidden musical patterns, identify mood-based groupings, and understand how machine learning can help power recommendation systems.

---

### 2. Dataset Overview  
**Dataset:** Ultimate Spotify Tracks DB  
**Source:** https://www.kaggle.com/datasets/zaheenhamidani/ultimate-spotify-tracks-db  

- ~33MB CSV  
- ~230,000 tracks  
- Includes audio features such as:  
  - `danceability`, `energy`, `speechiness`  
  - `acousticness`, `instrumentalness`  
  - `liveness`, `valence`, `tempo`  
  - `duration_ms`  
- Metadata includes: track name, artist, genre (not always complete)

---

### 3. Data Cleaning & Preprocessing  
Key steps:

- Removed missing data  
- Focused on numerical audio features  
- Standardized all features using `StandardScaler`  
- Removed invalid durations/tempos  
- Prepared scaled data for PCA and clustering  

---

### 4. Exploratory Data Analysis (EDA)  
Visualizations created:

- Histograms of all audio features  
- Correlation heatmap  
- Boxplots for tempo, loudness, energy  
- Energy vs. valence scatterplot  

**Observations:**  
- Many features are skewed  
- Energy and loudness strongly correlate  
- Acousticness & instrumentalness relate closely  
- Features vary widely across tracks

---

### 5. Feature Selection  
Final features used for clustering:

- `danceability`  
- `energy`  
- `speechiness`  
- `acousticness`  
- `instrumentalness`  
- `liveness`  
- `valence`  
- `tempo`

---

### 6. Dimensionality Reduction (PCA)  
Performed PCA for visualization and noise reduction.

- **PC1 variance:** ~34.6%  
- **PC2 variance:** ~16.2%  
- **Combined:** ~50%  

PCA scatterplot revealed meaningful separation of track groups.

---

### 7. Choosing Number of Clusters  
Two methods were used:

#### ✔ Elbow Method  
- Bend observed around **K = 3**

#### ✔ Silhouette Score  
- Highest score (~0.31) at **K = 3**

**Chosen K:** 3 clusters

---

### 8. K-Means Clustering  
Model trained using scaled audio features.

Cluster distribution:
- **Cluster 0:** ~163k songs  
- **Cluster 1:** ~58k songs  
- **Cluster 2:** ~10k songs  

Cluster labels were added back into the dataset for interpretation.

---

### 9. Cluster Interpretation  

#### **Cluster 0 – “Energetic & Danceable”**
- High energy  
- High danceability  
- Higher tempo  
- Likely: pop, EDM, dance hits  

#### **Cluster 1 – “Acoustic / Instrumental”**
- High acousticness  
- High instrumentalness  
- Low energy  
- Likely: acoustic, classical, instrumental  

#### **Cluster 2 – “Emotional / Mid-Energy”**
- Medium energy  
- Higher liveness  
- Higher acousticness  
- Likely: indie, folk, emotional ballads  

---

### 10. Conclusions  
- K-Means successfully identified meaningful musical groups  
- PCA provided strong visualization insights  
- Audio features clearly form distinct clusters  
- Useful foundation for a simple recommendation system  

**Limitations:**  
- PCA loses information  
- Genre labels incomplete  
- Clustering sensitive to chosen features & scaling  

---

### 11. Future Work  
- Hierarchical clustering  
- UMAP nonlinear dimensionality reduction  
- KNN-based recommendation engine  
- Playlist-based clustering  
- Deep learning embeddings (autoencoders)


---

### 12. References  
- Zaheen Hamidani, *Ultimate Spotify Tracks DB*  
- Scikit-learn documentation  
- NumPy / Pandas documentation  
- Matplotlib & Seaborn documentation  

