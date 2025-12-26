Real-Time Social Media Sentiment Dashboard

This project is a real-time analytics platform that visualizes social media sentiment trends using FastAPI, React, PostgreSQL, and WebSockets. It processes incoming posts and provides live updates on sentiment distribution and cumulative growth trends through interactive charts.

Key features include a real-time dashboard with WebSocket-based updates, sentiment distribution visualization (positive, negative, neutral), cumulative growth trend charts, an internal broadcasting API for pushing updates to connected clients, and quick statistical summaries of total posts and sentiment counts.

The backend is built with FastAPI, async SQLAlchemy, and Uvicorn, while the frontend uses React (Vite) with Chart.js. PostgreSQL is used for data storage, and the entire system is containerized using Docker and Docker Compose.

To run the platform, ensure Docker and Docker Compose are installed, then execute `docker compose up --build`. 
The frontend will be available at http://localhost:3000 and the backend API at http://localhost:8000.
