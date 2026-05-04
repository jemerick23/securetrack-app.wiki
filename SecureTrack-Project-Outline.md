# SecureTrack – Project Outline (Android App)

## 1. Project Description

SecureTrack is a mobile-based cybersecurity awareness application designed to help users better understand and improve their personal security habits. The application provides a simple and user-friendly interface that allows individuals to assess their current cybersecurity practices and receive a basic risk score along with actionable recommendations. The goal of this application is to simplify complex cybersecurity concepts into something practical and easy for everyday users to understand and apply.

---

## 2. Problem Addressing

Many individuals lack visibility into their personal cybersecurity risk. Users commonly reuse passwords, fail to enable multi-factor authentication, and are often unaware of potential vulnerabilities. This creates significant exposure to security threats such as data breaches and unauthorized access. SecureTrack addresses this problem by providing users with a structured way to evaluate their habits and receive guidance on improving their security posture.

---

## 3. Platform

The application was developed for the Android platform using Android Studio and the Android SDK. Android was selected due to its widespread use and compatibility with various devices, making it an ideal platform for reaching a broad audience.

---

## 4. Front-End / Back-End Support

### Front-End:
- Android UI components (Activities, layouts, and navigation)
- User input forms for security-related questions
- Display screens for risk results and recommendations  

### Back-End (Current Implementation and Future Plans):
- Local processing of user responses and scoring logic
- Potential cloud-based data storage (future implementation)
- Potential API integration for real-time security insights (future enhancement)

---

## 5. Functionality

The core functionality of SecureTrack includes:
- User input of security habits (password usage, 2FA, etc.)
- Risk evaluation based on user responses  
- Display of a security risk score (Low, Medium, High)  
- Navigation between screens using Android activities  
- Restart assessment functionality  
- Share results functionality  

---

## 6. Design (Wireframes – Conceptual)

### Screen 1: Welcome Screen
- App title (SecureTrack)  
- "Start Assessment" button  

### Screen 2: Questionnaire Screen
- Series of Yes/No questions  
- User input via RadioGroups  
- Scrollable layout for improved usability  

### Screen 3: Results Screen
- Display of calculated risk level  
- Personalized recommendations  
- Color-coded results (Low = green, Medium = yellow, High = red)  
- Restart assessment button  
- Share results button  

### Screen 4 (Future Enhancement): History / Tracking
- View previous results  
- Track improvement over time  

---

## 7. Development Goals

### Short-Term Goals:
- Set up Android development environment  
- Build UI and navigation  
- Implement questionnaire and scoring logic  

### Long-Term Goals:
- Integrate data storage (SQLite or SharedPreferences)  
- Improve UI/UX design  
- Add real-time security insights  
- Implement background reminders using WorkManager  

---

## 8. Version Changelog

### Version 1 (Modules 1–3)
- Created initial project outline  
- Defined application purpose and core features  
- Designed basic screen structure  

### Version 2 (Module 5)
- Refined application flow and navigation  
- Expanded database and storage considerations  
- Improved project documentation and structure  

### Version 3 (Final – Module 8)
- Developed full multi-screen Android application  
- Implemented questionnaire and scoring logic  
- Added input validation  
- Finalized UI design and user experience  
- Implemented share functionality  

### Future Enhancements
- Data persistence using SQLite or SharedPreferences  
- Background notifications using WorkManager  
- API integration for real-time cybersecurity insights  
- Migration to Kotlin  

---

## 9. Final Implementation Summary (Module 8)

The SecureTrack application was successfully developed as a working Android prototype. The app includes a fully functional user interface, questionnaire system, and risk evaluation logic.

Key completed features:
- Multi-screen navigation (Welcome, Questionnaire, Results)  
- User input handling using RadioGroups  
- Risk scoring system based on user responses  
- Color-coded results display (Low, Medium, High risk)  
- Personalized recommendation messages  
- Restart assessment functionality  
- Share results feature  

The full Android Studio project, including Java and XML files, is available in this repository.

This final version demonstrates the ability to design, develop, and present a functional mobile application using Android development principles.

---

## 10. Application Screens

### Welcome Screen
![Welcome](https://raw.githubusercontent.com/jemerick23/securetrack-app/main/screenshots/welcome.png)

### Questionnaire Screen
![Questionnaire](https://raw.githubusercontent.com/jemerick23/securetrack-app/main/screenshots/questionnaire.png)

### Results Screen
![Results](https://raw.githubusercontent.com/jemerick23/securetrack-app/main/screenshots/results.png)
