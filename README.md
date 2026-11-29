# Disaster Response Platform

A web platform that brings live disaster data onto one map and one dashboard, and pushes alerts to people nearby. Built as my final-year B.E. major project.

**Live demo:** being redeployed.

## What it does

- **World map of active events:** earthquakes, GDACS-reported disasters and tropical weather outlooks, with a marker and legend for each type.
- **Nearby alerts:** uses your location to show events close to you.
- **Dashboard** with charts of recent events and local weather.
- **Push notifications** through Firebase Cloud Messaging.
- **Sign-up and login** for users.
- **Cyclone prediction page** backed by a separate prediction service.

## How it works

- **Frontend** (`frontend`): a React app that pulls live feeds straight from the source APIs:
  - USGS earthquake feed (past 24 hours)
  - GDACS event list (past 30 days)
  - NOAA National Hurricane Center tropical weather outlook
  - OpenWeatherMap current weather
- **Maps and charts:** maps use Leaflet (`react-leaflet`) and charts use Recharts.
- **Backend** (`backend`): an Express server that handles sign-up, login and `/me` with Firebase Admin.
- **Cyclone predictor** (`backend/src/Predictors/Cyclone`): a FastAPI service with an LSTM model (`cyclone_lstm.keras`) and its scaler.

## Stack

React · Vite · Tailwind · Leaflet · Recharts · Framer Motion · GSAP · Firebase (Auth, Cloud Messaging) · Express · Firebase Admin · FastAPI · Keras

## Run it locally

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

`frontend/.env` needs:

```
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
VITE_FIREBASE_MEASUREMENT_ID=...
VITE_FIREBASE_VAPID_KEY=...
VITE_OPENWEATHER_API_KEY=...
```

**Backend**

```bash
cd backend
npm install
npm run dev
```

`backend/.env` needs `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` and `FIREBASE_API_KEY`.

**Cyclone predictor**

```bash
cd backend/src/Predictors/Cyclone
pip install -r requirements.txt
uvicorn main:app --reload
```

## Status

- **Cyclone predictions:** the trained LSTM model is in the repo, but `/api/predictions` currently returns sample predictions while the model is being wired in.
- **Hosted demo:** it needs the Firebase variables above set in the hosting environment before it loads.
