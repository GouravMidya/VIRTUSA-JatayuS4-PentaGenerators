# VSmart Complete

A comprehensive recruitment platform with AI-powered candidate matching and assessment.

## Quick Start

Follow these steps to get the project running locally:

### Prerequisites

- Docker & Docker Compose
- Node.js & npm
- Firebase credentials

### Setup Instructions

1. **Backend Setup**
   ```bash
   cd vsmart-backend
   ```
   
   - Create a `.env` file in the `vsmart-backend` folder with your environment variables
   - Place your `firebase-credentials.json` file in the `vsmart-backend` folder
   
   ```bash
   docker compose up -d
   ```

2. **Frontend Setup**
   ```bash
   cd vsmart-frontend
   ```
   
   - Create a `.env` file in the `vsmart-frontend` folder with your environment variables
   
   ```bash
   npm run dev
   ```

### Environment Files

Make sure to create `.env` files in both directories with the appropriate configuration:

- `vsmart-backend/.env` - Backend environment variables
- `vsmart-frontend/.env` - Frontend environment variables  
- `vsmart-backend/firebase-credentials.json` - Firebase service account credentials

### Access

Once both services are running:
- Frontend: Available at the URL shown in your terminal (typically `http://localhost:3000`)
- Backend: API endpoints available via Docker (check docker-compose.yml for port configuration)

## Documentation

For detailed documentation and advanced configuration:

- **Backend**: See `vsmart-backend/README.md`
- **Frontend**: See `vsmart-frontend/README.md`

## Project Structure

```
├── vsmart-backend/     # FastAPI backend with AI services
└── vsmart-frontend/    # Next.js frontend application
```
