# 💊 MedFinder – Emergency Medicine Finder
 
A web-based emergency medicine finder application built with React. MedFinder helps patients locate medicines at nearby pharmacies in Chennai, send SOS emergency alerts, and allows pharmacy staff and admins to manage stock and monitor alerts in real time.
 
🌐 **Live Demo:** [https://vermillion-pasca-0dfdac.netlify.app/](https://vermillion-pasca-0dfdac.netlify.app/)
 
---
 
## 📋 Table of Contents
 
- [Features](#features)
- [Demo Credentials](#demo-credentials)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Medicines Available](#medicines-available)
- [Pharmacies](#pharmacies)
- [Testing](#testing)
- [Screenshots](#screenshots)
 
---
 
## ✨ Features
 
### 👤 Customer / Patient
- Search medicines by **name**, **generic name**, **symptom**, or **category**
- View **pharmacy availability** and **stock levels** sorted by distance
- See **prescription requirements** for each medicine
- Add medicines to **cart**
- Send **SOS emergency alerts** with real-time status updates
- **Register** and **login** securely
 
### 🏥 Pharmacy
- View and **update medicine stock** levels
- Monitor **incoming orders**
- Dashboard with stock overview
 
### 🛡️ Admin
- **User management** — activate or suspend accounts
- **Medicine registry** — view all medicines and total stock
- **Emergency alerts** — monitor and resolve SOS alerts
- **Platform analytics** — search trends, active pharmacies, medicine availability
 
---
 ### Screenshots
 <img width="1600" height="820" alt="image" src="https://github.com/user-attachments/assets/28ec6625-1eb3-4fe3-86d3-d19ff4835968" />
 <img width="1600" height="820" alt="image" src="https://github.com/user-attachments/assets/1208b9c7-c036-46d5-bff7-453a0e339115" />
 <img width="1600" height="820" alt="image" src="https://github.com/user-attachments/assets/fc842180-6c88-4d2c-90f4-3fa9edd0a9f7" />
 <img width="1600" height="821" alt="image" src="https://github.com/user-attachments/assets/28067a0d-86d9-4871-8ecd-a28b55d9e6ce" />
 <img width="1911" height="974" alt="image" src="https://github.com/user-attachments/assets/b2af2352-ac6d-4c58-bfab-799733b7c90b" />





## 🔐 Demo Credentials
 
| Role | Email | Password |
|---|---|---|
| Customer / Patient | patient@demo.com | demo123 |
| Pharmacy | pharmacy@demo.com | demo123 |
| Admin | admin@demo.com | demo123 |
 
---
 
## 🛠️ Tech Stack
 
| Technology | Usage |
|---|---|
| React 18 | Frontend UI |
| Babel Standalone | JSX transpilation in browser |
| HTML5 / CSS3 | Structure and styling |
| Nunito (Google Fonts) | Typography |
| Netlify | Deployment |
 
> No build tools required — runs directly in the browser as a single HTML file.
 
---
 
## 🚀 Getting Started
 
### Option 1 — Open Directly
Simply open `medfinder.html` in any modern browser.
 
### Option 2 — Run with Local Server (for Selenium testing)
```bash
# Navigate to project folder
cd path/to/project
 
# Start Python server
python -m http.server 8000
 
# Open in browser
http://localhost:8000/medfinder.html
```
 
### Option 3 — Use the Live Deployed Link
```
https://vermillion-pasca-0dfdac.netlify.app/
```
 
---
 
## 📁 Project Structure
 
```
medfinder/
│
├── medfinder.html          # Main application (single file)
├── README.md               # Project documentation
└── tests/
    └── MedFinder Tests.side  # Selenium IDE test project
```
 
---
 
## 💊 Medicines Available
 
| Medicine | Category | Prescription |
|---|---|---|
| Paracetamol 500mg | Analgesic | No |
| Amoxicillin 250mg | Antibiotic | Yes |
| Cetirizine 10mg | Antihistamine | No |
| Atorvastatin 20mg | Cardiac | Yes |
| Metformin 500mg | Other | Yes |
| Ibuprofen 400mg | Analgesic | No |
| Azithromycin 500mg | Antibiotic | Yes |
 
---
 
## 🏥 Pharmacies (Chennai)
 
| Pharmacy | Location | Distance |
|---|---|---|
| MedPlus T.Nagar | 45 Usman Road, T.Nagar | 0.8 km |
| Apollo Pharmacy | 12 Anna Salai | 1.2 km |
| Guardian Pharmacy | 78 Velachery Main Rd | 2.5 km |
| Netmeds Store | 23 Nungambakkam High Rd | 3.1 km |
| Frank Ross Pharmacy | 55 Greams Road | 4.0 km |
 
---
 
## 🧪 Testing
 
This project is tested using **Selenium IDE** (Desktop App).
 
### Test Cases
 
| Test Name | Type | Description |
|---|---|---|
| Test_Login_Customer | Functional | Login with valid customer credentials |
| Test_Login_Wrong_Password | Functional | Login with wrong password → verify error |
| Test_Search_Paracetamol | Functional | Search medicine by name → verify result |
| Test_Search_Fever | Functional | Search by symptom → verify medicines appear |
| Test_SOS_Button | Functional | Click SOS → verify alert dispatched |
| Test_Add_To_Cart | Functional | Search medicine → add to cart |
| Test_Logout | Functional | Logout → verify redirect to login page |
| Test_Admin_Login | Functional | Admin login → verify all dashboard tabs |
| Test_Page_Load_Time | Non-Functional | Page loads within acceptable time |
| Test_Mobile_Viewport | Non-Functional | UI renders correctly on mobile screen size |
 
### Tools Used
 
| Tool | Purpose |
|---|---|
| Selenium IDE (Desktop) | Record and replay UI tests |
| Chrome Browser | Test execution |
 
### How to Run Tests
1. Download [Selenium IDE Desktop App](https://github.com/SeleniumHQ/selenium-ide/releases)
2. Open the app → click **"Open existing project"**
3. Select `tests/MedFinder Tests.side`
4. Set Base URL to `https://vermillion-pasca-0dfdac.netlify.app/`
5. Click **▶▶ Run All Tests**
 
---
 
## 👨‍💻 Author
 
Made with ❤️ for emergency healthcare access in VIT.
 
---
 
## 📄 License
 
This project is open source and available under the SHIBAM BANIK.
