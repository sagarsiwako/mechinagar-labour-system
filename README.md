# 🏛️ Digital Mechinagar Municipality - Labour Management System

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![.NET](https://img.shields.io/badge/.NET-8.0-purple)
![React](https://img.shields.io/badge/React-18.0-61dafb)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2014-red)

## 📋 Overview
Complete Labour Registration & Management System for Mechinagar Municipality. Track workers, employers, projects, and generate reports.

## ✨ Features

### 📊 Dashboard
- Real-time statistics dashboard
- Interactive pie charts for skill & gender distribution
- Bar chart for ward-wise workforce analysis
- Recent activity tracking

### 👷 Worker Management
- Complete CRUD operations (Add, Edit, Delete, View)
- Search by name, ID, phone number
- Filter by ward and skill level
- Skill tracking: Skilled, Semi-Skilled, Unskilled
- Gender distribution analysis

### 🏢 Employer Management
- Register contractors and construction companies
- License and registration number verification
- Contact person and capacity tracking
- Filter by ward and status

### 📋 Project Management
- Create and track municipal projects
- Budget allocation and tracking
- Progress percentage monitoring
- Contractor assignment
- Timeline management

### 📄 Report Generation
- 7 different report types
- PDF and Excel export
- Custom date range filtering
- Ward-wise and skill-wise analysis
- Print-ready formatting

## 🛠️ Technology Stack

| Layer | Technology | Version |
|-------|------------|---------|
| **Frontend** | React.js | 18.2.0 |
| | Chart.js | 4.4.0 |
| | Axios | 1.6.0 |
| **Backend** | .NET Core Web API | 8.0 |
| | Entity Framework Core | 8.0 |
| | SQL Server | 2014 |
| **Tools** | Visual Studio 2022 | 17.8+ |
| | VS Code | Latest |
| | SSMS | 18.0+ |

## 🚀 Quick Start Guide

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org) (v18+)
- [SQL Server 2014](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
- [SQL Server Management Studio](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms)

### 📥 Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/mechinagar-labour-system.git
cd mechinagar-labour-system
# Open SQL Server Management Studio
# Connect to localhost\SQLEXPRESS
# Open and execute: Database Scripts/MechinagarLabourDB.sql
cd MechinagarLabourAPI
dotnet restore
dotnet run
# API will start at: http://localhost:5095
# Swagger Docs: http://localhost:5095/swagger
cd mechinagar-frontend
npm install
npm start
# App will start at: http://localhost:3001
📊 API Endpoints
Method	Endpoint	Description
GET	/api/test	Test API connection
GET	/api/dashboard/stats	Get dashboard statistics
GET	/api/dashboard/ward-stats	Get ward-wise statistics
GET	/api/workers	Get all workers
GET	/api/workers/{id}	Get worker by ID
GET	/api/employers	Get all employers
GET	/api/projects	Get all projects
📂 Project Structure
text
MechinagarLabourSystem/
├── MechinagarLabourAPI/          # .NET 8 Backend
│   ├── Controllers/             # API Endpoints
│   ├── Models/                  # Database Models
│   ├── Data/                    # DbContext
│   └── Program.cs              # Application Entry
├── mechinagar-frontend/         # React Frontend
│   ├── src/
│   │   ├── App.js              # Main Component
│   │   ├── WorkerManagement.js # Worker Module
│   │   ├── EmployerManagement.js # Employer Module
│   │   ├── ProjectManagement.js # Project Module
│   │   ├── ReportManagement.js  # Report Module
│   │   └── api.js              # API Integration
│   └── package.json            # Dependencies
└── Database Scripts/           # SQL Scripts
    └── MechinagarLabourDB.sql  # Database Schema
🤝 Contributing
This project is developed for Mechinagar Municipality. For internal use only.

📄 License
Copyright © 2026 Digital Mechinagar Municipality. All rights reserved.

👨‍💼 Contact
Mechinagar Municipality Office

📧 Email: admin@mechinagar.gov.np

📞 Phone: 023-551234

📍 Address: Mechinagar-5, Jhapa, Nepal

Built with ❤️ for the people of Mechinagar Municipality | © 2026
## 📦 Download & Extract

### Backend API
1. Download `MechinagarLabourAPI.zip`
2. Extract to your local machine
3. Open in Visual Studio 2022
4. Run `dotnet restore`
5. Run `dotnet run`

### Frontend React  
1. Download `mechinagar-frontend.zip`
2. Extract to your local machine
3. Run `npm install`
4. Run `npm start`

### Database
1. Download `Database-Scripts.zip`
2. Extract and run `MechinagarLabourDB.sql` in SSMS
