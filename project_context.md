# Project Overview: LastMile Meds

## 1. Introduction
**LastMile Meds** is a comprehensive tech solution designed to assist elderly patients in managing their medication schedules. It tackles the critical issue of medication non-adherence among the elderly, especially those who may not be tech-savvy or who live alone.

## 2. Core Features
- **Automated Phone Calls (Twilio Integration):** The system automatically calls the elderly patient on their phone at the scheduled medication time. 
- **Multilingual Support:** The voice prompts are supported in multiple local languages (English, Hindi, Kannada, Telugu, Tamil, Marathi, Bengali, Malayalam) to ensure clear communication.
- **Easy Confirmation:** Patients simply press '1' on their phone keypad to confirm they have taken their medicine. No smartphone or internet is required for the patient.
- **Smart Escalation & Retry:** 
  - If a call is not answered or hung up, the system automatically retries (up to 3 attempts).
  - If all 3 attempts fail, an automated WhatsApp alert is sent to the designated caregiver, ensuring the patient's well-being is immediately addressed.
- **AI-Powered Prescription OCR (Gemini Vision):** Caregivers can upload an image or PDF of a prescription. The backend uses Google's Gemini Vision AI to read the doctor's handwriting, extract the medication details (name, dosage, frequency), and automatically schedule reminders.
- **Caregiver Dashboard:** A web-based dashboard allows caregivers or medical staff to monitor patients, view adherence logs (taken, pending, missed), and manage medication schedules.

## 3. Technology Stack
- **Frontend:** Next.js (React)
- **Backend:** FastAPI (Python)
- **Database:** SQLite (via SQLAlchemy ORM)
- **AI Integration:** Google Generative AI (Gemini 2.5 Flash) for OCR parsing of prescriptions
- **Communication APIs:** Twilio Voice API for outbound calls and Twilio WhatsApp API for caregiver escalations
- **Task Scheduling:** APScheduler for running background jobs and call retries

## 4. Problem Solved
- Elderly patients often forget their medication or find smartphone reminder apps confusing.
- Caregivers cannot always be physically present to remind them.
- LastMile Meds bridges this gap using standard phone calls (accessible via feature phones or landlines) combined with automated escalations, ensuring peace of mind for caregivers and better health outcomes for patients.

## 5. Target Audience
- Elderly individuals living independently.
- Caregivers and family members of elderly patients.
- Healthcare providers, nursing homes, and NGOs focused on elder care.
