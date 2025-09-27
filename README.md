# Housing Price Predictor

A sophisticated real estate price prediction application built with Next.js, featuring real-time Zillow API integration, machine learning-powered future price predictions, and comprehensive market analysis.

## 🚀 Features

### Real-time Data Integration
- **Zillow API Integration**: Live property data and market trends
- **Location-based Search**: Address and neighborhood analysis
- **Comparable Properties**: Real-time comparable sales data

### Advanced Predictions
- **Current Price Estimation**: Accurate property valuations using comparable sales
- **Future Price Predictions**: ML-powered 24-month price forecasts
- **Confidence Intervals**: Statistical confidence scoring for predictions
- **Market Trend Analysis**: Comprehensive market temperature and insights

### Data Visualization
- **Interactive Charts**: Price trends, inventory levels, and market movement
- **Future Prediction Graphs**: Visual representation of price forecasts
- **Market Analysis Dashboard**: Comprehensive market insights and trends
- **Property Type Distribution**: Breakdown of available properties

### Enhanced UI/UX
- **Modern Design**: Clean, responsive interface with Tailwind CSS
- **Real-time Updates**: Live data refresh and market analysis
- **Interactive Forms**: Intuitive property input with sliders and selects
- **Comprehensive Results**: Detailed breakdown of price factors and impacts

## 🛠️ Technology Stack

- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS, Radix UI Components
- **Data Visualization**: Recharts
- **Machine Learning**: ML-Matrix, ML-Regression
- **API Integration**: Axios for HTTP requests
- **Maps**: Mapbox GL (for future location features)

## 📦 Installation

### Prerequisites
- Node.js 18+ 
- npm, yarn, or pnpm package manager

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd housing-predictor
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Environment Configuration**
   Create a `.env.local` file in the root directory:
   ```env
   # Zillow API Configuration
   NEXT_PUBLIC_ZILLOW_API_KEY=your_zillow_api_key_here
   
   # Mapbox API for location services
   NEXT_PUBLIC_MAPBOX_ACCESS_TOKEN=your_mapbox_token_here
   
   # API Configuration
   NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/api
   ```

4. **Get API Keys**
   - **Zillow API**: Visit [Zillow API Documentation](https://www.zillow.com/howto/api/APIOverview.htm)
   - **Mapbox**: Get your token from [Mapbox](https://www.mapbox.com/)

5. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🏗️ Project Structure

```
housing-predictor/
├── app/                          # Next.js app directory
│   ├── page.tsx                  # Main homepage
│   ├── market/                   # Market analysis page
│   ├── data/                     # Data visualization page
│   └── about/                    # About page
├── components/                    # React components
│   ├── enhanced-price-predictor-form.tsx
│   ├── market-trends-chart.tsx
│   ├── navigation.tsx
│   └── ui/                       # Reusable UI components
├── lib/                          # Core logic and utilities
│   ├── types.ts                  # TypeScript type definitions
│   ├── zillow-api.ts            # Zillow API integration
│   ├── future-prediction.ts     # ML prediction models
│   ├── enhanced-prediction.ts   # Main prediction service
│   ├── housing-data.ts          # Mock data (for demo)
│   └── utils.ts                 # Utility functions
└── public/                       # Static assets
```

## 🔧 API Integration

### Zillow API Setup
1. Register for a Zillow API key
2. Add the key to your `.env.local` file
3. The app will automatically use real data when available

### Mock Data Mode
If no API key is provided, the app runs in demo mode with realistic mock data for demonstration purposes.

## 📊 Features Overview

### Price Prediction
- **Input**: Property details (sqft, bedrooms, bathrooms, location, type)
- **Output**: Current market value with confidence score
- **Factors**: Size impact, location impact, market trends, property type

### Future Predictions
- **ML Models**: Linear regression with seasonal adjustments
- **Timeframe**: Up to 24 months ahead
- **Factors**: Market trends, economic indicators, location growth
- **Confidence**: Statistical confidence intervals

### Market Analysis
- **Real-time Data**: Current market conditions
- **Trends**: Price movement, inventory levels, days on market
- **Insights**: Market temperature, risk assessment, recommendations
- **Comparables**: Similar properties and recent sales

## 🎯 Usage

### Basic Price Prediction
1. Navigate to the homepage
2. Enter property details using the interactive form
3. Click "Get Enhanced Prediction"
4. View current price estimate with detailed breakdown

### Market Analysis
1. Go to the Market Analysis page
2. Select your city and state
3. View comprehensive market trends and insights
4. Analyze charts and data visualizations

### Future Predictions
1. After getting a price prediction, switch to the "Future" tab
2. View 12-24 month price forecasts
3. Analyze confidence intervals and trend factors

## 🔮 Future Enhancements

- **Interactive Maps**: Property location visualization
- **Advanced ML Models**: Neural networks for better predictions
- **User Accounts**: Save predictions and track properties
- **Market Alerts**: Price change notifications
- **Investment Analysis**: ROI calculations and rental estimates

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is built for VTHacks13 and is for educational/demonstration purposes.

## ⚠️ Disclaimer

This application uses mock data for demonstration purposes. For actual real estate decisions, always consult with professional real estate agents and use verified market data.

## 🏆 VTHacks13

Built for VTHacks13 at Virginia Tech - showcasing modern web development, machine learning, and real estate technology integration.

---

**Note**: This is a demonstration project. The Zillow API integration is simulated with realistic mock data for the hackathon presentation.
