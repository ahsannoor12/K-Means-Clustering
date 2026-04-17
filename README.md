# 🧠 Lab 3: K-Means Clustering with Real Sales Data

A beginner-friendly Jupyter Notebook lab that teaches **K-Means clustering** through a hands-on customer segmentation project using simulated Amazon sales data.

---

## 📌 Overview

This lab walks through a complete machine learning workflow — from creating a dataset to interpreting business insights — using the K-Means clustering algorithm. Students learn how companies like Amazon, Netflix, and Spotify group customers based on their behavior.

---

## 🎯 Learning Objectives

By the end of this lab, you will be able to:

- Create and explore a dataset in Python
- Apply K-Means clustering using `scikit-learn`
- Visualize cluster results with scatter plots and bar charts
- Interpret clusters and translate them into business decisions

---

## 🗂️ Dataset

The dataset is generated directly in the notebook (no external file required). It simulates Amazon order data with the following columns:

| Column    | Description                          |
|-----------|--------------------------------------|
| `OrderID` | Unique identifier for each order     |
| `Amount`  | Purchase amount in USD               |
| `Category`| Product category (encoded as 1, 2, 3)|

- **Total records:** ~599 orders
- **Features used for clustering:** `Amount` and `Category`

---

## 🔧 Technologies Used

| Library       | Purpose                        |
|---------------|--------------------------------|
| `pandas`      | Data creation and manipulation |
| `scikit-learn`| K-Means clustering algorithm   |
| `matplotlib`  | Data visualization             |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.x installed along with the required libraries:

```bash
pip install pandas scikit-learn matplotlib notebook
```

### Running the Notebook

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook KMeans_Clustering.ipynb
   ```

3. Run each cell sequentially using **Shift + Enter** or the **Play** button.

---

## 📋 Lab Steps

| Step | Description |
|------|-------------|
| 1  | Import libraries |
| 2  | Create the sales dataset |
| 3  | Explore and summarize the data |
| 4  | Prepare features for clustering |
| 5  | Create the K-Means model (`n_clusters=4`) |
| 6  | Train the model and predict clusters |
| 7  | Analyze cluster centers (centroids) |
| 8  | Count orders per cluster |
| 9  | Inspect sample orders from each cluster |
| 10 | Plot basic scatter chart |
| 11 | Create professional visualization |
| 12 | Build a bar chart of cluster sizes |
| 13 | Assign business names to clusters |
| 14 | Export results to CSV (optional) |

---

## 📊 Sample Output

After running the notebook, clusters are interpreted as customer segments:

| Cluster | Customer Type     | Avg. Spending | Marketing Strategy                          |
|---------|-------------------|---------------|---------------------------------------------|
| 0       | 💰 Budget          | ≤ $150        | Offer discounts to encourage larger orders  |
| 1       | 🛒 Regular         | ≤ $250        | Loyalty rewards & personalized suggestions  |
| 2       | ⭐ Premium         | > $250        | VIP treatment & exclusive products          |

---

## ✏️ Exercises

Try these challenges to deepen your understanding:

1. **Change the cluster count** — Modify `n_clusters` in Step 5 and observe the effect.
2. **Add more data** — Include high-value orders ($500–$600) and re-run.
3. **Use two features** — Cluster on both `Amount` and `Category` together.

---

## 📁 File Structure

```
📦 your-repo-name/
 ┣ 📓 KMeans_Clustering.ipynb   # Main lab notebook
 ┗ 📄 README.md                 # This file
```

---

## 📄 License

This project is intended for **educational purposes**. Feel free to use and adapt it for learning or teaching.

---

## 🙋 Author

Created as part of a Machine Learning course lab series.  
Feel free to open an issue or submit a pull request for improvements!
