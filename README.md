# 🛡️ AI-Driven Cyber Threat Prevention System

An AI-powered Windows desktop cybersecurity application built using **Python, PyQt6, SQLite, and Scikit-learn**. It provides an intelligent security dashboard for phishing detection, real-time threat monitoring, anomaly scoring, and simulated protection actions.

The system combines machine learning, desktop application development, and cybersecurity monitoring to provide a unified platform for identifying and managing potential cyber threats.

## 🚀 Features

- **Secure Authentication:** Login and signup functionality with hashed passwords.
- **AI-Based Phishing Detection:** Detects potentially malicious URLs, emails, and messages using machine learning.
- **Real-Time Threat Monitoring:** Monitors system activity and calculates anomaly scores.
- **Emergency Response:** Provides simulated quarantine and threat response actions.
- **Security Logs:** Stores authentication, phishing, threat, device, and protection events using SQLite.
- **Interactive Dashboard:** Premium dark-themed interface with animated-style widgets and live charts.
- **Standalone Phishing Scanner:** Independent phishing detection module integrated with shared backend services.
- **System Tray Support:** Provides background application access.
- **Windows Startup Option:** Includes a startup toggle.
- **Report Generation:** Exports security reports in CSV format.
- **EXE Packaging:** Supports creating a standalone Windows executable using PyInstaller.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application development |
| PyQt6 | Desktop graphical user interface |
| SQLite | Database management |
| Scikit-learn | Machine learning and threat detection |
| Pandas | Data processing |
| NumPy | Numerical computations |
| PyInstaller | Windows executable packaging |
| CSV | Security report generation |

## 📁 Project Structure

```text
AI-Driven-Cyber-Threat-Prevention/
│
├── main.py
├── build_exe.py
├── installer_script.iss
├── launch_all.bat
│
├── assets/
│   ├── icons/
│   ├── themes/
│   ├── images/
│   └── sounds/
│
├── database/
├── models/
├── reports/
├── gui/
├── monitoring/
├── protection/
├── phishing_detection/
├── authentication/
├── analytics/
├── config/
└── utils/
```

## ⚙️ Installation and Setup

### Prerequisites

- Windows 10 or Windows 11
- Python 3.10 or above (subject to project dependency compatibility)
- Git
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Nishtha1118/AI-Powered-Cyber-Threat-Detection-and-Phishing-Prevention.git
```

### Step 2: Open the Project Directory

```bash
cd AI-Powered-Cyber-Threat-Detection-and-Phishing-Prevention
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

Install the required packages using:

```bash
pip install -r requirements.txt
```

### Step 5: Launch the Application

You can launch the application using:

```bash
python main.py
```

Alternatively, run:

```bash
launch_all.bat
```

## 🔍 Phishing Detection Module

The project includes a standalone phishing detection module that analyzes:

- Suspicious URLs
- Phishing emails
- Potentially malicious text messages

It uses machine learning-based classification to identify potentially harmful content and provides detection results to help users assess cybersecurity risks.

## 📊 Real-Time Threat Monitoring

The monitoring module provides:

- System activity monitoring
- Anomaly score calculation
- Threat event logging
- Security alerts
- Dashboard-based monitoring

## 📈 Reporting and Analytics

The analytics module provides security event summaries and CSV report generation, helping users review phishing detections, system alerts, and protection activities.

## 📦 Build Windows Executable

To generate a standalone Windows executable:

```bash
python build_exe.py
```

The generated executable will be available in the `dist/` directory after a successful build.

The project also includes an Inno Setup installer script for creating a Windows installer.

## 🔐 Security and Safety

- Passwords are stored using hashing rather than plain text.
- Security events are recorded in a local SQLite database.
- Protection and quarantine operations are designed as safe simulations.
- The application is intended for local cybersecurity monitoring and educational purposes.

**Disclaimer:** This project is developed for educational, research, and defensive cybersecurity purposes only. Detection results are predictions and should not be treated as guaranteed security assessments.

## 🔮 Future Enhancements

- Integration of advanced deep learning models for phishing detection.
- Improved URL and email feature extraction.
- Explainable AI for threat classification.
- Advanced anomaly detection techniques.
- Enhanced threat intelligence integration.
- Cloud-based security monitoring.
- Improved security analytics and visualization.

## 👩‍💻 Author

**Nishtha Pandey**

- GitHub: https://github.com/Nishtha1118
- LinkedIn: https://www.linkedin.com/in/nishtha-pandey-b163b3301/

## ⭐ Support

If you find this project useful, consider giving the repository a star!

---

**Built with Python, Machine Learning, and Cybersecurity.**
