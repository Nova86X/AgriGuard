# AgriGuard – Cloud-Based Smart Agriculture Platform

## Overview

AgriGuard is a cloud-based smart agriculture platform designed to support farmers by providing intelligent tools and useful agricultural information in one place.

The platform integrates Artificial Intelligence (AI), weather forecasting, crop management, and cloud database services to help users make better-informed decisions about crop cultivation and plant health.

AgriGuard aims to make agricultural technology more accessible through a user-friendly web application with support for both English and Myanmar languages.

## Key Features

### 1. AI-Powered Plant Disease Detection
- Upload plant images for disease identification.
- Uses a trained deep learning model to analyze plant images.
- Displays prediction results to help users identify potential plant diseases.

### 2. Weather Forecasting
- Provides weather information and forecasts.
- Supports multiple cities across Myanmar.
- Uses geographical location data to retrieve relevant weather information.
- Helps farmers consider weather conditions when planning agricultural activities.

### 3. Crop Management
- Allows registered users to manage their crop information.
- Provides a personalized dashboard.
- Enables users to maintain a record of their crops.

### 4. User Authentication
- User registration and login.
- Secure password hashing.
- Session-based authentication.
- Password reset functionality.

### 5. Multilingual Support
- English and Myanmar language options.
- Language selection for a more accessible user experience.

### 6. Cloud-Based Infrastructure
- Cloud-hosted MySQL database using Aiven.
- Web application deployment using Railway.
- Environment-based configuration for deployment settings.

## Technologies Used

| Category | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Artificial Intelligence | TensorFlow, Keras |
| Machine Learning | Deep Learning, Image Classification |
| Database | MySQL |
| Cloud Database | Aiven |
| Cloud Deployment | Railway |
| Weather Data | Open-Meteo API |
| Development Tools | Visual Studio Code, Git, GitHub |

## System Architecture

AgriGuard follows a web-based architecture that connects users to application services and external cloud resources.

              Users
                |
                v
        Web Application
          (Flask)
                |
       +--------+--------+
       |        |        |
       v        v        v
    AI Model  Weather   User & Crop
    (.keras)   API      Management
       |        |        |
       +--------+--------+
                |
                v
          Aiven MySQL
          Cloud Database
                |
                v
         Railway Hosting
*Note: This is a simplified conceptual overview of the system architecture.*

## Project Structure

AgriGuard/
│
├── app.py
├── database/
│   └── db.py
│
├── ai_model/
│   ├── best_agriguard_model.keras
│   └── labels.txt
│
├── languages/
│   ├── en.json
│   └── mm.json
│
├── static/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── uploads/
│
├── templates/
│
├── requirements.txt
├── .gitignore
└── README.md
*The structure above is a simplified overview. Actual folders and files may vary.*

## Live Demo

Live Application: [AgriGuard](https://agriguard-production-8837.up.railway.app/)

## Getting Started

### Prerequisites

- Python 3.x
- pip
- MySQL database
- Git

### Installation

1. Clone the repository:

git clone https://github.com/Nova86X/AgriGuard.git
2. Navigate to the project directory:

cd AgriGuard
3. Create a virtual environment:

python -m venv .venv
4. Activate the virtual environment on Windows:

.venv\Scripts\activate
5. Install the required dependencies:

pip install -r requirements.txt
6. Configure the required environment variables for database connectivity and application settings.

7. Run the application:

python app.py
8. Open your browser and visit:
http://127.0.0.1:5000
## Cloud Deployment

AgriGuard uses cloud services to make the application accessible online.

- Railway: Hosts the Flask web application.
- Aiven: Provides the cloud-hosted MySQL database.

The application uses environment variables to manage deployment configuration and database connection settings.

## Project Purpose

AgriGuard was developed as a university Cloud Computing project to demonstrate how cloud infrastructure, artificial intelligence, and web technologies can be integrated into a practical smart agriculture solution.

## Future Improvements

- Support for additional plant species and diseases.
- Myanmar-language plant disease detection.
- Integration of cloud-based image storage.
- More advanced agricultural recommendations.
- Improved AI model accuracy and performance.

## Contributors

Developed as a university group project.

Mg Hein Htat Aung (Nova86X), Ma May Phyu Sin Thant (MayPhyu1019), Mg Swan Htet (swan1910163)

---

Disclaimer: AgriGuard is an academic project intended for educational and demonstration purposes. AI predictions should be treated as informational guidance rather than a definitive agricultural diagnosis.
