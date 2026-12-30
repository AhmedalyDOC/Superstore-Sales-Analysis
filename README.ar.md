# 📊 Superstore Analytics | Power BI Dashboard

[English](README.md) | **العربية**

تقرير Power BI تفاعلي لتحليل **المبيعات** و**ربحية المنتجات** لمتجر Superstore خلال الفترة (2014–2017).

## 📑 صفحات التقرير

### Home
الصفحة الرئيسية، وبها أزرار للانتقال إلى صفحتي التحليل.

![Home Page](images/home.png)

### Sales Overview
- **KPIs:** ‏Total Sales و Total Profit و Total Quantity، مع أسهم تتغير مقارنةً بالسنة الماضية بجانب المبيعات والربح.
- **Charts:** المبيعات حسب Quarter و Month و Sub-Category.
- **Filters:** ‏Year و Category و Segment و City.

![Sales Overview](images/sales-overview.png)

### Product Analysis
- **KPIs:** ‏Most Profitable Product و Best Selling Product و Total Categories و Total Products (على مستوى Sub-Category).
- **Charts:** ‏Sales by Category و Profit by Category و Profit by Sub-Category و Treemap لأعلى 10 Sub-Categories.

![Product Analysis](images/product-analysis.png)

## ✨ الخصائص التفاعلية
- **Navigation Buttons** للتنقل بين Home و Sales Overview و Product Analysis.
- **Filter Panel** تظهر وتختفي باستخدام Bookmarks، وبها زر Clear All Slicers.
- **Custom Tooltips** لمقارنة المبيعات والربح بالسنة الماضية.
- **Drillthrough** إلى صفحة Why التي تحتوي على Decomposition Tree.
- **Conditional Formatting** يلوّن الشارتات حسب الأداء مقارنةً بالسنة الماضية.

## 🧮 Data Model و DAX
- **Calendar Table** تغطي الفترة الزمنية للبيانات ومرتبطة بجدول المبيعات.
- **Base Measures:** ‏`Total Sales` و `Total Profit`.
- **Time Intelligence:** حساب مبيعات وربح السنة الماضية باستخدام `CALCULATE`.
- **Dynamic Indicators:** معادلات `IF` لتحديد اتجاه السهم ولونه.
- **Top Performers:** معادلات باستخدام `VAR` لإظهار أكثر منتج مبيعًا وأكثر منتج ربحًا.

## 💡 أهم الـ Insights
- إجمالي المبيعات **$2.30M** والربح **$286K** (‏Profit Margin ‏12.5%).
- **Phones** الأعلى مبيعًا، بينما **Copiers** الأعلى ربحًا.
- **Furniture** مبيعاتها قوية لكن هامش ربحها **2.5%** فقط.
- **Tables** أكبر مصدر للخسارة (حوالي **‎-$18K**).

## 🎨 الألوان المستخدمة
| Color | Hex |
|---|---|
| Green | `#1C7851` |
| Orange | `#EE7330` |

## 🛠️ الأدوات
Power BI Desktop · Power Query · DAX

## 👤 إعداد
**Ahmed Aly** · [LinkedIn](https://www.linkedin.com/in/ahmedsena/)
