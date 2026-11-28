::: {align="center"}
# 🏥 Care Your Health

### Smart Multi-Hospital Management System

**One connected healthcare platform for hospitals, doctors, staff, and
patients --- with AI-powered assistance and medical image analysis.**

`<br>`{=html}

![PHP](https://img.shields.io/badge/PHP-Backend-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-UI-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?logo=css3&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Android-2E8B57)
![AI](https://img.shields.io/badge/AI-Chatbot%20%2B%20Vision-8A2BE2)

`<br>`{=html}

**Patients first. Hospitals connected. Healthcare smarter.**
:::

------------------------------------------------------------------------

## 📌 Table of Contents

-   [🌟 About the Project](#-about-the-project)
-   [🎯 Project Goals](#-project-goals)
-   [✨ Key Features](#-key-features)
-   [🤖 AI Healthcare Assistant](#-ai-healthcare-assistant)
-   [🩻 AI Medical Image Analysis](#-ai-medical-image-analysis)
-   [🏥 Multi-Hospital Architecture](#-multi-hospital-architecture)
-   [🧑‍💼 Hospital Admin Panel](#-hospital-admin-panel)
-   [🧑‍⚕️ Patient Portal](#️-patient-portal)
-   [📱 Mobile Application](#-mobile-application)
-   [🗃️ Database Design](#️-database-design)
-   [🧰 Technology Stack](#-technology-stack)
-   [📂 Project Structure](#-project-structure)
-   [⚙️ Installation & Setup](#️-installation--setup)
-   [🔐 Configuration & Security](#-configuration--security)
-   [🧪 Example Workflows](#-example-workflows)
-   [🖼️ Screenshots](#️-screenshots)
-   [🛣️ Project Scope & Notes](#️-project-scope--notes)
-   [🤝 Contributing](#-contributing)
-   [⚠️ Medical Disclaimer](#️-medical-disclaimer)
-   [📄 License](#-license)

------------------------------------------------------------------------

## 🌟 About the Project

**Care Your Health** is a web-based **Smart Hospital Management System**
designed around a multi-hospital model. It brings hospital
administration and patient-facing services into one connected platform.

The system includes separate experiences for:

-   🏥 **Hospital administrators** --- manage hospital operations and
    records.
-   🧑‍⚕️ **Patients** --- discover hospitals, book appointments, and
    access their patient area.
-   🤖 **AI assistant users** --- interact with an AI healthcare
    chatbot.
-   🩻 **Image analysis users** --- submit supported medical images for
    AI-generated explanatory analysis.

Each registered hospital is provisioned with its own hospital database,
while patient identity and hospital membership are maintained centrally.
This design avoids creating a separate duplicate patient identity for
every hospital.

## 🎯 Project Goals

-   Simplify routine hospital administration.
-   Support multiple hospitals through a shared platform.
-   Make hospital and doctor discovery easier for patients.
-   Digitize appointment booking and patient visit workflows.
-   Keep hospital operational records organized.
-   Provide AI-assisted health information and image explanations.
-   Offer a mobile-friendly patient experience and an Android WebView
    app.

------------------------------------------------------------------------

## ✨ Key Features

  -----------------------------------------------------------------------
  Area                                Features
  ----------------------------------- -----------------------------------
  🏥 Multi-hospital                   Hospital registration, application
                                      number, hospital-specific database
                                      provisioning

  🔐 Authentication                   Hospital admin login, patient
                                      registration/login, OTP
                                      verification, forgot/reset password
                                      flows

  🧑‍💼 Administration                   Dashboard, departments, doctors,
                                      staff, services, settings

  📅 Appointments                     Hospital/department/doctor
                                      selection, date and time selection,
                                      booking, confirmation, appointment
                                      history and cancellation

  🧑‍🤝‍🧑 Patient management               Central patient accounts, hospital
                                      mapping, patient profiles and
                                      hospital-specific patient codes

  🏨 Hospital operations              Rooms, beds, admissions, medical
                                      records, prescriptions and
                                      laboratory test listings

  💳 Billing                          Bills, bill items, invoice/print
                                      views and payment records

  📊 Reports                          Reports dashboard and export
                                      endpoint

  🔳 QR                               Hospital QR entry page

  🤖 AI                               Conversational healthcare assistant
                                      with patient-specific conversation
                                      handling

  🩻 Vision AI                        JPG, PNG and WEBP image upload and
                                      AI-generated image analysis

  📱 Mobile                           Responsive mobile web experience
                                      and included Android APK
  -----------------------------------------------------------------------

### 🔎 Important terminology

-   **Hospital service** means a facility-provided service such as
    consultation, laboratory testing, radiology, procedure, surgery,
    therapy, emergency care or vaccination.
-   **Doctor-service mapping** connects a doctor to the services they
    provide. It is separate from the hospital's master service
    catalogue.
-   **Doctor availability** stores the doctor's available days/time
    slots; it is not the same thing as a service.

------------------------------------------------------------------------

## 🤖 AI Healthcare Assistant

The project includes an AI-powered conversational assistant in the
patient-facing experience.

### What it provides

-   💬 Natural-language question and answer interaction.
-   🧵 Patient-specific conversation handling.
-   🗂️ Conversation history support.
-   ➕ New conversation support.
-   🧹 Clear conversation support.
-   🎯 Selected-conversation handling.
-   🛡️ Patient authentication checks before protected AI operations.
-   🧾 JSON-based API responses for the chat interface.
-   🩺 Medical-safety instructions intended to keep responses
    informational and encourage professional care when needed.

### Example prompts

``` text
"I have a mild headache. What general self-care steps are commonly recommended?"

"What is the difference between an MRI and an X-ray?"

"What information should I keep ready before visiting a cardiologist?"

"Explain what fasting means before a blood test."
```

### Example interaction

``` text
Patient:
What is an MRI scan?

AI assistant:
An MRI uses magnetic fields and radio waves to create detailed images
of structures inside the body. Your clinician can explain whether it
is appropriate for your symptoms and which preparation instructions
apply to your scan.
```

> The chatbot provides general information. It does not replace a
> doctor, diagnose a condition, prescribe medication, or make
> emergency-care decisions.

------------------------------------------------------------------------

## 🩻 AI Medical Image Analysis

Care Your Health also contains a separate **AI medical image analysis**
workflow powered by a vision-capable AI service.

### Implemented image workflow

1.  🔐 Checks that the patient is authenticated.
2.  🛡️ Uses a session-based CSRF token.
3.  📤 Accepts supported image uploads.
4.  🔍 Validates image MIME type and image information.
5.  🖼️ Supports **JPEG/JPG, PNG and WEBP** image formats.
6.  📦 Enforces a maximum upload size of **10 MB** in the image-analysis
    implementation.
7.  🧠 Sends the image to the configured NVIDIA vision endpoint.
8.  📝 Displays a structured AI-generated explanation.
9.  🚦 Includes urgency-oriented language/indicators in the analysis
    flow.
10. 📋 Provides image preview and copy-analysis functionality.
11. 📱 Uses a responsive interface for mobile screens.

### Example use cases

-   Asking for a plain-language explanation of an uploaded medical
    image.
-   Understanding terminology that appears in an image-related report.
-   Preparing questions to discuss with a qualified healthcare
    professional.

### Example request

``` text
"Please explain the visible information in this uploaded image
in simple language and tell me what questions I should ask my doctor."
```

### Image analysis safety

AI image interpretation can be wrong or incomplete. Image quality,
missing clinical history, and model limitations can affect the output.
Do not use this feature to confirm or rule out a disease, delay medical
care, or make treatment decisions. A qualified clinician must interpret
medical images in the appropriate clinical context.

------------------------------------------------------------------------

## 🏥 Multi-Hospital Architecture

The system uses a **central database + separate hospital databases**
approach.

``` text
                       CARE YOUR HEALTH
                              │
                 ┌────────────┴────────────┐
                 │                         │
          CENTRAL DATABASE           HOSPITAL DATABASES
       hospital_management                  │
                 │                ┌─────────┼─────────┐
       ┌─────────┼─────────┐      │         │         │
       │         │         │   Hospital  Hospital  Hospital
   Patient   Patient   Hospital   A         B         C
   Accounts  Profiles  Mapping    │         │         │
                                  └─ Departments, Doctors,
                                     Staff, Services,
                                     Appointments, Billing,
                                     Rooms, Beds, Admissions...
```

### Central database

The central `hospital_management` database is used for shared identity
and hospital-level mapping, including:

-   `patient_accounts`
-   `patient_profiles`
-   `patient_hospital_mapping`
-   `hospital_registration`
-   AI conversation/message data where configured

### Hospital database

A hospital database is provisioned using the hospital application
number:

``` text
hospital_<application_no>
```

The supplied hospital schema defines hospital operational tables such
as:

-   `departments`
-   `doctors`
-   `staff`
-   `services`
-   `doctor_services`
-   `doctor_availability`
-   `appointments`
-   `medical_records`
-   `prescriptions`
-   `prescription_items`
-   `lab_tests`
-   `billing`
-   `bill_items`
-   `payments`
-   `rooms`
-   `beds`
-   `admissions`

### Why this design?

-   🧩 Hospital operational data is separated by hospital.
-   👤 Patient identity is maintained centrally.
-   🔗 A patient can be linked to multiple hospitals through mapping
    records.
-   🏷️ Each hospital can maintain its own patient code and operational
    records.

------------------------------------------------------------------------

## 🧑‍💼 Hospital Admin Panel

The admin area contains hospital-specific management modules.

### 📊 Dashboard

-   Hospital overview and operational summary.
-   Appointment and department chart areas.
-   Recent appointment/activity sections.

### 🏢 Departments

-   Department records.
-   Department descriptions and locations.
-   Department status.
-   Head-doctor relationship.

### 🩺 Doctors

-   Doctor profiles and department association.
-   Qualification and specialization details.
-   Medical license information.
-   Experience and consultation fee.
-   Profile photo and active/inactive status.

### 👥 Staff

-   Staff profiles.
-   Department association.
-   Contact and designation details.
-   Joining date, salary and profile photo fields.
-   Active/inactive status.

### 🧪 Services

The hospital service catalogue supports service categories defined in
the database:

-   Consultation
-   Diagnostic
-   Laboratory
-   Radiology
-   Procedure
-   Surgery
-   Therapy
-   Emergency
-   Vaccination
-   Other

Service records include department, code, description, consultation
mode, duration, fee, preparation instructions and status.

### 🔗 Doctor Services

The `doctor_services` table maps doctors to services and can store
doctor-specific consultation fee and duration overrides. This mapping is
distinct from the service catalogue.

### 📅 Doctor Availability

The database includes doctor availability records for day/time-based
scheduling.

### 🗓️ Appointments

-   Patient-to-hospital mapping.
-   Doctor and service association.
-   Appointment number and token number.
-   Date and time.
-   Appointment type and consultation mode.
-   Symptoms/notes and appointment status.

Appointment status values in the schema:

`Scheduled` · `Checked-In` · `In-Progress` · `Completed` · `Cancelled` ·
`No-Show`

### 🧑‍🤝‍🧑 Patients

-   Central patient identity linked to a hospital.
-   Hospital-specific patient mapping/code.
-   Patient listing and management workflows.

### 🏨 Rooms, Beds & Admissions

-   Room and bed records.
-   Admission records linked to hospital patient mappings.
-   Admission/discharge-oriented workflows.

### 📋 Medical Records, Prescriptions & Lab Tests

-   Medical record listings.
-   Prescription records and prescription items.
-   Laboratory test records.

### 💳 Billing, Invoices & Payments

-   Bill creation and bill items.
-   Invoice/print views.
-   Manual payment record management.

**Payment gateway note:** the project documentation identifies payment
records as manual records. A live payment gateway/API is not included in
the supplied project update.

### 📈 Reports

-   Reports interface.
-   Report export endpoint.

### ⚙️ Settings

-   Hospital settings interface.

### 🔳 Patient QR

-   Hospital QR entry page.
-   QR-based access/entry support.

------------------------------------------------------------------------

## 🧑‍⚕️ Patient Portal

The patient-facing portal includes:

-   📝 Patient registration.
-   🔐 Patient login and logout.
-   ✉️ OTP-based verification flow.
-   🔑 Forgot/reset password workflows.
-   🏠 Patient dashboard.
-   👤 Patient profile and profile update workflow.
-   🏥 Hospital discovery/search pages.
-   📅 Appointment booking flow.
-   🗓️ Hospital, department, doctor, date and time selection.
-   ✅ Appointment confirmation/success page.
-   📋 My Appointments.
-   ❌ Appointment cancellation flow.
-   🤖 AI healthcare assistant.

Patient accounts are centrally identified and mapped to hospitals rather
than duplicated as separate full patient identities in each hospital
database.

------------------------------------------------------------------------

## 📱 Mobile Application

The repository includes a mobile web experience under `mobile/` and an
Android package:

``` text
CareYourHealth.apk
```

Mobile web features include:

-   Patient login/logout.
-   Patient dashboard.
-   Hospital search and discovery.
-   Hospital selection.
-   Department and doctor selection.
-   Date and time selection.
-   Appointment booking and confirmation.
-   My Appointments.
-   Patient profile.
-   Notifications page.
-   Forgot/reset password and OTP flow.
-   AI assistant.
-   AI medical image analysis.
-   Mobile API endpoints for dashboard, hospitals and appointments.

The Android application is included as an APK in the project archive.
The PHP application still needs to be hosted on a reachable server for
the WebView-based experience to load its pages.

------------------------------------------------------------------------

## 🗃️ Database Design

### Hospital operational schema

The supplied SQL file is:

``` text
database/hospital_schema.sql
```

  Table                   Purpose
  ----------------------- --------------------------------------------
  `departments`           Hospital departments
  `doctors`               Doctor details and department relationship
  `staff`                 Hospital staff
  `services`              Hospital service catalogue
  `doctor_services`       Doctor-to-service mapping
  `doctor_availability`   Doctor schedule/availability
  `appointments`          Patient appointments
  `medical_records`       Medical record entries
  `prescriptions`         Prescription headers
  `prescription_items`    Prescribed items
  `lab_tests`             Laboratory test records
  `billing`               Bill headers
  `bill_items`            Bill line items
  `payments`              Payment records
  `rooms`                 Hospital rooms
  `beds`                  Room bed inventory
  `admissions`            Patient admissions

### Patient relationship

``` text
patient_accounts
      │ account_id
      ▼
patient_hospital_mapping
      │ mapping_id
      ├──────────────► hospital_id
      └──────────────► hospital-specific patient code

Hospital DB:
appointments.mapping_id ──► patient_hospital_mapping.mapping_id
admissions.mapping_id   ──► patient_hospital_mapping.mapping_id
```

The central database schema is an environment dependency; the archive
includes the hospital operational schema, not a complete
central-database SQL dump. Configure the central tables to match the
application before running the project.

------------------------------------------------------------------------

## 🧰 Technology Stack

  -----------------------------------------------------------------------
  Technology                          Role
  ----------------------------------- -----------------------------------
  **PHP**                             Server-side application and
                                      business logic

  **MySQL**                           Central and hospital-specific data
                                      storage

  **HTML5**                           Page structure

  **CSS3**                            Responsive styling and layouts

  **JavaScript**                      Client-side interaction and
                                      validation

  **Chart.js**                        Dashboard chart visualizations
                                      where included

  **PHPMailer**                       Email delivery for OTP/email
                                      workflows

  **Gemini API**                      Conversational AI integration in
                                      the relevant AI configuration

  **NVIDIA API**                      AI model endpoint used by the
                                      vision/image-analysis workflow and
                                      configured assistant integration

  **Geoapify**                        Geocoding/places integration
                                      configuration

  **Android WebView**                 Android app wrapper for the mobile
                                      web experience
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📂 Project Structure

``` text
Hospital_Management_System/
│
├── index.php
├── CareYourHealth.apk
│
├── config/
│   └── database.php
│
├── database/
│   └── hospital_schema.sql
│
├── includes/
│   ├── config.php
│   ├── functions.php
│   ├── validation.php
│   ├── mail.php
│   ├── gemini.php
│   ├── nvidia.php
│   └── geoapify.php
│
├── auth/
│   ├── hospital_registration.php
│   ├── send_mail.php
│   ├── verify_otp.php
│   ├── hospital_database.php
│   ├── login.php
│   ├── login_check.php
│   ├── forgot_password.php
│   └── reset_password.php
│
├── admin/
│   ├── admin_dashboard.php
│   ├── departments.php
│   ├── doctors.php
│   ├── staff.php
│   ├── patients.php
│   ├── appointments.php
│   ├── services.php
│   ├── billing.php
│   ├── invoice.php
│   ├── payments.php
│   ├── reports.php
│   ├── settings.php
│   ├── css/
│   └── js/
│
├── patient_portal/
│   ├── dashboard.php
│   ├── auth/
│   ├── appointments/
│   ├── hospitals/
│   ├── profile/
│   └── ai/
│
├── mobile/
│   ├── index.php
│   ├── dashboard.php
│   ├── hospitals.php
│   ├── book.php
│   ├── my_appointments.php
│   ├── profile.php
│   ├── notifications.php
│   ├── api/
│   └── ai/
│
├── PHPMailer/
├── assets/
├── uploads/
└── docs/
```

------------------------------------------------------------------------

## ⚙️ Installation & Setup

The following is a local-development setup outline for an
Apache/PHP/MySQL environment such as XAMPP.

### 1. Install the required software

-   XAMPP or another Apache + PHP + MySQL environment.
-   A PHP version compatible with the codebase.
-   A web browser.
-   Git (optional, for cloning and version control).

Enable the PHP extensions used by the application, including **mysqli**
and **cURL**. The image upload workflow also relies on PHP's file/image
validation capabilities.

### 2. Place the project in the web root

For XAMPP, extract the project into:

``` text
C:\xampp\htdocs\Hospital_Management_System
```

### 3. Create the central database

Create a MySQL database named:

``` sql
CREATE DATABASE hospital_management;
```

The central database must contain the tables expected by the
application, including hospital registration and central
patient/account/mapping tables. A complete central-database SQL dump is
not included in this archive, so use the matching schema from your
development environment or prepare/import it before testing.

### 4. Configure database access

Edit:

``` text
config/database.php
```

Set the correct host, database username, password and central database
name. Do not commit real credentials.

### 5. Create the hospital operational schema

The project includes:

``` text
database/hospital_schema.sql
```

The hospital registration/database-provisioning flow is designed to
create a hospital-specific database named `hospital_<application_no>`
and execute the hospital schema. You can also import the schema manually
into a test hospital database when preparing a development environment.

### 6. Configure email delivery

Set up the SMTP credentials used by the PHPMailer email/OTP flows. Use
an app password or a dedicated SMTP credential where supported. Keep
credentials outside version control.

### 7. Configure AI and external services

Configure the API credentials and endpoint settings for the AI chat,
vision analysis and Geoapify integrations. Never place private API keys
in public source control.

### 8. Run the application

Start Apache and MySQL from XAMPP, then open:

``` text
http://localhost/Hospital_Management_System/
```

The exact route for each portal depends on the page structure:

``` text
Hospital admin: /auth/login.php
Patient portal: /patient_portal/auth/login.php
Mobile web:     /mobile/
```

### 9. Test the main workflows

-   Register a test hospital and verify the OTP flow.
-   Confirm hospital database provisioning.
-   Sign in as a hospital administrator.
-   Add a department, doctor, staff member and service.
-   Register/sign in as a patient.
-   Search/select a hospital and book an appointment.
-   Check the appointment in the patient/admin areas.
-   Test the AI assistant with a non-urgent general-information prompt.
-   Test image analysis only with appropriate, non-sensitive test
    material and review the output critically.

------------------------------------------------------------------------

## 🔐 Configuration & Security

Before publishing or deploying this repository:

-   🔑 **Rotate every API key that has ever been committed or shared in
    the ZIP/repository.** Treat exposed keys as compromised.
-   Move database passwords, SMTP credentials and AI/Geoapify API keys
    into environment variables or a private configuration file excluded
    from Git.
-   Add `.env`, private config files, logs, backups and user-uploaded
    documents to `.gitignore`.
-   Do not commit real patient records, identity documents, medical
    images, invoices or personal information.
-   Use HTTPS in production.
-   Keep PHP, dependencies and server packages updated.
-   Restrict upload size and MIME types; do not trust file extensions
    alone.
-   Protect state-changing requests with CSRF validation and validate
    authorization on the server.
-   Use prepared statements for database operations.
-   Apply role-based access checks to hospital administration and
    patient data.
-   Configure safe error logging; do not display database/API errors to
    end users.
-   Back up databases securely and test restore procedures.
-   Review access permissions for uploaded files and generated reports.

### Suggested `.gitignore`

``` gitignore
# Private configuration and secrets
.env
.env.*
config/private.php
includes/private*.php

# Logs and temporary files
*.log
tmp/
temp/

# Local database dumps and backups
*.sql.gz
*.bak
backups/

# User-uploaded or sensitive files
uploads/*
!uploads/.gitkeep
admin/uploads/*
!admin/uploads/.gitkeep
patient_portal/uploads/*
!patient_portal/uploads/.gitkeep

# Local/editor files
.vscode/
.idea/
.DS_Store
Thumbs.db
```

Review these ignore rules against your deployment workflow before using
them; do not accidentally remove files required by your application.

------------------------------------------------------------------------

## 🧪 Example Workflows

### Example 1 --- Hospital registration

``` text
Hospital administrator
        │
        ▼
Fill hospital registration form
        │
        ▼
Receive and verify email OTP
        │
        ▼
Generate application number
        │
        ▼
Create hospital_<application_no> database
        │
        ▼
Insert hospital registration in central database
        │
        ▼
Sign in to hospital admin panel
```

### Example 2 --- Patient appointment booking

``` text
Patient login
    → Search/select hospital
    → Select department
    → Select doctor
    → Select date
    → Select available time
    → Confirm appointment
    → View appointment in My Appointments
```

### Example 3 --- Doctor and service setup

``` text
Create department
    → Add doctor to department
    → Add hospital service to department
    → Map doctor to the service in doctor_services
    → Configure doctor availability
    → Use the configured data in appointment scheduling
```

### Example 4 --- AI assistant

``` text
Authenticated patient
    → Open AI assistant
    → Start/select conversation
    → Ask a general health-information question
    → Receive AI-generated response
    → Continue or clear conversation
```

### Example 5 --- Medical image analysis

``` text
Authenticated patient
    → Open image analysis
    → Select JPG / PNG / WEBP image
    → Server validates upload and CSRF token
    → Vision model processes the image
    → Patient reviews the generated explanation
    → Patient discusses findings with a clinician
```

------------------------------------------------------------------------

## 🖼️ Screenshots

Add screenshots of your own running application to a folder such as
`docs/screenshots/`, then replace the examples below with the correct
image paths.

``` markdown
![Hospital Admin Dashboard](docs/screenshots/admin-dashboard.png)
![Appointment Management](docs/screenshots/appointments.png)
![Patient Dashboard](docs/screenshots/patient-dashboard.png)
![AI Healthcare Assistant](docs/screenshots/ai-assistant.png)
![AI Medical Image Analysis](docs/screenshots/medical-image-analysis.png)
![Mobile Application](docs/screenshots/mobile-app.png)
```

Suggested screenshot set:

  Screenshot               What it should show
  ------------------------ -----------------------------------------
  Admin dashboard          Hospital overview and charts
  Doctor management        Doctor list/profile form
  Appointment management   Appointment table and booking form
  Patient portal           Patient dashboard
  AI assistant             Chat conversation interface
  Image analysis           Upload and generated analysis interface
  Mobile app               Android/mobile patient experience

------------------------------------------------------------------------

## 🛣️ Project Scope & Notes

This README describes features and architecture found in the supplied
project archive and its project documentation. Some modules are
described in the project notes as basic operational listings or
workflows. Their presence does not imply that every possible hospital
workflow is fully automated.

In particular:

-   Payment records are manual; no payment gateway/API is documented as
    implemented.
-   The supplied archive contains the hospital operational SQL schema,
    but not a complete central database SQL dump.
-   AI responses and image analysis are model-generated and must be
    clinically reviewed.
-   Production deployment requires secure credentials, HTTPS, access
    controls, backups and privacy/compliance review.

------------------------------------------------------------------------

## 🤝 Contributing

Contributions, bug reports and practical improvements are welcome.

1.  Fork the repository.
2.  Create a feature branch.
3.  Keep changes focused and avoid committing credentials or patient
    data.
4.  Test the affected workflow locally.
5.  Submit a pull request describing the change and test results.

For bug reports, include:

-   The module/page affected.
-   Steps to reproduce.
-   Expected behaviour.
-   Actual behaviour.
-   Sanitized error messages or screenshots.

------------------------------------------------------------------------

## ⚠️ Medical Disclaimer

**Care Your Health is a software project, not a medical device or a
substitute for professional medical care.**

The AI chatbot and AI image-analysis functionality may produce
inaccurate, incomplete or misleading output. They must not be used as
the sole basis for diagnosis, treatment, medication, triage or emergency
decisions. Users should consult qualified healthcare professionals. For
urgent or emergency symptoms, contact local emergency services or seek
immediate medical attention.

Do not upload another person's medical images or records without
appropriate permission and a lawful basis.

------------------------------------------------------------------------

## 📄 License

No project-specific open-source license file was identified in the
supplied archive. Until a license is added, do not assume that others
have permission to reuse, modify, distribute or commercially exploit
this code.

To make the repository open source, add a license file (for example,
MIT) only after deciding the permissions and obligations you want to
grant.

------------------------------------------------------------------------

::: {align="center"}
### 💙 Care Your Health

**Connecting hospitals. Supporting patients. Making healthcare more
accessible.**

*Built with PHP, MySQL, JavaScript and AI integrations.*
:::
