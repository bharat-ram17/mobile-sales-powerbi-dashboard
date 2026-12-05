# 📱 Mobile Sales Analysis Dashboard | Power BI

> An interactive 6-page Power BI dashboard that answers 10 business questions on mobile phone sales, pricing, customer preferences and brand competition.

---

## 🎯 Business Problem
An e-commerce company wants to improve its mobile phone offering, pricing and marketing.
This dashboard helps management decide:
- 🏆 Which brands and models to push
- 💸 Whether discounts actually drive sales
- ⚙️ Which features customers buy most
- ⭐ How ratings relate to sales

---

## 📂 Dataset
- 📊 430 mobile phone listings across 5 brands (Apple, Samsung, Xiaomi, Realme, Poco)
- 🔧 Fields: price, discount %, units sold, ratings, review count, RAM, ROM, battery, screen size, processor, cameras, colour
- ✅ No missing values

---

## 🛠️ Tools Used
- **Power BI**
- **DAX**

---

## 🧮 Approach
- ➕ Created a separate `_Measures` table with DAX measures: Total Sales, Total Units, Avg Price, Avg Discount %, Avg Rating, Total Reviews, Average Sales
- 💰 Total Sales = `sales_price × sales_quantity` (the dataset has no sales column)
- 🧱 Added calculated columns:
  - **Price Segment:** Budget (under 15K), Mid-range (15K to 30K), Premium (above 30K)
  - **Battery Bucket:** under 4000, 4000-4999, 5000-5999, 6000+ mAh
  - **Brand Group:** Apple, Samsung, Xiaomi, Others (Realme + Poco)
- 🎛️ Added slicers and Top N filters for interactivity
- 📄 Built 6 pages, each answering a specific question

---

## 📑 Dashboard Pages
- **1️⃣ Sales Performance:** top brands, top models, average sales
- **2️⃣ Pricing & Discounts:** discount by brand, price by brand, discount vs sales, budget vs premium
- **3️⃣ Customer Preferences:** RAM, ROM and battery vs units sold
- **4️⃣ Customer Feedback:** ratings, reviews, rating vs sales
- **5️⃣ Market Trends:** Apple vs Samsung vs Xiaomi vs Others
- **6️⃣ Insights:** answers to all 10 business questions

---

## 🔍 Key Insights
- 🥇 **Top brand by sales:** Realme (5.26bn)
- 📱 **Top model by sales:** iPhone XR (2.0bn)
- 💎 **Highest average sales per listing:** Apple (83M)
- 🏷️ **Highest average discount:** Poco (16.21%)
- 📉 **Discount vs sales:** weak link (correlation about 0.15), so bigger discounts do not guarantee more sales
- 🧠 **Most popular RAM:** 6 GB (441.98K units), then 4 GB (412.01K)
- 🔋 **Battery vs sales:** no clear pattern (correlation about -0.03)
- ⭐ **Highest average rating:** Apple (4.56)
- 💬 **Most reviewed model:** C2 (72K reviews)
- ⚔️ **Apple vs Samsung vs Xiaomi vs Others:**
  - Sales: Others (8.8bn)
  - Rating: Apple (4.56)
  - Pricing: Apple (58K average)
- 🛒 **Budget phones** (under 15K) make up about 67% of units sold

---

## 📌 Assumptions
- Each row is treated as one product listing
- Price and battery groups are my own cut-offs
- "Others" = Realme + Poco, since the data has only 5 brands

---

## 🖼️ Screenshots

### 1️⃣ Sales Performance
![Sales](screenshots/01_sales.png)

### 2️⃣ Pricing & Discounts
![Pricing](screenshots/02_pricing.png)

### 3️⃣ Customer Preferences
![Preferences](screenshots/03_preferences.png)

### 4️⃣ Customer Feedback
![Feedback](screenshots/04_feedback.png)

### 5️⃣ Market Trends
![Market Trends](screenshots/05_market_trends.png)

### 6️⃣ Insights
![Insights](screenshots/06_insights.png)

---

## 📁 Repository Structure
```
├── README.md
├── Mobile_Sales_Dashboard.pbix
├── Mobile_Sales_Dashboard.pdf
├── data/
│   └── Mobile_Dataset.xlsx
└── screenshots/
    ├── 01_sales.png
    ├── 02_pricing.png
    ├── 03_preferences.png
    ├── 04_feedback.png
    ├── 05_market_trends.png
    └── 06_insights.png
```

---

## 🚀 How to View
- 👀 **Quick look:** open `Mobile_Sales_Dashboard.pdf` (no software needed)
- 🖥️ **Full interactive version:** download `Mobile_Sales_Dashboard.pbix` and open it in **Power BI Desktop** (free)
