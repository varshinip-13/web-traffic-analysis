# 📊 Web Traffic Analytics
### Virtual Worklabs Internship — Task 3

---

## 📌 Objective
Examine website traffic data to understand user behavior. Identify key metrics such as page views, session duration, and drop-off points. Map user journeys to uncover insights that can improve engagement.

---

## 🗂️ Repository Structure

```
web-traffic-analytics/
├── data/
│   └── web_traffic_data.csv       # Website traffic dataset (Jan 2024)
├── notebooks/
│   └── web_traffic_analysis.ipynb # Full analysis notebook
├── outputs/
│   ├── pageviews_by_page.png      # Page views bar chart
│   ├── session_duration.png       # Session duration analysis
│   ├── bounce_exit_rates.png      # Bounce & exit rate comparison
│   ├── user_journey_funnel.png    # Conversion funnel chart
│   ├── traffic_sources.png        # Traffic source breakdown
│   └── device_comparison.png     # Desktop vs Mobile comparison
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 📈 Key Metrics Analyzed

| Metric | Description |
|--------|-------------|
| Page Views | Total visits per page per day |
| Unique Visitors | Distinct users per page |
| Session Duration | Average time spent on each page |
| Bounce Rate | % of single-page sessions |
| Exit Rate | % of sessions ending on a page |
| Traffic Source | Organic, Paid, Direct, Social, Referral |
| Device Type | Desktop vs Mobile |

---

## 🔍 Key Insights

1. **Home page** receives the most traffic (~11,000 views/week)
2. **Blog** has the highest session engagement (~7.5 mins avg)
3. **Contact & About** pages have the highest bounce rates (>55%) — need optimization
4. **Checkout conversion** is ~27% of Home visitors — funnel leakage at Pricing stage
5. **Organic search** is the top traffic source
6. **Desktop users** show longer session durations than Mobile users

---

## 💡 Recommendations

- Add clear CTAs on Blog to route users to Products/Pricing
- Redesign Contact page to reduce bounce rate
- Improve mobile UX — lower engagement observed
- A/B test the Pricing page to reduce Checkout drop-off
- Invest more in Organic SEO — highest traffic volume source

---

## 🛠️ Tools & Libraries

- **Python 3.10**
- **pandas** — data manipulation
- **numpy** — numerical operations
- **matplotlib** — visualizations
- **seaborn** — statistical plots

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/web-traffic-analytics.git
cd web-traffic-analytics

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook notebooks/web_traffic_analysis.ipynb
```

---

## 👤 Author
**[Your Name]**  
Virtual Worklabs Internship | Task 3 | 2024
