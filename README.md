# 🛒 Market Basket Analysis & Product Recommendation System

## 📌 Overview

This project implements **Market Basket Analysis (MBA)** using the **Apriori Algorithm** and **Association Rule Mining** to discover relationships between products frequently purchased together. The system also includes a product recommendation engine, network-based product affinity analysis, visualizations, and automated Excel report generation.

The goal is to help retailers understand customer purchasing behavior, improve cross-selling strategies, optimize product placement, and increase revenue.

---

## 🚀 Features

### Core Analytics

* Transaction Data Processing
* One-Hot Encoding of Market Baskets
* Frequent Itemset Mining using Apriori
* Association Rule Generation
* Support, Confidence, and Lift Analysis

### Product Recommendation Engine

* Rule-based product recommendations
* Cross-selling suggestions
* Interactive product lookup

### Data Visualization

* Top Frequently Purchased Products
* Association Rule Analysis
* Product Correlation Heatmaps
* Market Basket Insights

### Product Affinity Network Analysis

* Product relationship graph using NetworkX
* Product centrality analysis
* Identification of highly connected products

### Automated Reporting

* Excel report generation using OpenPyXL
* Multiple worksheets for:

  * Association Rules
  * Strong Rules
  * Business Insights

---

## 🛠️ Tech Stack

| Category                | Technology          |
| ----------------------- | ------------------- |
| Programming Language    | Python              |
| Data Processing         | Pandas, NumPy       |
| Visualization           | Matplotlib, Seaborn |
| Association Rule Mining | Mlxtend             |
| Network Analysis        | NetworkX            |
| Excel Reporting         | OpenPyXL            |
| Development Environment | Google Colab        |

---

## 📂 Project Structure

```text
Market-Basket-Analysis/
│
├── Market_Basket_Analysis.ipynb
├── README.md
├── requirements.txt
├── association_rules.csv
├── Market_Basket_Report.xlsx
└── dataset/
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/market-basket-analysis.git
cd market-basket-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Open the notebook in Google Colab or Jupyter Notebook:

```bash
jupyter notebook
```

Run all cells sequentially to:

1. Load transaction data
2. Generate frequent itemsets
3. Create association rules
4. Visualize insights
5. Generate recommendations
6. Build product affinity networks
7. Export Excel reports

---

## 📊 Evaluation Metrics

### Support

Measures how frequently an itemset appears in the dataset.

### Confidence

Measures the likelihood that a customer purchases Product B after purchasing Product A.

### Lift

Measures the strength of an association compared to random chance.

---

## 📈 Example Business Insights

* Customers purchasing Bread and Butter frequently also purchase Milk.
* Products with high centrality scores act as key cross-selling opportunities.
* Strong association rules can be used for bundle creation and shelf optimization.

---

## 🕸️ Network Analysis

The project builds a product affinity graph where:

* Nodes represent products
* Edges represent associations
* Edge weights represent lift scores

This helps identify:

* Popular products
* Product clusters
* Cross-selling opportunities
* Product influence within the basket ecosystem

---

## 📑 Automated Excel Reporting

The system automatically generates:

### Association Rules Sheet

* Antecedents
* Consequents
* Support
* Confidence
* Lift

### Business Insights Sheet

* Top recommendation opportunities
* Strong cross-selling relationships

---

## 🎯 Business Applications

* Retail Analytics
* E-Commerce Recommendations
* Supermarket Shelf Optimization
* Product Bundling
* Cross-Selling Campaigns
* Customer Behavior Analysis

---

## 🔮 Future Enhancements

* FP-Growth Algorithm
* Streamlit Dashboard
* Real Retail Datasets
* Customer Segmentation
* Time-Series Basket Analysis
* Power BI Integration
* Real-Time Recommendation Engine

---

## 📷 Sample Outputs

* Frequent Itemsets
* Association Rules
* Product Correlation Heatmaps
* Product Affinity Networks
* Recommendation Results
* Excel Reports

---

## 📚 Learning Outcomes

Through this project, the following concepts are demonstrated:

* Association Rule Mining
* Frequent Pattern Analysis
* Retail Data Analytics
* Network Analysis
* Recommendation Systems
* Business Intelligence Reporting
* Data Visualization

---

## 👨‍💻 Resume Description

Developed a Market Basket Analysis and Product Recommendation System using Apriori Algorithm and Association Rule Mining to identify purchasing patterns and generate cross-selling recommendations. Implemented product affinity network analysis using NetworkX, automated Excel reporting with OpenPyXL, and built data visualizations to support business decision-making.

---

## 📄 License

This project is available for educational and portfolio purposes.
