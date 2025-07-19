# Installation Guide

## Prerequisites
- Python 3.9.6 or higher
- Node.js 18+ and npm
- Git

## Clone repository

`git clone https://gitlab.rz.htw-berlin.de/s0597432/gyza.git`

## Backend Setup (Django)

### 1. Navigate to /backend
`cd ./gyza/backend`

### 2. Set Up Python Virtual Environment

```
python -m venv .venv
source venv/bin/activate 
```

### 3. Install Dependencies

`pip install -r requirements.txt`

### 4. Database Setup
`python manage.py migrate`

### 5. Create SuperUser (Optional)

`python manage.py createsuperuser`

### 6. Run Development Server

`python manage.py runserver`

Backend will be available at `http://localhost:8000`

## Frontend Setup (React)

### 1. Navigate to ./frontend/

`cd ./gyza/frontend/`

### 2. Install Dependencies

`npm install`

### 3. Environment Setup
Create a `.env` file in the frontend root directory:

`VITE_API_URL=http://localhost:8000/api`

### 4. Run Development Server

`npm run dev`

Frontend will be available at `http://localhost:5173`

## Verify Installation

### Backend Checks
1. Access Django admin panel: `http://localhost:8000/admin`
2. API endpoint: `http://localhost:8000/api`

### Frontend Checks
1. Open `http://localhost:5173` in your browser
2. You should see the Gyza landing page
3. Registration and login forms should be functional

## Common Issues and Solutions

### Backend
- If you get a "Port already in use" error:
  ```bash
  # Kill the process using port 8000
  lsof -i :8000
  kill -9 <PID>
  ```
- If packages are missing:
  ```bash
  pip install -r requirements.txt
  ```

### Frontend
- If node modules are causing issues:
  ```bash
  rm -rf node_modules
  npm clean-cache --force
  npm install
  ```
- If .env is not working:
  ```bash
  # Restart the development server
  npm run dev
  ```

