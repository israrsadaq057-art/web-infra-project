# Web Infrastructure Project

This project demonstrates a complete web stack using:
- Nginx as web server and reverse proxy
- Flask backend (Python)
- Docker Compose for orchestration
- Optional Prometheus + Grafana monitoring

## How to run

1. Start the core services:



2. Test:
- Static site: http://localhost
- API: http://localhost/api/status

3. (Optional) Add monitoring:

Then access Grafana at http://localhost:3000 (admin/admin) and Prometheus at http://localhost:9090.

## Interactive diagram

Open docs/WebInfrastructure_Detailed.html in a browser for a clickable explanation of all components.
