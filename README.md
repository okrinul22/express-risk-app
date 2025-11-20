# Risk Calculator Backend

A Node.js API for calculating risk levels using probability, exposure, and consequence factors.

## 🚀 Quick Start

```bash
# 1. Create Docker network (if not exists)
docker network create fullstack

# 2. Run the application
docker-compose up --build

# 3. Access the API
curl http://localhost:8085/api/probability
```

## 📋 What's Included

- **Backend API**: Node.js + Express
- **Database**: MySQL with sample data
- **API Endpoints**: Risk calculation factors
- **Docker**: Ready-to-deploy containers

## 🔌 API Endpoints

Base URL: `http://localhost:8085/api`

```
GET /api/probability      - Risk probability levels
GET /api/exposure         - Risk exposure frequency
GET /api/consequence      - Risk consequence severity
GET /api/risk-calculator  - Risk calculation endpoints
```

## 📊 Database Data

The database comes pre-populated with:

- **6 Probability levels** (0.2 to 10 weight)
- **6 Exposure levels** (0.5 to 10 weight)
- **6 Consequence levels** (1 to 100 weight)

## 🐳 Docker Services

- **Backend**: Port 8085
- **MySQL**: Port 3306
- **Frontend**: Port 3000 (separate project)

## 🛠️ Commands

```bash
# Run in background
docker-compose up -d

# Stop containers
docker-compose down

# View logs
docker-compose logs

# Check containers
docker ps
```

## 🔧 Environment

```env
PORT=8085
NODE_ENV=development
FE_HOST=mysql
FE_UNAME=user
FE_PASS=root123t4ng
FE_DB=risk_score_calculator
```

## 🌐 Integration

Frontend should connect to:
```
NEXT_PUBLIC_API_BASE_URL=http://localhost:8085/api
```

## 🛠️ Troubleshooting

```bash
# Check if ports are free
ss -tlnp | grep -E ':(8085|3306)'

# Check container status
docker ps -a

# View logs for errors
docker logs apps_be
docker logs mysql_db
```

That's it! Your risk calculator is ready to use. 🎉