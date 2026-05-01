Biolink – Smart Alzheimer’s Wearable
📌 Overview

Biolink is a wearable solution designed to assist Alzheimer’s patients by improving their safety, navigation, and independence.
The system integrates real-time location tracking and alert mechanisms to help caregivers monitor patients and prevent wandering incidents.

🚩 Problem Statement

Alzheimer’s patients often experience memory loss and disorientation, which can lead to wandering and unsafe situations. 
Continuous manual monitoring is difficult for caregivers and can limit patient independence.

💡 Solution

Biolink introduces a shoe-based wearable device that enables real-time tracking and automated alerts. 
By embedding tracking hardware into a wearable form factor, the system ensures both usability and continuous monitoring.

⚙️ Features
📍 Real-time GPS tracking
🚨 SMS-based alert system for abnormal movement or geofence breach
👟 Wearable design integrated into footwear
📡 Remote monitoring by caregivers
🛠️ Tech Stack

Hardware:

Arduino Uno
NEO-6M GPS Module
SIM800L GSM Module

Software:

Arduino IDE (Embedded C)
Serial communication for GPS and GSM integration
🔧 How It Works

The NEO-6M GPS module continuously acquires the patient’s location coordinates and sends them to the Arduino Uno. 
The system processes this data and monitors movement patterns or predefined safe zones. 
If the patient moves beyond a set boundary or unusual activity is detected, the SIM800L GSM module sends an SMS alert with location details
to the caregiver for immediate action.

🎯 Objectives
Enhance safety and monitoring of Alzheimer’s patients
Provide real-time location tracking and alerts
Allow patients to move independently without constant supervision
🚀 Future Improvements
Mobile app for live tracking
Fall detection using motion sensors
Battery optimization for longer usage
AI-based anomaly detection
📌 Status

Prototype ---- In Progress 

🤝 Contributors
Yazhini
