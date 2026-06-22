# Customer Segmentation — RFM & Clustering

**Unsupervised Learning · PCA + K-Means · Online Retail II dataset**

Customer segmentation of an e-commerce retailer using RFM analysis
(Recency, Frequency, Monetary) combined with dimensionality reduction (PCA)
and K-Means clustering. Segments are profiled and labelled for business use.

---

## Pipeline

```
Online Retail II (UCI)
        │
        ▼
Data Cleaning              ← drop null Customer IDs, negative quantities, zero prices
        │
        ▼
RFM Feature Engineering    ← Recency / Frequency / Monetary per customer
        │
        ▼
VIP Isolation              ← 98th percentile Monetary → separate "Whale" segment
        │
        ▼
Log Transformation         ← un-skew R, F, M distributions
        │
        ▼
StandardScaler             ← normalize to Mean=0, SD=1 (required for K-Means)
        │
        ▼
PCA (2 components)         ← dimensionality reduction for visualization
        │
        ▼
Elbow Method + Silhouette  ← determine optimal K (K=4 selected)
        │
        ▼
K-Means (K=4)              ← fit on scaled data, assign labels to original RFM
        │
        ▼
Cluster Profiling          ← mean R/F/M per segment + business naming
```

---

## Results

4 customer segments identified (+ VIP isolation):

| Segment | Recency | Frequency | Monetary | Label |
|---------|---------|-----------|----------|-------|
| Cluster 0 | Low | High | High | Champions |
| Cluster 1 | High | Low | Low | At Risk |
| Cluster 2 | Medium | Medium | Medium | Potential Loyalists |
| Cluster 3 | Low | Low | Low | New Customers |
| VIP | — | — | Top 2% | Big Spenders |

*See `customer_segments.csv` for full cluster assignments.*

---

## Dataset

**Online Retail II** — UCI Machine Learning Repository
- Source: [UCI Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) / [Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
- Format: `.xlsx`, not included in this repository due to size
- Transactions: UK-based retailer, December 2009 – December 2011

Download the file and place it in the project root:
```python
df = pd.read_excel('online_retail_II.xlsx', sheet_name='Year 2010-2011')
```

---

## Setup

```bash
# 1. Clone the repository
git clone https://github.com/kamilb222/customer-segmentation-rfm.git
cd customer-segmentation-rfm

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Download dataset and place online_retail_II.xlsx in project root

# 5. Run the notebook
jupyter notebook customer_segmentation.ipynb
```

---

## Tech Stack

`Python` · `pandas` · `NumPy` · `scikit-learn` (PCA, KMeans, StandardScaler, silhouette_score) · `matplotlib` · `seaborn`