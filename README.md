# Artificial Intelligence Crime Detection System

## Overview

AI-powered crime detection system that analyzes network traffic and URL patterns to identify four types of AI-related crimes:
- **Social Engineering** - Deceptive practices to manipulate individuals
- **Misinformation** - False or misleading information spread  
- **Hacking** - Unauthorized access to computer systems
- **Autonomous Weapon Systems** - AI-controlled weapon systems

## Features

- **Crime Detection**: Real-time analysis of network traffic patterns
- **User Management**: Remote users and service provider portals
- **Analytics**: Visual charts and accuracy metrics
- **Data Export**: Download analysis results and datasets

## Technology Stack

- **Backend**: Django 3.x
- **Database**: MySQL 8.0
- **Frontend**: HTML5, CSS3, JavaScript
- **ML**: Python libraries (scikit-learn, pandas, numpy)

## Quick Start

### Prerequisites
- Python 3.7+
- MySQL 8.0+
- pip

### Installation

1. **Clone and Setup**:
   ```bash
   git clone <repository-url>
   cd Artificial_Intelligence_Crime
   python -m venv venv
   venv\Scripts\activate  # Windows
   # source venv/bin/activate  # macOS/Linux
   ```

2. **Install Dependencies**:
   ```bash
   pip install django==3.2.0 mysqlclient pandas numpy scikit-learn matplotlib seaborn
   ```

3. **Database Setup**:
   ```sql
   CREATE DATABASE artificial_intelligence_crime;
   ```
   
   Update `artificial_intelligence_crime/settings.py` with your MySQL credentials.

4. **Run Migrations**:
   ```bash
   cd artificial_intelligence_crime
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Start Server**:
   ```bash
   python manage.py runserver
   ```

Access at: `http://127.0.0.1:8000/`

## Usage

### Remote Users
- Register and login
- Submit network traffic data for analysis
- View crime type predictions

### Service Providers  
- Access admin portal
- View analytics and user management
- Export data and results

## Project Structure

```
Artificial_Intelligence_Crime/
├── artificial_intelligence_crime/          # Django project
│   ├── Remote_User/                       # User application
│   ├── Service_Provider/                  # Admin application  
│   ├── Template/htmls/                    # Frontend templates
│   └── manage.py                          # Django management
├── venv/                                  # Virtual environment
└── Documents_Artificial_Intelligence_Crime/ # Documentation
```

## Data Model

**Key Entities**:
- `ClientRegister_Model`: User profiles
- `prediction_Of_crime_type`: Crime predictions
- `detection_accuracy`: Model accuracy
- `detection_ratio`: Crime type ratios

**Input Parameters**: FID, URL, length_url, length_hostname, Source_IP, Source_Port, Destination_IP, Destination_Port

## License

MIT License

---

**Note**: Educational/research purposes only. Ensure compliance with local laws for production use. 
