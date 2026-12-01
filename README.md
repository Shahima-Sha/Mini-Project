# 🛒 India E-Commerce Orders & Returns Analysis

An Excel + Power BI mini project analysing **165K+ order line items** from an Indian e-commerce store (Jan 2024 – Sep 2026). It looks at sales performance, customers, returns and delivery, and turns them into business recommendations.

---

## 📊 Dataset

> ⚠️ **Note:** The **raw dataset** and the **cleaned dataset** are **not included in this repository** because the files are too large to upload.
https://drive.google.com/file/d/1GNnZo284RK7qsZNt2rpJDdQlp9mKHP5e/view?usp=sharing
| | Raw Dataset | Cleaned Dataset |
|---|---|---|
| File | `india_ecommerce_orders_returns.csv` | `Cleaned_data_set.xlsx` |
| Rows | 165,157 | 165,157 |
| Columns | 56 | 36 (30 selected + 6 calculated) |
| Coverage | 90,000 orders · 19,892 customers | Same |

## 🧹 Data Cleaning (Excel)

1. **Duplicates:** No exact duplicates and no duplicate `Order ID + Item No` keys were found, so all rows were kept.
2. **Missing values:**
   - Blank Sale Event → "No Sale Event"
   - Blank Return Reason / Return Status → "Not Returned" / "No Return"
   - Blank Refund Amount → 0
   - Blank Actual Days and Review Rating were **kept blank on purpose** (item not delivered / not reviewed), so averages are not distorted.
3. **Formatting:** Text dates converted to real date-time, spaces trimmed, IDs set to upper case, TRUE/FALSE changed to Yes/No.
4. **Columns:** Kept the 30 columns needed for the analysis (out of 56).
5. **Calculated columns:** Order Date, Year Month, Discount Amount, Net Revenue, Delivery Delay Days, Return Flag.
6. **Excel analysis:** Top 100 Sales, Electronics Returns, a Pivot Table and a Pivot Summary with charts.

## 📈 Power BI Dashboard (6 pages)

| Page | What it shows |
|---|---|
| **Executive Overview** | KPIs (Revenue, Orders, Customers, AOV, Return Rate %), monthly revenue vs last year, revenue by Category, Region and Device |
| **Product Analysis** | Gross Sales, Quantity, Discount %, Category → Sub Category treemap, top Brands, Discount % vs Return Rate % scatter |
| **Customer Analysis** | Revenue per Customer, Coupon Usage %, revenue by City Tier and Age Group, orders by Gender, Return % and Cancel % by Payment Method |
| **Returns & Delivery** | Return Rate %, Total Refund, Cancel Rate %, On-Time Delivery %, Avg Rating, return reasons, delivery delay trend, on-time % by Region |
| **Category Details** | Drill-through page for one category: KPIs, revenue trend, sub-category table, top brands, return reasons |
| **Insight & Recommendation** | Key findings and recommendations for each page |

**Features:** Year / Category / Region slicers, page navigator, bookmarks, drill-through, time-intelligence (Revenue LY)

**Key DAX measures:** Total Revenue, Gross Sales, Total Orders, Total Customers, Total Quantity, Avg Order Value, Revenue LY, Revenue per Customer, Discount %, Coupon Usage %, Return Rate %, Returned Items, Total Refund, Cancel Rate %, On-Time Delivery %, Avg Delay Days, Avg Rating

## 💡 Key Insights

- **₹485.6M revenue** from 90K orders and 19.9K customers (AOV ₹5,395); revenue **grew 35%** in 2025 compared with 2024
- **Mobiles & Electronics** bring about 77% of revenue; the **South** region (about 35%) and the **Android App** (about 62%) lead
- **Fashion (Women 25%, Men 23%)** and **Footwear (22%)** have the highest return rates; the top reason is "Quality not as expected"
- **COD** has the highest return rate (15.2%) and cancel rate (5.8%); **UPI** is the top payment method (about 50%)
- Overall return rate is **12.6%** (₹43.4M refunded), on-time delivery is **76%**, and the average rating is **4.0 / 5**

## ✅ Recommendations

- Focus marketing on the app and the South region, and grow the weaker regions (Central, North-East)
- Bundle accessories with mobiles; add size charts and quality checks to reduce fashion returns
- Give prepaid/UPI offers to reduce COD orders, and run campaigns for Tier 2 and Tier 3 cities
- Improve logistics in the East and North (target 85% on-time delivery)

## 🛠️ Tools Used

Excel (cleaning, formulas, pivot tables) · Power BI Desktop · DAX

---

👩‍💻 **Author:** Shahima

