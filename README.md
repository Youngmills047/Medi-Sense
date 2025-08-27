# Medi-Sense
MediSense: Smart Health Monitoring and Alert System 
1. Introduction
   
      Access to reliable healthcare services is a major challenge in many rural and 
      underserved regions. Elderly patients and individuals with chronic illnesses often face 
      difficulties in reaching hospitals or medical practitioners in time. The MediSense 
      Project addresses this problem by providing a wearable, real-time health monitoring 
      device that not only tracks vital signs but also alerts doctors and caregivers remotely 
      in case of abnormalities. 
      The recent upgrade of the system with a GSM module and SIM card slot allows 
      MediSense to send SMS alerts or phone calls directly to doctors, family members, or 
      emergency responders when a patient is in danger. This ensures timely medical 
      intervention even in areas without internet connectivity.
   
3. Objectives
   
      1. Monitor key health parameters of patients (e.g., heart rate, body temperature, 
      oxygen levels, blood pressure). 
      2. Provide real-time data to patients and caregivers via local display (OLED/LCD). 
      3. Enable emergency alerts using GSM when abnormal readings are detected. 
      4. Improve healthcare access for elderly and rural populations without requiring 
      expensive infrastructure. 
      5. Provide a low-cost, portable, and user-friendly health monitoring solution.
          
5. System Components
   
      • ESP32-WROOM Microcontroller – Central control unit with Wi-Fi & Bluetooth 
      capabilities. 
      • Health Sensors: 
      o Heart rate & SpO₂ sensor (MAX30100 / MAX30102). 
      o Temperature sensor (DS18B20 / LM35). 
      o Blood pressure module (optional). 
      • Display: OLED/LCD screen for live data feedback. 
      • GSM Module: SIM800L / SIM900 with SIM card slot for SMS/Call alerts. 
      • Power Supply: Rechargeable battery with USB-C charging port. 
      • User Controls: Push buttons / emergency SOS button.
   
7. Working Principle
        1. Data Collection – Sensors continuously capture patient vitals (pulse, oxygen, 
        temperature, etc.). 
        2. Processing – ESP32 processes readings and checks them against safe 
        threshold limits. 
        3. Local Display – Patient can view readings on the OLED/LCD screen. 
        4. Alert Mechanism: 
        o If readings are abnormal (e.g., low oxygen, high fever, irregular pulse), the 
        ESP32 triggers the GSM module. 
        o GSM sends an SMS alert with patient’s health status and location (if GPS 
        is integrated). 
        o In critical conditions, the system can make an auto-dial call to the 
        doctor/caregiver. 
        5. Emergency Button – Patient can manually press an SOS button to request help 
        instantly.
   
9. Features
        • Continuous health monitoring. 
        • Real-time alerts via SMS/Call (no internet required). 
        • Compact, portable design. 
        • Easy to use for elderly patients. 
        • Potential integration with cloud dashboards (when internet is available). 
        • Cost-effective solution for rural healthcare challenges. 
11. Applications 
        • Elderly people living alone in rural areas. 
        • Remote clinics with limited healthcare staff. 
        • Chronic illness monitoring (hypertension, diabetes, respiratory diseases). 
        • Emergency response systems. 
12. Advantages 
        • Works even in areas without internet (thanks to GSM). 
        • Provides timely alerts that can save lives. 
        • Low-cost compared to hospital monitoring systems. 
        • Can be scaled for community health programs. 
13. Future Enhancements 
        • Integration with GPS module for location tracking. 
        • Addition of IoT/Cloud support for storing patient history. 
        • Mobile app for real-time tracking by doctors. 
        • AI-based predictive analysis for early diagnosis. 
        • Solar-powered version for off-grid areas. 
14. Conclusion 
        The MediSense project with GSM integration bridges the gap between rural 
        communities and healthcare providers. By combining low-cost sensors, microcontroller 
        technology, and GSM communication, it offers a lifeline to elderly and vulnerable 
        individuals. The system ensures that doctors are alerted in time, potentially saving lives 
        and reducing the burden on healthcare facilities. 
