# CareReady — Patient Health Passport

Developed for the HL7 Break the Code 2026 program.

## Project Overview

CareReady is a patient-facing application that allows patients to retrieve, review and share their medical information in one place using SMART on FHIR.

One of the challenges in healthcare is that not all healthcare organizations use the same electronic health record (EHR) system, and some may not use an electronic system at all. Patients who receive care from different organizations may have to provide the same medical information repeatedly. Some patients may also have medical information in paper records that is not available in their current EHR. This can lead to incomplete medical records and potential patient safety concerns.

I developed CareReady with the goal of allowing patients to be more involved in reviewing their own medical information, identifying missing or incorrect information, and preparing for their next healthcare visit.

## Target Users

The application is designed for patients who receive care from multiple healthcare organizations or are preparing for a medical appointment, procedure or hospital admission.

## Main Features

### 1. Review Electronic Health Records

The application retrieves patient information from the FHIR sandbox and displays it in a more patient-friendly format.

Patients can:

- View their medical conditions, allergies, medications, immunizations and test results.
- Mark each section as reviewed or flagged it for discussion.
- Flag information that may be missing, incorrect or outdated.
- Add notes about information they would like to discuss with their healthcare provider.
- Track their review progress.

### 2. Import Additional Medical Records

Not all medical information is available electronically. This feature allows patients to upload additional medical documents and compare the information with their existing electronic records.

Patients can:

- Upload a medical document.
- Extract and review the information from the document.
- Correct any errors in the extracted text.
- Identify possible duplicate information.
- Identify information that may be missing from their electronic records.
- Select additional information to include in their personal summary.

The purpose of this feature is not to replace clinical verification but to help patients identify information that may need further discussion with their healthcare provider.

### 3. Create and Share a Health Summary

Patients can create a personal health summary that includes their electronic records, selected information from uploaded documents and discussion notes.

The application also allows patients to generate a SMART Health Link and QR code to share their original electronic health summary with a compatible application.

The imported information and patient notes are kept separate from the original electronic records.

## How to Use CareReady

Application link: https://aura-bu.github.io/CareReady/

1. Open the application using an updated web browser.
2. Click Sign in.
3. Select a test patient from the FHIR sandbox.
4. Approve the requested permissions.
5. Review the patient's medical information.
6. Mark each section as reviewed or flag it for discussion.
7. Upload a fictional medical document and confirm that it belongs to the selected patient.
8. Extract the text and review the information for accuracy.
9. Compare the information with the existing electronic records.
10. Select the information to include in the personal summary.
11. Click Create personal summary.
12. Click Create health link to generate a SMART Health Link and QR code.
13. Open the generated link to view the International Patient Summary in a compatible viewer.

## FHIR Resources Used

### Resources Retrieved

**Patient:** Patient demographics
**Condition:** Medical conditions
**AllergyIntolerance:** Allergies and intolerances
**MedicationRequest:** Medication information
**Immunization:** Vaccination history
**Observation:** Test results and clinical observations

### Resources Used to Create the Summary
**Composition:** Organization of the patient summary
**Bundle:** Collection of resources for the patient summary

## How the SMART Health Link Works

When the patient selects Create health link, the application performs the following steps:

1. Retrieves patient information from the FHIR sandbox.
2. Organizes the information into an International Patient Summary (IPS).
3. Encrypts the patient summary to protect the information.
4. Uploads the encrypted summary to a demonstration hosting service.
5. Generates a SMART Health Link and QR code.

A compatible application can use the link to retrieve, decrypt and display the patient summary.

## Technologies Used

- HTML, CSS and JavaScript
- SMART on FHIR
- HL7 FHIR
- International Patient Summary (IPS)
- SMART Health Links
- PDF.js
- GitHub Pages

## Privacy and Security

CareReady is a read-only application. Patients can review and add personal notes, but the application does not make any changes to the original EHR.

The information from uploaded documents and patient notes is kept separate from the electronic health summary and is not included in the SMART Health Link.

Since this application uses a public demonstration server, anyone who has access to the generated link may be able to view the shared information.

This application is developed for educational purposes only. No real patient information should be used.

## Limitations

Although CareReady can help patients identify possible duplicate or missing information, there are some limitations to the application.

- The accuracy of text extraction depends on the quality of the uploaded document.
- Some features may not work properly on older web browsers.
- The application uses basic text comparison and may not recognize different medical terms that refer to the same condition or medication.
- The application may not fully recognize medication status, resolved conditions or differences in dates.
- The information retrieved from the FHIR sandbox may not represent the patient's complete medical history.
- Information confirmed by the patient still requires verification by a healthcare provider.

The application is not intended to replace clinical judgment or medication reconciliation performed by healthcare professionals.

## Future Improvements

In the future, I would like to improve the application by:

- Improving the accuracy of medical document extraction.
- Using standardized medical terminology to better identify duplicate information.
- Improving the comparison of medication status, clinical conditions and historical records.
- Allowing patients to share additional medical information in a standardized FHIR format.
- Improving privacy and security features for use outside of the educational environment.

## Conclusion

The goal of CareReady is to improve patient access to medical information and encourage patients to be more involved in their own care. By bringing electronic and paper-based medical information together, the application may help patients identify missing information, improve communication with their healthcare providers and reduce the burden of providing the same medical history repeatedly.

## Acknowledgments

This application was developed using the SMART-App starter repository provided by the HL7 Break the Code program.

AI-assisted tools were used to support application development, troubleshooting and documentation. I selected the application features and design, identified usability issues, made decisions about functionality, reviewed the implementation and tested the functionality using synthetic patient data. 

Original repository: https://github.com/samoanGuy7/Smart-App
