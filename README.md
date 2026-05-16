# 🛡️ FraudShield Pro v2.0

> An Advanced AI-Driven Real-Time Fraud Detection & Payment Monitoring Platform.

![FraudShield Pro Dashboard](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&q=80&w=1200&h=400)

FraudShield Pro is a high-fidelity, real-time web application that simulates a modern enterprise security dashboard. It utilizes client-side Machine Learning ensembles (Random Forest, XGBoost, Neural Networks) combined with Adaptive Behavior Analysis (ABA) to score and intercept fraudulent transactions in real-time.

## ✨ Key Features

### 🔐 Next-Gen Authentication
*   **Neural Network Canvas:** Dynamic, interactive node-based background that reacts to cursor movements.
*   **Biometric Simulations:** High-fidelity UI modals for Fingerprint and Face ID scanning logic.
*   **OTP Authorization:** Secure 6-digit OTP verification system with live circular SVG countdown timers.
*   **Live Password Strength:** Real-time analysis of password complexity with dynamic color feedback.

### 📊 Real-Time Dashboard
*   **Advanced Analytics:** Integration with Chart.js providing 7 distinct real-time data visualizations (Fraud Types, Transaction Trends, Geo-distribution, ML Performance).
*   **Glassmorphism UI:** Premium dark-navy styling with deep frosted glass effects and glowing neon accents.
*   **Live KPI Grid:** Real-time updating metrics displaying transaction volume, intercepted fraud amounts, and model accuracy.
*   **Persistent Threat Feed:** Continuously streaming transaction log categorizing payments by ML-calculated risk scores.

### 📱 3D UPI Monitor
*   **Phone Simulator:** A 3D interactive mobile phone UI embedded directly into the dashboard.
*   **Smart Contact Picker:** Quick-select avatars to simulate real-world payment flows.
*   **Radar Scanning Overlay:** Real-time "scanning" animation intercepting the payment request before processing.
*   **Geotag Security:** Toggleable geographic tracking parameter that directly influences the ABA fraud calculation.

## 🛠️ Technology Stack

*   **Frontend HTML/CSS:** Pure HTML5 and Vanilla CSS3. Heavily utilizes custom properties (variables), Flexbox/Grid, CSS Keyframe Animations, and Backdrop Filters.
*   **Frontend Logic:** Vanilla JavaScript (ES6+).
*   **Data Visualization:** Chart.js
*   **Icons:** FontAwesome 6

## 🚀 Getting Started

Since FraudShield Pro relies heavily on ES6 modules and modern web APIs, it must be run on a local development server (opening the file directly via `file://` protocol may cause CORS issues with module loading).

### Prerequisites
You need a simple HTTP server. You can use Node.js, Python, or a VS Code extension.

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/manivitha26/fraud-detection-app.git
   cd fraud-detection-app
   ```

2. **Start a local server:**

   *Using Node.js (npx):*
   ```bash
   npx serve .
   ```
   
   *Using Python 3:*
   ```bash
   python -m http.server 3000
   ```

3. **Open the App:**
   Navigate to `http://localhost:3000` in your web browser.

## 💡 Usage Guide

1. **Login:** Use the default admin credentials (`admin@fraudshield.com` / `Admin@123`) or register a new simulated account.
2. **OTP:** When prompted for OTP verification, the default secure pin is `123456`.
3. **Simulate a Transaction:** Go to the "Fraud Detection" or "UPI Monitor" tabs.
4. **Trigger Fraud:** Try sending an abnormally high amount (e.g., ₹99,999) to see the ML algorithms block the transaction and generate a high-risk alert.

## 🧠 Algorithmic Architecture (Simulated)

The core `window.ML` and `window.ABA` objects in `js/dashboard.js` evaluate transactions based on:
*   **Transaction Velocity:** Frequency of payments from a specific source.
*   **Time Anomalies:** Elevated risk scores assigned to late-night transactions (10 PM - 5 AM).
*   **Geographic IP Checking:** Geotagging flags applied if transactions occur outside the user's primary region.
*   **Volume Spikes:** Transactions over ₹25,000 are automatically subjected to stricter neural-net scrutiny.

---
*Disclaimer: FraudShield Pro is currently a frontend-only platform built for demonstration, UI/UX conceptualization, and data-visualization purposes. It simulates backend ML processes entirely within the client's browser.*
