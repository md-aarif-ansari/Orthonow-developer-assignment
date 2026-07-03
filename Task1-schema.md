Task 1 – GTM Event Schema
Overview

OrthoNow currently tracks only page views in Google Analytics 4. This does not provide enough information about how users interact with the website or where they leave the consultation booking journey.

The purpose of this implementation is to capture meaningful user interactions using Google Tag Manager (GTM), send those events to Google Analytics 4 (GA4), and use the collected data to improve marketing performance, booking conversions, and user experience.

GTM Event Schema
Event Name	Trigger Type	Key Parameters	GA4 Report / Audience
consultation_form_submitted	Form Submission Trigger	form_name, page_name, submission_source	Conversions
booking_step_complete	Custom Event Trigger	step_number, step_name, clinic_location	Funnel Exploration
call_now_clicked	Click Trigger	phone_number, clinic_location, page_name	Engagement
whatsapp_chat_opened	Click Trigger	page_name, clinic_location, button_location	Engagement
patient_guide_download	Form Submission + Click Trigger	guide_name, page_name, download_type	Lead Generation
clinic_page_view	Page View Trigger	clinic_name, city, page_title	Pages & Screens
blog_scroll_25	Scroll Depth Trigger	article_title, scroll_percentage, page_name	Engagement
blog_scroll_50	Scroll Depth Trigger	article_title, scroll_percentage, page_name	Engagement
blog_scroll_75	Scroll Depth Trigger	article_title, scroll_percentage, page_name	Content Performance
blog_scroll_100	Scroll Depth Trigger	article_title, scroll_percentage, page_name	Content Completion
Booking Funnel Tracking

The consultation booking form contains three important steps. Google Tag Manager cannot automatically detect multi-step form progress. Therefore, the frontend developer will trigger a custom window.dataLayer.push() event whenever a user successfully completes a booking step.

Google Tag Manager listens for these events and forwards them to Google Analytics 4, where they are used to build a Funnel Exploration report.

Step 1 – Clinic & Specialty Selection
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "Bengaluru",
  specialty: "Orthopaedic"
});
Step 2 – Patient Details
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_details_entered",
  preferred_date: "2026-07-05",
  form_name: "Consultation Form"
});
Step 3 – Booking Confirmation
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 3,
  step_name: "booking_confirmed",
  booking_status: "Success",
  page_name: "Consultation Landing Page"
});
Funnel Drop-off Tracking

Each completed booking step sends a separate custom event to the dataLayer.

Google Tag Manager captures these events and sends them to Google Analytics 4.

Inside GA4, a Funnel Exploration report is configured with the following sequence:

Location & Specialty Selected
Patient Details Entered
Booking Confirmed

This report helps identify exactly where users abandon the booking process.

For example, if many users complete Step 1 but do not continue to Step 2, it may indicate that the form is too long, difficult to understand, or has a technical issue. These insights help the marketing and product teams improve the booking experience and increase conversion rates.

Google Ads Conversion

The event selected as the primary Google Ads conversion is:

consultation_form_submitted

Why this event?

This event represents a completed consultation request, which is the main business goal of the landing page.

Events such as Call Now clicks or WhatsApp opens indicate user interest, but they do not confirm that a lead has actually been generated.

By importing consultation_form_submitted into Google Ads, campaigns can automatically optimise towards users who are more likely to submit consultation requests instead of users who only interact with the page.

Implementation Notes
Google Tag Manager listens for custom window.dataLayer.push() events.
The frontend developer is responsible for implementing these dataLayer events after each successful booking step.
GTM captures the events and forwards them to Google Analytics 4.
Google Ads imports the consultation_form_submitted event as the primary conversion action.
Funnel reports in GA4 help identify where users leave the booking process so improvements can be made based on real user behaviour.