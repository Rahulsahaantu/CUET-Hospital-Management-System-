# CUET Hospital Management System

A comprehensive Hospital Management System built with Django, designed for managing medical appointments, patient records, and doctor schedules efficiently.

## 🚀 Features

- **Appointment Management**: Slot-based scheduling system for patients and doctors.
- **Medical Records**: Track patient history, diagnoses, and prescriptions.
- **User Roles**: Specialized dashboards for Patients, Doctors, and Administrators.
- **AI Chat Assistant**: Integrated AI to help with medical queries.
- **Real-time Notifications**: Stay updated on appointment status and medical alerts.
- **E-Booklet**: Digital medical history booklet for patients.

## 🛠️ Tech Stack

- **Backend**: Django (Python)
- **Database**: SQLite (Development)
- **Frontend**: HTML, CSS, JavaScript (Vanilla)
- **Authentication**: Django Session-based Auth

## 📋 Prerequisites

- Python 3.8+
- pip (Python package manager)

## ⚙️ Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd CUET-Hospital-Management-System
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply migrations**:
   ```bash
   python manage.py migrate
   ```

5. **Run the development server**:
   ```bash
   python manage.py runserver
   ```

6. **Access the application**:
   Open `http://127.0.0.1:8000` in your browser.

## 📖 API Documentation

Detailed API documentation is available in [API Documentation.md](./API%20Documentation.md).

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
