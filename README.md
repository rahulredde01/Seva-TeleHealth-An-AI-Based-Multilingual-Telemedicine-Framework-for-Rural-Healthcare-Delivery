# 📋 Complete System Workflow Documentation

This document outlines the end-to-end workflow of the Rural Healthcare Platform, detailing each step from user registration to system monitoring.

---

## 🔄 System Architecture Overview

The platform consists of four main user roles:

- **Patient:** Books appointments, consults doctors, views health records
- **Doctor:** Manages appointments, conducts consultations, writes prescriptions
- **Pharmacist:** Receives prescriptions, manages inventory, fulfills orders
- **Admin:** Monitors system analytics, manages users, oversees operations

---

## 🎯 Workflow Step-by-Step

### Step 1: User Registration & Onboarding

**Patient Registration:**

1. Patient opens the PWA application
2. Selects preferred language (multilingual support)
3. Enters basic details: Name, Phone, Email, Location
4. Creates password (encrypted using bcrypt)
5. Verifies phone number via OTP
6. System creates user profile in `users` and `patient_profiles` collections
7. Patient is redirected to Patient Dashboard

**Doctor Registration:**

1. Doctor applies through registration form
2. Submits credentials: Medical license, specialization, experience
3. Admin verifies and approves the account
4. Doctor profile created in `doctor_profiles` collection
5. Doctor gains access to Doctor Dashboard

**Pharmacist Registration:**

1. Pharmacy registers with business details
2. Submits pharmacy license and location
3. Admin verifies and approves
4. Pharmacy profile created in `pharmacies` collection
5. Pharmacist gains access to Pharmacy Dashboard

---

### Step 2: Symptom Check (Optional)

1. Patient accesses AI Symptom Checker from dashboard
2. Enters symptoms in simple language or selects from predefined list
3. Frontend sends symptoms to backend API `/api/symptoms/check`
4. Backend forwards data to AI Model (Python Flask API)
5. AI Model analyzes symptoms and returns possible conditions with severity level
6. System stores symptom log in `symptom_logs` collection
7. Patient receives suggestions: Self-care tips OR recommendation to consult doctor
8. If severe, system prompts patient to book immediate appointment

---

### Step 3: Appointment Booking

1. Patient clicks "Book Appointment" on dashboard
2. Selects specialization (e.g., General Physician, Cardiologist)
3. System displays available doctors with ratings and availability
4. Patient selects preferred doctor
5. System shows doctor's available time slots
6. Patient selects date and time
7. Patient confirms booking
8. System creates appointment record in `consultations` collection with status: "Scheduled"
9. Backend triggers notification to both patient and doctor
10. SMS sent to patient with appointment details
11. Push notification sent to doctor's dashboard

---

### Step 4: Pre-Consultation Reminder

1. 24 hours before appointment: System sends SMS reminder to patient
2. 1 hour before appointment: System sends push notification to both patient and doctor
3. Doctor's dashboard highlights upcoming consultation

---

### Step 5: Video Consultation Session

1. At scheduled time, patient clicks "Join Consultation" button
2. System generates unique session ID for the consultation
3. Patient enters waiting room (low-bandwidth friendly UI)
4. Doctor receives notification and clicks "Start Consultation"
5. Video connection established using WebRTC or Twilio API
6. System automatically adjusts to low bandwidth:
    - Reduces video quality if internet is slow
    - Switches to audio-only mode if video fails
    - Maintains stable audio connection as priority
7. Doctor accesses patient's previous health records during consultation
8. Patient describes symptoms and concerns
9. Doctor asks questions and provides diagnosis
10. Consultation duration tracked and recorded

---

### Step 6: Prescription Generation

1. During or after consultation, doctor opens prescription form
2. Doctor enters:
    - Diagnosis details
    - Prescribed medications (medicine name, dosage, duration)
    - Additional instructions (diet, rest, follow-up)
    - Lab tests if required
3. Doctor clicks "Generate Prescription"
4. System creates digital prescription with:
    - Unique prescription ID
    - Timestamp
    - Doctor's digital signature
    - QR code for verification
5. Prescription saved in `prescriptions` collection
6. Prescription automatically linked to patient's health record

---

### Step 7: Electronic Health Record (EHR) Update

1. System updates `health_records` collection with:
    - Consultation summary
    - Diagnosis
    - Prescription details
    - Timestamp and doctor information
2. Patient can now access full medical history in EHR section
3. EHR data cached locally using IndexedDB for offline access
4. When patient goes offline, cached data remains accessible
5. When internet reconnects, system syncs any pending updates

---

### Step 8: Prescription Forwarding to Pharmacy

1. Patient clicks "Send to Pharmacy" on prescription page
2. System shows list of nearby pharmacies based on patient location
3. Patient selects preferred pharmacy
4. System forwards prescription to selected pharmacy via API `/api/pharmacy/receive-prescription`
5. Prescription appears in pharmacy's dashboard with patient contact details
6. Pharmacist receives push notification about new prescription

---

### Step 9: Pharmacy Medicine Fulfillment

1. Pharmacist opens prescription from dashboard
2. Checks medicine availability in `pharmacy_stock` collection
3. If all medicines available:
    - Pharmacist marks items as "Ready for Pickup"
    - System updates prescription status to "Ready"
    - Patient receives SMS: "Your medicines are ready at [Pharmacy Name]"
4. If some medicines unavailable:
    - Pharmacist marks items as "Partially Available"
    - System notifies patient about available and unavailable medicines
    - Suggests alternative pharmacies with stock
5. Pharmacist updates stock levels in system after fulfillment
6. Patient picks up medicines and pharmacist marks prescription as "Completed"

---

### Step 10: Post-Consultation Follow-up

1. If doctor recommended follow-up, system automatically creates reminder
2. Patient receives notification 3 days before follow-up date
3. Patient can easily rebook with same doctor
4. Doctor can view patient's progress through updated health records

---

### Step 11: Payment Processing (Optional)

1. Patient views consultation fee on dashboard
2. Selects payment method:
    - Online payment (UPI, Card, Net Banking)
    - Pay at pharmacy
    - Cash on pickup
3. System processes payment securely
4. Payment status updated in `consultations` collection
5. Receipt generated and sent to patient via SMS/Email

---

### Step 12: Admin Monitoring & Analytics

1. Admin logs into Admin Dashboard
2. Views real-time analytics:
    - Total consultations today/week/month
    - Active users (patients, doctors, pharmacists)
    - Most common health issues (from symptom checker data)
    - Pharmacy fulfillment rates
    - Average consultation duration
    - System uptime and performance metrics
3. Admin can:
    - Approve pending doctor/pharmacy registrations
    - Resolve user complaints
    - Monitor system logs for errors
    - Export reports for health authorities

---

## 🔐 Security & Privacy Throughout Workflow

- **Authentication:** JWT tokens used for all API requests
- **Data Encryption:** All health records encrypted at rest and in transit
- **Role-Based Access:** Users can only access data relevant to their role
- **Audit Logs:** Every action logged with timestamp and user ID
- **HTTPS:** All communication over secure channels
- **Data Anonymization:** Analytics use anonymized data

---

## 📱 Offline Functionality Workflow

1. When patient loses internet connection:
2. Service Worker detects offline status
3. Patient can still access:
    - Previously loaded health records (cached in IndexedDB)
    - Downloaded prescriptions
    - Symptom checker (basic rule-based version)
4. Patient cannot:
    - Book new appointments
    - Start video consultations
    - Send prescriptions to pharmacy
5. When internet reconnects:
    - Service Worker syncs pending actions
    - Updates health records with latest data
    - Sends any queued notifications

---

## 🔔 Notification System Workflow

Notifications are triggered at multiple points:

- **Appointment Booked:** SMS to patient + Push to doctor
- **24h Before Appointment:** SMS reminder to patient
- **1h Before Appointment:** Push notification to both
- **Consultation Started:** Push notification to patient
- **Prescription Generated:** SMS to patient with download link
- **Prescription Forwarded:** Push notification to pharmacy
- **Medicine Ready:** SMS to patient with pickup details
- **Follow-up Reminder:** SMS 3 days before follow-up date

---

## 📊 Data Flow Summary

```
Patient → Registration → Authentication → Dashboard
           ↓
      Symptom Check (Optional) → AI Analysis → Recommendations
           ↓
      Book Appointment → Doctor Notified → Scheduled
           ↓
      Video Consultation → Doctor Diagnosis → Prescription
           ↓
      EHR Updated → Prescription Saved → Offline Cache
           ↓
      Forward to Pharmacy → Stock Check → Fulfillment
           ↓
      Patient Notified → Medicine Pickup → Completed
           ↓
      Admin Analytics → Monitoring → Reports
```

---

## ⚡ Low Bandwidth Optimization Workflow

1. System detects user's internet speed on page load
2. If bandwidth is low (<500 kbps):
    - Images compressed automatically
    - Video quality set to minimum (240p)
    - CSS/JS files served from cache
    - Pagination enabled for large data lists
3. During video consultation:
    - Constant monitoring of connection quality
    - Adaptive bitrate streaming enabled
    - If video fails: switch to audio-only automatically
    - If audio fails: switch to text chat mode
4. All critical data (prescriptions, health records) synced with priority
5. Non-critical data (images, reports) synced when bandwidth improves

---

## 🎯 Success Metrics

The workflow is successful when:

- Patient completes consultation within 15-20 minutes
- Prescription generated and forwarded within 5 minutes
- Medicine ready for pickup within 2-4 hours
- EHR accessible offline within 2 seconds
- System maintains 99.9% uptime
- Video consultation works on connections as low as 256 kbps

---

## 🔧 Error Handling Workflow

1. **Video Connection Fails:**
    - System attempts reconnection (3 retries)
    - Falls back to audio-only mode
    - If audio fails: switches to text chat
    - Doctor can reschedule if consultation cannot proceed
2. **Payment Fails:**
    - System retries payment
    - Offers alternative payment methods
    - Allows "Pay Later" option
3. **Pharmacy Out of Stock:**
    - System suggests alternative pharmacies
    - Notifies patient about delay
    - Doctor can modify prescription if needed
4. **System Downtime:**
    - Offline mode activates automatically
    - Critical data remains accessible
    - Admin receives immediate alert
    - Backup systems activated
