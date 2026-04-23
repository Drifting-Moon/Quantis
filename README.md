# Quantis | Historical Backtesting & Portfolio Engine

![Quantis Preview](https://via.placeholder.com/1200x600?text=Quantis+Financial+Dashboard+Preview)

**Quantis** is a high-performance, full-stack financial backtesting application designed to simulate investment strategies against historical market data. Built with a focus on precision and user experience, it enables investors to visualize market trends, execute "what-if" transaction scenarios, and calculate complex performance metrics like **XIRR (Extended Internal Rate of Return)** in real-time.

## 🚀 Key Features

- **Interactive Backtesting**: Click-to-invest functionality on high-performance financial charts.
- **Real-time Performance Metrics**: Instant calculation of Absolute Returns, Percentage Gains, and XIRR.
- **Multi-Source Data**: Integrated with Yahoo Finance API for global tickers, plus support for custom CSV data uploads.
- **Strategy Automation**: Built-in "Step Strategy" engine to simulate systematic investment plans (SIPs).
- **Premium UI/UX**: A modern, glassmorphic interface built with Tailwind CSS v4 and interactive `lightweight-charts`.
- **Custom XIRR Engine**: A robust backend implementation for calculating time-weighted returns on irregular cash flows.

## 🛠️ Technical Stack

### Frontend
- **Framework**: React 19 + Vite
- **Styling**: Tailwind CSS v4 (Glassmorphism & Dark Mode)
- **Charting**: TradingView Lightweight Charts
- **Icons**: Lucide React
- **Data Handling**: PapaParse (CSV) & Custom React Hooks for State Management

### Backend
- **Language**: Python 3.x
- **Framework**: FastAPI (Asynchronous API)
- **Finance**: `yfinance` for market data retrieval
- **Math**: Custom NumPy-based XIRR implementation for precise portfolio valuation

## 📂 Project Structure

```text
├── backend/
│   ├── main.py            # FastAPI entry point & API routes
│   ├── finance_utils.py   # XIRR calculation engine
│   └── requirements.txt   # Python dependencies
├── src/
│   ├── components/        # Reusable UI components (Chart, Sidebar, Cards)
│   ├── hooks/             # Custom portfolio logic and state management
│   ├── utils/             # CSV parsing and financial utility functions
│   └── App.jsx            # Main application layout
└── vite.config.js         # Vite configuration
```

## ⚙️ Installation & Setup

### Prerequisites
- Node.js (v18+)
- Python (v3.10+)

### 1. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### 2. Frontend Setup
```bash
# In a new terminal window
npm install
npm run dev
```

## 📊 Why this is on my Resume
This project demonstrates proficiency in several advanced software engineering domains:
1. **Algorithmic Complexity**: Implementing XIRR requires solving for the root of a polynomial, showcasing mathematical implementation skills.
2. **State Management**: Handling complex transaction histories and real-time metric updates across a deeply nested React component tree.
3. **Data Visualization**: Optimizing the rendering of thousands of historical data points for smooth, interactive charting.
4. **Full-Stack Integration**: Bridging a Python-based quantitative backend with a modern React frontend via high-performance REST APIs.

---
*Developed by [Jayant]*
