# CPU Insight Engine - Backend

A comprehensive, data-oriented Python backend for CPU benchmark analysis and machine learning predictions.

## 🚀 Features

### Data Management
- **CSV Data Loading**: Automatic loading and preprocessing of CPU benchmark data
- **Data Validation**: Pydantic models for robust type checking and validation
- **Smart Preprocessing**: Handles missing values, calculates derived metrics, removes duplicates

### Machine Learning Models
- **Price Prediction**: Predict CPU prices based on performance specs
- **Performance Prediction**: Predict benchmark scores from specifications
- **Thread Performance**: Predict single-thread performance
- **Multiple Algorithms**: Automatically selects best model (Random Forest, Gradient Boosting, Ridge)
- **Model Persistence**: Trained models saved for fast startup

### REST API Endpoints

#### CPU Data Endpoints (`/api/cpus`)
- `GET /` - Get all CPUs (with optional limit)
- `GET /search/{cpu_name}` - Search CPU by name
- `POST /filter` - Filter CPUs by multiple criteria
- `GET /categories` - Get all CPU categories
- `GET /sockets` - Get all socket types
- `GET /best-value` - Get best value CPUs
- `GET /top-performance` - Get top performing CPUs
- `POST /compare` - Compare multiple CPUs
- `GET /statistics/{column}` - Get statistical summary

#### Prediction Endpoints (`/api/predictions`)
- `POST /price` - Predict CPU price
- `POST /performance` - Predict CPU performance
- `GET /models-info` - Get ML model information

#### Analytics Endpoints (`/api/analytics`)
- `GET /price-ranges` - Price distribution
- `GET /performance-by-cores` - Performance by core count
- `GET /category-distribution` - CPU category distribution
- `GET /price-vs-performance` - Scatter plot data
- `GET /tdp-vs-performance` - TDP efficiency data
- `GET /core-count-distribution` - Core count distribution
- `GET /value-leaders/{category}` - Best value by category
- `GET /manufacturer-stats` - AMD vs Intel statistics

## 📋 Requirements

- Python 3.8+
- pip

## 🛠️ Installation

### 1. Navigate to backend directory
```bash
cd backend
```

### 2. Create virtual environment (recommended)
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

## 🎯 Usage

### Start the server
```bash
# Development mode with auto-reload
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Or run directly
python -m app.main
```

### Access the API
- **API Root**: http://localhost:8000
- **Interactive Docs (Swagger)**: http://localhost:8000/api/docs
- **ReDoc**: http://localhost:8000/api/redoc
- **Health Check**: http://localhost:8000/api/health

## 📊 Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app and configuration
│   ├── models/
│   │   ├── __init__.py
│   │   └── cpu_models.py       # Pydantic models
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── cpu_routes.py       # CPU data endpoints
│   │   ├── prediction_routes.py # ML prediction endpoints
│   │   └── analytics_routes.py # Analytics endpoints
│   └── services/
│       ├── __init__.py
│       ├── data_service.py     # Data loading and processing
│       └── ml_service.py       # Machine learning models
├── models/                     # Trained ML models (auto-generated)
├── requirements.txt
└── README.md
```

## 🔧 Configuration

The backend automatically:
- Loads CSV data from `../CPU_benchmark_v4_modified.csv`
- Trains ML models on startup
- Saves trained models to `models/` directory
- Validates all inputs using Pydantic

## 📝 API Examples

### Search for a CPU
```bash
curl http://localhost:8000/api/cpus/search/Ryzen%209%205950X
```

### Filter CPUs
```bash
curl -X POST http://localhost:8000/api/cpus/filter \
  -H "Content-Type: application/json" \
  -d '{
    "category": "Desktop",
    "min_cores": 8,
    "max_price": 1000
  }'
```

### Predict CPU Price
```bash
curl -X POST http://localhost:8000/api/predictions/price \
  -H "Content-Type: application/json" \
  -d '{
    "cpuMark": 40000,
    "threadMark": 3500,
    "cores": 16,
    "TDP": 105,
    "category": "Desktop"
  }'
```

### Get Performance by Core Count
```bash
curl http://localhost:8000/api/analytics/performance-by-cores
```

## 🤖 Machine Learning Details

### Models
Each prediction task uses ensemble learning with automatic model selection:
- **Random Forest**: Robust to outliers, handles non-linear relationships
- **Gradient Boosting**: High accuracy, sequential optimization
- **Ridge Regression**: Linear baseline with regularization

### Features
- **Price Prediction**: cpuMark, threadMark, cores, TDP, category
- **Performance Prediction**: cores, price, TDP, threadMark, category
- **Thread Prediction**: cores, TDP, cpuMark, category

### Training
- 80/20 train-test split
- StandardScaler normalization
- Label encoding for categorical variables
- R² score, RMSE, and MAE metrics

## 🔒 CORS Configuration

Currently configured to allow all origins for development. For production:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourdomain.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)
```

## 🧪 Testing

The API includes comprehensive error handling and validation. Test using:
- Interactive docs at `/api/docs`
- curl commands
- Frontend application
- Postman/Insomnia

## 📈 Performance

- Fast startup with model caching
- Efficient pandas operations
- Async endpoints for scalability
- Minimal memory footprint

## 🐛 Troubleshooting

### CSV not found
Ensure `CPU_benchmark_v4_modified.csv` is in the parent directory

### Import errors
Make sure all dependencies are installed: `pip install -r requirements.txt`

### Port already in use
Change port: `uvicorn app.main:app --port 8001`

## 📄 License

MIT License - Copyright (c) 2025 Yuvraj Singh Kushwah

Part of CPU Insight Engine project

---

**Developed by Yuvraj Singh Kushwah**
