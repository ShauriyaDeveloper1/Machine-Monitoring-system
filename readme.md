#  Predictive Maintenance System

Real-time machine health monitoring with anomaly detection and interactive dashboard.

##  Features

- **Real-time Monitoring** - Track 100 machines with 10,000+ sensor readings
- **Anomaly Detection** - Identify critical temperature and vibration issues
- **Interactive Dashboard** - Modern web UI with live charts and analytics
- **Professional Reports** - Embedded visualizations and detailed analysis
- **Multi-criteria Detection** - Temperature, vibration, and spike detection

##  Tech Stack

- **Backend:** Python, Flask, Pandas, NumPy
- **Frontend:** HTML5, CSS3, JavaScript (Chart.js, ApexCharts)
- **Visualization:** Matplotlib, Seaborn
- **Data:** AI4I 2020 Predictive Maintenance Dataset

##  Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Run Everything (One Command)
```bash
python run.py
```

This will:
-  Check/prepare data
-  Generate visualizations
-  Create reports
-  Start web server
-  Open dashboard at http://localhost:5000

##  Dashboard Features

### Navigation Tabs
- ** Overview** - Real-time KPIs, charts, and activity feed
- ** Machines** - Machine status and management
- ** Alerts** - Alert monitoring and management
- ** Analytics** - Advanced analytics and trends
- ** Reports** - Comprehensive analysis with visualizations
- ** Settings** - System configuration

### Key Metrics
- Total Machines: 100
- Total Readings: 10,000
- Critical Alerts: Auto-detected
- System Health: Percentage score

##  Visualizations

Located in `output/visualizations/`:
- Temperature Distribution
- Vibration Analysis
- Alert Timeline
- Anomaly Heatmap
- Summary Dashboard

##  Manual Usage

### Run Analysis
```bash
python main_windows.py
```

### Generate Visualizations
```bash
python visualizations.py
```

### Start Web Server
```bash
python web_server.py
```
Open http://localhost:5000

##  Dataset

**AI4I 2020 Predictive Maintenance Dataset**
- 10,000 sensor readings
- Temperature and vibration data
- Machine IDs with timestamps

##  Detection Criteria

- **Critical:** Temperature > 320K or temperature spike > 15K
- **Warning:** Vibration > 2000 RPM or vibration spike > 500 RPM
- **Normal:** Within safe operating parameters

##  Results

- **10,000 readings** processed
- **226 anomalies** detected (2.26% anomaly rate)
- **96% system health** score
- Real-time updates every 5 seconds

##  For Development

### Interactive Demo Menu
```bash
python demo_all.py
```

Choose from:
1. Start Web Dashboard
2. Open HTML Report
3. Open Visualizations
4. Launch Everything
5. Exit

##  API Endpoints

- `GET /` - Main dashboard
- `GET /api/data` - Sensor data and alerts
- `GET /api/statistics` - System statistics
- `GET /api/alerts/recent` - Recent alerts
- `GET /api/machine/<id>` - Machine details
- `GET /api/visualization/<file>` - Visualization images

##  License

This project is built for educational and hackathon purposes.

---

**Ready to demo?** Run `python run.py` and open http://localhost:5000 
