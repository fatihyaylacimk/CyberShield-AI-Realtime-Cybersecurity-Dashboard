# CyberShield AI – Real-Time Cybersecurity Threat Analysis System

CyberShield AI is a full-stack web-based cybersecurity threat analysis and reporting system.
The system analyzes security logs, detects suspicious IP addresses, calculates risk scores, visualizes threats on a map, supports real-time log monitoring, and generates PDF security reports.

This project is designed for small businesses, students, website owners, server administrators, and users who want to analyze cybersecurity events through a simple and understandable dashboard.

---

## Project Purpose

Security logs are difficult to read manually because they usually contain technical data such as IP addresses, timestamps, event types, and usernames.

CyberShield AI solves this problem by automatically analyzing logs and converting them into clear security results.

The system helps answer questions such as:

* Which IP address is suspicious?
* Is there a possible brute-force attack?
* Which username was targeted?
* What is the risk level?
* Should this IP address be blocked?
* Can the analysis results be exported as a PDF report?

---

## Main Features

* User registration and login system
* JWT-based authentication
* Password hashing with bcryptjs
* Dashboard with security statistics
* Manual log analysis
* Real-time log monitoring with Socket.IO
* API key generation system
* External log submission using API key
* IP Analyzer
* Threat Map with Leaflet.js
* Risk scoring system
* ML-like risk classification logic
* PDF report generation
* MongoDB database integration
* Multi-language support: Turkish, English, German
* Responsive web interface

---

## Technologies Used

### Frontend

* HTML
* CSS
* JavaScript
* Chart.js
* Leaflet.js
* Socket.IO Client

### Backend

* Node.js
* Express.js
* Socket.IO
* JWT
* bcryptjs
* PDFKit
* dotenv
* CORS

### Database

* MongoDB
* Mongoose

---

## Project Structure

```txt
cybershield-ai/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── utils/
│   └── agent/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── logs.html
│   ├── ip-analyzer.html
│   ├── threat-map.html
│   ├── realtime.html
│   ├── reports.html
│   ├── settings.html
│   ├── css/
│   └── js/
│
├── sample-data/
│   └── realtime-stream.log
│
├── README.md
└── PROJECT_TEXT_TR.md
```

---

## How to Run the Project

### 1. Install Requirements

Make sure these programs are installed:

* Node.js
* MongoDB Community Server
* MongoDB Compass
* Visual Studio Code

---

### 2. Open the Backend Folder

```bash
cd cybershield-ai/backend
```

---

### 3. Install Dependencies

```bash
npm install
```

---

### 4. Start the Backend Server

```bash
npm run dev
```

If the server starts successfully, you should see:

```txt
Server running on http://localhost:5000
MongoDB connected successfully
```

---

### 5. Open the Application

Open your browser and go to:

```txt
http://localhost:5000
```

---

## Real-Time Log Monitoring

CyberShield AI includes a real-time log monitoring system.

The real-time system works as follows:

1. The backend server runs.
2. The user generates an API key from the API Keys page.
3. The real-time agent is started in a second terminal.
4. The agent watches the `sample-data/realtime-stream.log` file.
5. When a new log line is added, the agent sends it to the backend.
6. The backend analyzes the log and stores the result in MongoDB.
7. The result appears instantly on the Realtime Monitoring page.

---

## Start the Realtime Agent

Open a second terminal and go to the backend folder:

```bash
cd cybershield-ai/backend
```

Set your API key:

```powershell
$env:AGENT_API_KEY="YOUR_GENERATED_API_KEY"
```

Start the agent:

```bash
npm run agent
```

---

## Sample Log Format

You can add the following example logs to the Add Logs page or to the `realtime-stream.log` file:

```txt
2026-06-30 00:05:10 LOGIN_FAILED ip=45.155.205.233 user=admin
2026-06-30 00:05:15 LOGIN_FAILED ip=45.155.205.233 user=root
2026-06-30 00:05:20 LOGIN_FAILED ip=45.155.205.233 user=admin
2026-06-30 00:05:25 LOGIN_FAILED ip=103.251.167.20 user=test
2026-06-30 00:05:30 LOGIN_FAILED ip=103.251.167.20 user=admin
2026-06-30 00:05:35 LOGIN_SUCCESS ip=192.168.1.25 user=fatih
```

---

## Risk Scoring Logic

The system calculates risk scores based on suspicious behavior.

Example rules:

* Failed login attempt increases risk.
* Multiple failed attempts from the same IP increase risk.
* Targeting `admin` or `root` increases risk.
* Repeated attempts in a short time increase risk.
* Critical patterns are classified as high or critical risk.

Risk levels:

```txt
0 - 30     Low Risk
31 - 60    Medium Risk
61 - 80    High Risk
81 - 100   Critical Risk
```

---

## API Key System

The API key system allows external systems or agents to send logs securely to the backend.

Each user can generate an API key from the API Keys page.
The real-time agent uses this key to send log data to the system.

This structure makes the project closer to a real SaaS cybersecurity platform.

---

## Threat Map

The Threat Map page visualizes suspicious IP addresses on a map.

Each marker represents a threat record.
The user can click a marker to view details such as:

* IP address
* Risk level
* Attack type
* Recommendation

---

## PDF Reports

The Reports page allows the user to generate PDF reports.

Reports may include:

* Total log count
* Suspicious IP addresses
* High-risk events
* Critical-risk events
* Attack types
* Security recommendations

---

## Multi-Language Support

CyberShield AI supports:

* Turkish
* English
* German

This makes the application more accessible and suitable for academic or portfolio presentation.

---

## Future Improvements

The project can be improved further with:

* Real IP Geolocation API integration
* Advanced machine learning model
* Direct server log integration
* Real SMTP email alert system
* Advanced API key permissions
* Rate limiting
* IP whitelist system
* Automatic server log collection
* Docker deployment
* Mobile application version

---

## Project Value

CyberShield AI is suitable for:

* TÜBİTAK project
* University project
* GitHub portfolio
* Cybersecurity learning
* Full-stack web development practice
* Real-time dashboard demonstration

The project demonstrates backend development, database usage, authentication, real-time communication, cybersecurity analysis, and reporting features in one complete system.

---

## License

This project is developed for educational and academic purposes.
