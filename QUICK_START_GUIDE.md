# 🚀 Energy Load Forecast Dashboard - Quick Start Guide

## ⚡ Get Started in 2 Minutes

### Step 1: Launch the Dashboard
```bash
cd E:\Decodex
streamlit run app.py
```

**Expected Output:**
```
  You can now view your Streamlit app in your browser.

  Local URL: http://localhost:8501
  Network URL: http://192.168.x.x:8501
```

### Step 2: Open Browser
Navigate to: **http://localhost:8501**

### Step 3: Explore the Dashboard
Click through the 5 tabs to explore all features:
- 📊 **Dashboard** - Real-time metrics and visualizations
- 📈 **Backtest Metrics** - Historical performance analysis
- 🛡️ **Risk Strategy** - Cost optimization recommendations
- 📚 **Documentation** - Complete model details
- 💾 **Data Preview** - View data and make predictions

---

## 📊 Understanding the Dashboard

### **Tab 1: Dashboard** 📊
Your go-to real-time monitoring view

**Top Section - KPIs:**
- **MAE (kW):** Mean absolute error (aim for <7)
- **RMSE (kW):** Root mean squared error (penalties large errors more)
- **Bias (%):** Over (+) or under (-) forecasting tendency
- **P95 Error (kW):** Worst 5% of forecast errors

**Penalties Section:**
- **Total Penalty (₹):** Sum of all forecast errors × 10
- **Peak Penalty:** Cost during 08:00-22:00
- **Off-Peak Penalty:** Cost during 22:00-08:00
- **Model Status:** ✅ Loaded = Model ready to predict

**Main Chart:**
- Shows actual (blue) vs predicted (orange) with shaded confidence band
- Gray shading = 95% confidence interval
- Use to spot systematic over/under-forecasting

**Bottom Charts:**
- **Error Distribution:** Shows forecast error patterns
- **Peak vs Off-Peak:** Compares timing periods
- **Hourly Pattern:** Which hours are hardest to forecast

---

### **Tab 2: Backtest Metrics** 📈
Comprehensive historical performance analysis

**What to Look For:**
1. **Summary Table** at top:
   - Compare Overall vs Peak vs Off-Peak performance
   - Peak typically 20-30% worse than off-peak
   - Note the Bias: positive = over-forecast

2. **Penalty Chart:**
   - Shows which hours incur highest costs
   - Spike in 16:00-20:00? That's ultra-peak risk
   - Use for budgeting expected costs

3. **Baseline Comparison:**
   - Baseline = "dumb" forecast (same time yesterday)
   - If model MAE > Baseline MAE → model underperforming
   - If model is better → shows true value

4. **Daily Trend:**
   - Red line = daily MAE (should be stable)
   - Orange line = daily penalty cost
   - Look for patterns or degradation

---

### **Tab 3: Risk Strategy** 🛡️
Strategic recommendations for cost savings

**Read This Section If:**
- You want to minimize forecast-error costs
- You have flexibility in forecast adjustments
- You're planning reserves or contracts

**4 Sections:**

**A. Bias Positioning:**
- Shows if model over or under-forecasts
- Recommendation to adjust (if needed)
- Estimated penalty savings shown

**B. Quantile Approach:**
- Shows different forecast percentiles
- 50th = balanced (current expectation)
- 75th = conservative (safer but more expensive)
- Recommendation: Use 60-65% for peak hours

**C. Peak-Hour Mitigation:**
- Focus on 16:00-20:00 ultra-peak window
- Action items: adjust forecast, maintain reserves, contracts
- This window has highest cost impact

**D. Strategy Comparison:**
- Shows 5 different strategies ranked by cost
- Current model vs alternatives
- Expected penalty reduction for each
- **Bottom line:** Implement "Peak-Optimized Strategy" = 15% savings

---

### **Tab 4: Documentation** 📚
Professional model documentation

**5 Read-Only Sections:**

**Approach:** How the model works
- Gradient boosting with XGBoost/LightGBM
- 15-minute resolution forecasting
- Goal: minimize errors to reduce penalties

**Features:** What inputs the model uses
- Time-based (hour, day, month)
- Load-based (previous values)
- Weather (temperature, humidity, cloud)
- Importance: Temperature > Hour > Lagged > Day-of-week

**Seasonality:** Patterns in electricity load
- Daily: peak evenings (18:00-19:00)
- Weekly: high weekday, low weekend
- Yearly: high summer, secondary winter
- Handled via decomposition + dummies

**Validation:** How we tested the model
- Walk-forward (safest for time series)
- 90-day training, 14-day testing windows
- No future data leakage
- Daily retraining recommended

**Leakage Controls:** How we avoided cheating
- 5 types of leakage identified & mitigated
- No accidental look-ahead
- Confirmed via walk-forward validation
- Suitable for production use

---

### **Tab 5: Data Preview** 💾
Interactive data exploration and predictions

**Data Section:**
- Slide bar to show 10-500 rows of data
- View actual, predicted, error, penalty columns
- Check individual forecast accuracy

**Statistics:**
- Summary stats for all columns
- Mean, std, min, max per metric
- Helpful for understanding data range

**Predictions Section:**
- Input values for each model feature
- Click "Generate Forecast" to predict
- See real-time forecast output
- Use to test model behavior

---

## 🎯 Common Use Cases

### **Use Case 1: Daily Morning Review**
**What to do:**
1. Open Tab 1 (Dashboard)
2. Check KPI cards (all green = good)
3. Scan charts for anomalies
4. Note any penalties > usual
5. Time: 2-3 minutes

### **Use Case 2: Weekly Performance Check**
**What to do:**
1. Go to Tab 2 (Backtest Metrics)
2. Study Daily Trend chart
3. Look for upward drift in MAE = degradation
4. Check Peak vs Off-Peak split
5. Compare to Baseline
6. Time: 5-10 minutes

### **Use Case 3: Monthly Strategy Review**
**What to do:**
1. Tab 3 (Risk Strategy)
2. Review recommended actions
3. Check expected penalty reduction
4. Compare to actual performance
5. Adjust strategy if needed
6. Time: 15-20 minutes

### **Use Case 4: Quarterly Model Audit**
**What to do:**
1. Tab 4 (Documentation) - Verify all details still accurate
2. Tab 2 - Check for seasonality change patterns
3. Retrain model if MAE degradation >10%
4. Update documentation
5. Time: 1-2 hours

---

## 📈 Key Metrics Interpretation

| Metric | Range | Good | Bad |
|--------|-------|------|-----|
| **MAE** | 5-10 kW | <7 kW | >10 kW |
| **RMSE** | 8-12 kW | <10 kW | >15 kW |
| **Bias** | ±3% | ±0.5% | >±2% |
| **P95** | 15-30 kW | <20 kW | >30 kW |
| **Total Penalty** | 3-5M₹ | Lower | Increasing |
| **Model vs Baseline** | +20% to +40% | >30% better | <10% better |

---

## ⚠️ Alert Thresholds

**Monitor These for Issues:**

🟢 **GREEN** (All Good):
- MAE stable, <7 kW
- Bias within ±1%
- No penalty increase
- Model > Baseline by 25%+

🟡 **YELLOW** (Watch Out):
- MAE increasing toward 8 kW
- Bias between ±1-2%
- Weekly penalty up 5-10%
- Model > Baseline by 15-25%

🔴 **RED** (Action Needed):
- MAE >10 kW
- Bias >±2%
- Daily penalty increase >10%
- Model within 10% of Baseline

---

## 🔧 Common Questions

### **Q: What should I adjust - Model Bias or Quantile?**
**A:** 
- Use **Bias** for systematic over/under-forecasting
- Use **Quantile** for risk management (conservative vs aggressive)
- For peak hours, use BOTH: bias correction + higher percentile

### **Q: Why is Peak hour performance worse?**
**A:** Peak demand is more volatile. Harder to predict = larger errors.
**Solution:** Accept higher error in peak, improve average via bias/quantile.

### **Q: What's the "Ultra-Peak" window?**
**A:** 16:00-20:00 = evening peak. Highest demand + highest costs.
**Why:** Air AC load peaks after sunset, all industrial + residential running.

### **Q: Should I use the model's forecast directly?**
**A:** No. Apply recommended strategy:
- Off-peak: Use model as-is
- Peak: Apply -0.5% bias correction
- Ultra-peak: Apply +2-3% adjustment or 65th percentile

### **Q: How often should I retrain?**
**A:** Daily in production. Monthly minimum if daily not possible.
**Why:** Load patterns change with weather, holidays, new equipment.

---

## 📞 Troubleshooting

### **Dashboard Won't Start**
```
Error: "No module named streamlit"
→ pip install streamlit pandas numpy matplotlib plotly joblib
```

### **"No data loaded" Message**
- Check `results.csv` exists in E:\Decodex
- Verify column names: DATETIME, actual, forecast
- Ensure file is in UTF-8 encoding

### **"Model not loaded" Message**
- Check `energy_model.pkl` exists
- Check `features.pkl` exists
- Verify joblib version: pip install joblib

### **Charts Not Displaying**
- Wait for page to fully load (5-10 sec first time)
- Clear browser cache: Ctrl+Shift+Delete
- Refresh page: F5

### **Dashboard Slow**
- Close other browser tabs
- Reduce "rows to show" in Tab 5
- Increase Streamlit memory: streamlit run app.py --client.maxMessageSize=100

---

## 🎓 Learning Path

**New to the Dashboard?**
1. Start with **Tab 1 → Dashboard** (2 min)
2. Read **Tab 4 → Approach** (3 min)
3. Explore **Tab 2 → Metrics** (5 min)
4. Understand **Tab 3 → Strategy** (5 min)
5. Review **Tab 5 → Data** (3 min)
**Total: ~20 minutes**

**Want Deep Dive?**
1. Read all of **Tab 4 → Documentation** (30 min)
2. Study complete **DASHBOARD_DOCUMENTATION.md** (60 min)
3. Review **REQUIREMENTS_COMPLETION.md** (30 min)
**Deep understanding: ~2 hours**

---

## 📋 Quick Reference

**Most Important Metrics:**
- 🔴 **MAE** – Average forecast error (aim <7 kW)
- 💰 **Total Penalty** – Dollar cost of errors (aim <3.5M₹)
- % **Improvement vs Baseline** – Model quality (aim >25%)

**Most Important Periods:**
- ⚡ **Ultra-Peak (16:00-20:00)** – Highest cost
- 📊 **Peak (08:00-22:00)** – High variability
- 🌙 **Off-Peak (22:00-08:00)** – Easy to forecast

**Most Important Actions:**
- 📊 **Daily:** Review Tab 1 KPIs (2 min)
- 📈 **Weekly:** Check Tab 2 Trends (5 min)
- 🛡️ **Monthly:** Implement Tab 3 Strategy (1 hour)

---

**Version:** 1.0  
**Last Updated:** February 28, 2026  
**Status:** ✅ Production Ready
