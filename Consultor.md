# Consultor-Tracker
A comprehensive Full-Stack platform for healthcare providers to manage patient appointments, clinical histories, and real-time communication.

## Description
The health services tracker app features a booking engine for appointment reservations, a chat function for direct communication between patients and healthcare assistants (nurses or interns), and access to clinical histories, including patient data (full name, birth date, ID, sex) and appointment records (date, attending doctor, linked tests, results, and doctor's summary). 

Patients can authenticate to view their booking calendar, track the status of their tests (under review or available for download), and access their clinical history. Doctors will have their own authentication, allowing them to manage cases, view a list of patients, and maintain a calendar with marked appointments and unavailable dates. They can also notify patients of cancellations and generate monthly work summaries detailing attended cases by day, with a maximum of 10 patients per day. 

---

-  Role-Based Dashboards: Distinct workflows for Doctors (case management), Patients (booking/results), and Assistants (triage/support).
-  Booking Engine: Interactive calendar for patient reservations with doctor-side availability management, date blocking, and automated cancellation alerts.
-  Clinical Records & Lab Tracking: Secure management of patient data (Full Name, ID, Bio) and appointment history. Tracks test statuses ("Under Review" vs. "Ready") with PDF generation for summaries and results.
-  Real-Time Communication: Integrated chat system between patients and clinical assistants (nurses/interns) with instant notifications.
-  Doctor Productivity Suite: Automated monthly work summaries documenting patient throughput (capped at 10 patients/day) for reporting and billing.
-  Tech Stack: Next.js (Frontend), NestJS (Backend), TypeScript, PostgreSQL, Prisma ORM, WebSockets (Chat), and PDF-lib.

## Stack
-   Frontend: Next.js 14+ (App Router).
-   Backend: NestJS.
-   Database: PostgreSQL. Medical data is highly relational (Doctors → Patients → Appointments → Tests).
-   ORM: Prisma. Provides the best Developer Experience (DX) for TypeScript.
-   Real-time (Chat): Socket.io 
-   Authentication: Passport.js (within NestJS) with JWT. 
-   Styling: Tailwind CSS + Shadcn/UI. 
-   File Storage (PDFs/Tests): Uploadthing.
-   PDF Generation: Puppeteer (server-side).

## Database Schema
-   User: Email, password, role (PATIENT, DOCTOR, ASSISTANT).
-   PatientProfile: Full name, ID, birth date, sex, blood type.
-   DoctorProfile: Specialty, Bio, availability (JSON or separate table for blocked dates).
-   Appointment: Date, status (PENDING, CONFIRMED, CANCELLED), summary (text), doctorId, patientId.
-   MedicalRecord/Test: Link to Appointment, File URL (S3), status (UNDER_REVIEW, READY).
-   ChatMessage: Content, senderId, receiverId, timestamp.

## The "Smart" Booking Engine
- Implement a "Buffer" logic. If an appointment is 30 mins, automatically block 15 mins after it for the doctor to write the summary.

## The Clinical History (PDF Generation)
- Besides of a simple download, create a "Timeline View."

##  The Assistant Chat
-  Use Socket.io Rooms. When a patient opens a chat, they are placed in a "Room" with the Assistant assigned to that Doctor.
- Add "Status Indicators" (Online/Offline) and "Read Receipts."

## Doctor's Monthly Work Summary
- Create a NestJS Cron Job that runs on the 1st of every month. It aggregates all Appointments where status === 'COMPLETED', generates a PDF report, and emails it to the doctor using Resend or Nodemailer.
