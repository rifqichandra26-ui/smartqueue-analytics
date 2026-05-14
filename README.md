# SmartQueue Analytics 🎯

> **Smart Queue Management System with IoT & AI** - Interactive dashboard demonstrating intelligent queue optimization for coffee shop operations.

## 🌐 Live Demo

Access the website at: **[https://rifqichandra26-ui.github.io/smartqueue-analytics/](https://rifqichandra26-ui.github.io/smartqueue-analytics/)**

---

## 📋 Overview

SmartQueue Analytics is an educational/demonstrative web application that showcases how IoT sensors and AI can optimize customer queue management in retail environments (specifically coffee shops).

### Key Features

✅ **Three Interactive Sections:**
- **Metodologi & Validasi** - IoT sensor architecture and validation framework
- **Model Matematis** - Queuing theory (M/M/c model) mathematical foundations
- **Visualisasi & Simulasi** - Interactive dashboard with real-time data visualization

✅ **Interactive AI Toggle:**
- Compare static staffing (2 baristas) vs. dynamic AI-optimized staffing
- See real-time impact on wait times, customer satisfaction, and barista utilization
- Time-based filtering (Morning, Afternoon, Evening)

✅ **Professional Dashboard:**
- Chart.js data visualizations (bar, line, doughnut charts)
- Customer Satisfaction Score (CSAT) metrics
- Real-time arrival rate tracking
- Barista utilization monitoring
- Fully responsive design (mobile, tablet, desktop)

---

## 🛠️ Technology Stack

- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
- **Charting:** Chart.js
- **Styling:** Warm neutral palette (stone, orange, amber)
- **Hosting:** GitHub Pages

---

## 🏗️ Architecture

### System Components

```
Sensor IoT (Data Collection)
        ↓
Edge Computing (Data Cleaning)
        ↓
AI Engine / Cloud (Predictions & ML Models)
        ↓
Dashboard Staff (Recommendations & Notifications)
```

### Mathematical Model: M/M/c Queuing Theory

- **λ (Lambda):** Arrival rate (customers/hour)
- **μ (Mu):** Service rate per barista
- **c:** Number of servers (dynamic barista allocation)
- **Wq:** Expected wait time in queue

The AI system predicts future λ and optimizes c to maintain Wq < 5 minutes.

---

## 📊 Dashboard Sections

### 1. Tingkat Kedatangan vs Waktu Tunggu
- Combined bar/line chart showing customer arrivals and wait times
- Toggle AI to see optimization impact
- Filter by time period

### 2. Efisiensi Barista (Utilisasi)
- Line chart showing barista utilization percentage
- Without AI: High utilization (>90%) → longer queues
- With AI: Balanced utilization (70-85%) → better service

### 3. Skor Kepuasan Pelanggan (CSAT)
- Doughnut chart showing satisfaction distribution
- Without AI: 45% satisfied, 30% neutral, 25% dissatisfied
- With AI: 85% satisfied, 12% neutral, 3% dissatisfied

---

## 🎮 How to Use

1. **Visit:** [https://rifqichandra26-ui.github.io/smartqueue-analytics/](https://rifqichandra26-ui.github.io/smartqueue-analytics/)
2. **Navigate Tabs:** Click "Metodologi", "Model", or "Dashboard"
3. **Toggle AI:** On the Dashboard tab, flip the AI toggle switch
4. **Apply Filters:** Select time period to see hourly trends
5. **Observe Changes:** Watch how metrics update with AI optimization

---

## 📐 Model Explanation

### Without AI (Static Model)
- Fixed 2 baristas all day
- No response to traffic surges
- High wait times during peak hours (up to 22 minutes)
- Low customer satisfaction

### With AI (Dynamic Model)
- Barista count adjusts 1-4 based on predicted demand
- Predicts demand 30-60 minutes in advance
- Maintains consistent wait times (3-5 minutes)
- High customer satisfaction maintained

---

## 🚀 Deployment

The site is automatically deployed via GitHub Pages:
- **Repo:** `rifqichandra26-ui/smartqueue-analytics`
- **Branch:** `main`
- **URL:** `https://rifqichandra26-ui.github.io/smartqueue-analytics/`
- **Updates:** Push to main branch = automatic deployment

---

## 📝 Data Sources

This is a **demonstration app** using dummy data:
- Hourly arrival rates (08:00 - 22:00)
- Simulated wait times (with/without AI)
- Synthetic barista utilization metrics
- Hypothetical CSAT scores

For production use, connect to real IoT sensors and ML models.

---

## 🔧 Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/rifqichandra26-ui/smartqueue-analytics.git
   cd smartqueue-analytics
   ```

2. Open locally:
   ```bash
   # Simply open index.html in your browser
   # Or use a local server:
   python -m http.server 8000
   # Visit http://localhost:8000
   ```

3. Modify:
   - Edit `index.html` directly
   - Change colors, text, data in the `<script>` section
   - Commit and push to deploy

---

## 📱 Browser Support

- ✅ Chrome/Chromium (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

---

## 🎓 Educational Purpose

This project demonstrates:
- **Queuing Theory Application** - Real-world M/M/c implementation
- **IoT Integration** - Sensor data collection workflow
- **AI/ML Optimization** - Predictive analytics & resource allocation
- **Dashboard Design** - Data visualization best practices
- **Interactive UI** - State management & real-time updates

---

## 📞 Contact & Support

- **Repository:** [github.com/rifqichandra26-ui/smartqueue-analytics](https://github.com/rifqichandra26-ui/smartqueue-analytics)
- **Issues:** [GitHub Issues](https://github.com/rifqichandra26-ui/smartqueue-analytics/issues)

---

## 📄 License

Open source - Feel free to use, modify, and share!

---

**Created with ☕ for smart queue management**