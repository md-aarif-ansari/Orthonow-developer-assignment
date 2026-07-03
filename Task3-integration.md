
---

# Task 3 – Integration Design

## Overview

The consultation landing page collects the patient's **Name** and **Phone Number**. After the form is submitted, the information should be processed automatically without requiring any manual work.

The system should perform three main tasks:

* Save the patient information in HubSpot CRM.
* Send a WhatsApp confirmation message.
* Record the conversion for Google Analytics 4 and Google Ads.

This workflow keeps the process simple, secure, and reliable.

---

# Integration Flow

```
Patient fills the consultation form
        │
        ▼
Frontend validates the input
        │
        ▼
Request sent to Backend API
        │
        ▼
Backend processes the request
        │
        ├────────► HubSpot CRM
        │
        ├────────► Karix WhatsApp API
        │
        └────────► Google Tag Manager
                        │
                        ▼
               Google Analytics 4
                        │
                        ▼
                 Google Ads Conversion
```

---

## Step 1 – Consultation Form

The landing page is developed using HTML, CSS, and JavaScript.

When the user enters their name and phone number, JavaScript performs basic validation. If the information is valid, the form data is sent to the backend through an API request.

At the same time, a **consultation_form_submitted** event is pushed to the dataLayer. Google Tag Manager captures this event and sends it to Google Analytics 4.

---

## Step 2 – Backend Processing

The backend is responsible for handling all business logic.

Instead of calling external services directly from the browser, the backend receives the form data first. This approach protects API keys, allows server-side validation, and makes future changes easier.

After receiving the request, the backend processes the patient information and communicates with the required services.

---

## Step 3 – HubSpot CRM

The backend checks whether the submitted phone number already exists in HubSpot.

* If the phone number is found, the existing contact is updated.
* If no record is found, a new contact is created.

The following information is stored:

* Patient Name
* Phone Number
* Preferred Clinic
* Source: Google Ads – Consultation Landing Page
* Lead Status: New Enquiry

Since this landing page does not collect email addresses, checking by phone number helps reduce duplicate records.

---

## Step 4 – WhatsApp Confirmation

After the patient information is successfully processed, the backend sends a request to the Karix WhatsApp Business API.

The patient receives a confirmation message informing them that their consultation request has been received and that the team will contact them shortly.

---

## Step 5 – Conversion Tracking

When the consultation form is submitted, a custom event is pushed into the dataLayer.

```javascript
window.dataLayer.push({
  event: "consultation_form_submitted",
  form_name: "Consultation Form",
  submission_source: "Landing Page"
});
```

Google Tag Manager sends this event to Google Analytics 4.

The same event is imported into Google Ads as the primary conversion. This helps Google Ads optimise campaigns based on successful consultation requests instead of simple page visits or button clicks.

---

# Biggest Failure Point

The most critical part of this integration is the connection between the backend and HubSpot.

If HubSpot is temporarily unavailable, patient information may not be saved immediately.

To avoid losing enquiries, every form submission should first be stored on the backend. If HubSpot cannot be reached, the backend should retry the request after a short delay until the contact is successfully created or updated.

This approach helps ensure that patient enquiries are not lost due to temporary API issues.

---

# WhatsApp Delivery Monitoring

The WhatsApp confirmation message should normally be delivered within two minutes.

Possible reasons for delays include:

* HubSpot processing delays
* Backend server issues
* Karix API downtime
* Network connectivity problems

To monitor the system, the backend should maintain request logs, API response status, and error records. Alerts can be configured to notify the development team if repeated failures or unusual delays are detected.

---

# Summary

The backend acts as the central point for the entire workflow. It receives the consultation request, validates the data, updates HubSpot, sends the WhatsApp confirmation, and supports conversion tracking through Google Tag Manager and Google Analytics 4.

This design improves security, reduces duplicate records, and provides reliable tracking for marketing campaigns while keeping the frontend simple and easy to maintain.

---

