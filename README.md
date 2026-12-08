# CareReady
*Your health, in one place.*

## Project Overview

CareReady is a patient-centered SMART on FHIR application developed as part of the HL7 Break the Code credential project.

The purpose of CareReady is to help patients better understand, review, consolidate and share their medical information before attending a healthcare appointment.

Patients often receive care from different healthcare organizations, and their medical records may not always be complete or available in one electronic health record (EHR) system. CareReady aims to address this problem by allowing patients to review their electronic records, incorporate additional information from outside medical documents, identify possible discrepancies and share a consolidated health summary with their healthcare providers.

## Launch the Application

**Live application:** https://aura-bu.github.io/CareReady/

**GitHub repository:** https://github.com/Aura-BU/CareReady

The application connects to a SMART on FHIR sandbox using synthetic patient data. No local installation is required.

## Target Users

- Patients receiving care from multiple healthcare organizations.
- Patients preparing for medical appointments.
- Patients who have additional medical documents that may not be available in their current EHR.
- Patients who want to take a more active role in managing their health information.

## Main Features

### 1. Electronic Health Record Review

CareReady retrieves patient information from a FHIR server, including:

- Patient demographics
- Allergies
- Medications
- Medical conditions
- Immunizations
- Laboratory results and observations

Patients can review each section, mark it as reviewed or flag information that they would like to discuss with their healthcare provider. Patients can also add discussion notes.

### 2. Import and Compare Additional Medical Records

Patients can upload additional medical documents and extract text from them.

The application compares the extracted information with the electronic records to identify:

- Possible duplicate records
- Additional information not found in the electronic records
- Potential discrepancies that may require further review

The application also compares available patient identifiers, including name and date of birth, to help prevent the integration of records belonging to a different patient.

Patients can review the extracted information and select which items they want to include in their personal health summary.

### 3. Create and Share a Consolidated Health Summary

CareReady allows patients to create a personal health summary containing electronic health records, selected information from uploaded documents and discussion notes.

Before sharing, patients can review the prepared FHIR Bundle and verify which additional information will be included.

After providing consent, patients can generate a SMART Health Link and QR code that can be opened using a compatible external viewer.

Electronic records and patient-reported information are labeled separately. Patient-reported information is not considered clinician verified and does not automatically replace existing electronic records.

## How to Use CareReady

1. Open the live application.
2. Sign in through the SMART on FHIR sandbox.
3. Review the electronic health records.
4. Mark sections as reviewed or flag information for discussion.
5. Upload an additional synthetic medical document, if available.
6. Extract the text and review patient identity information.
7. Compare the uploaded information with the electronic records.
8. Select additional information to include.
9. Create a personal health summary.
10. Verify the information included in the prepared FHIR Bundle.
11. Provide consent to share the information.
12. Generate a SMART Health Link and QR code.
13. Open the link using the external health summary viewer.

## FHIR Resources

| FHIR Resource | Purpose |
|---|---|
| Patient | Patient demographics and identification |
| AllergyIntolerance | Allergy information |
| MedicationRequest | Electronic medication records |
| MedicationStatement | Patient-reported medication information |
| Condition | Medical conditions |
| Immunization | Immunization history |
| Observation | Laboratory results and clinical observations |
| Composition | Organization of the patient health summary |
| Bundle | Collection of FHIR resources for sharing |
| DocumentReference | Supporting patient-reported information and discussion notes |

## SMART Health Link Workflow

The application follows five main steps to share health information:

1. Retrieve patient information from the FHIR server.
2. Organize the electronic records and selected patient-reported information into a FHIR document Bundle based on the International Patient Summary (IPS).
3. Encrypt the prepared Bundle.
4. Upload the encrypted information to a SMART Health Link hosting service.
5. Generate a SMART Health Link and QR code that allow a compatible viewer to retrieve, decrypt and display the health summary.

## Patient Safety and Privacy

CareReady incorporates several features to support patient safety and privacy:

- Patient identity matching before integrating uploaded records.
- Patient review of extracted information.
- Identification of possible duplicates and discrepancies.
- Separation of electronic and patient-reported information.
- Patient verification and consent before sharing.
- Encryption of the shareable health summary.
- Preservation of the original electronic records.

CareReady does not modify the source EHR or automatically make clinical decisions.

This application is an educational prototype that uses synthetic patient data and a public demonstration hosting service. It should not be used to upload, process or share real patient information.

Anyone with access to the generated SMART Health Link may be able to access the shared summary.

## Testing

The application was tested using synthetic patient records.

Testing included electronic record retrieval, document extraction, record comparison, selection of additional information, discussion notes, consolidated summary generation and SMART Health Link sharing.

The consolidated health summary was successfully displayed in an external viewer, including the electronic records, patient-reported allergy information, a potential medication dosage discrepancy and patient discussion notes.

## Limitations

- The application is an educational prototype and has not been clinically validated.
- Document extraction may be incomplete or inaccurate.
- Patient identity matching is based on available information and may not identify every mismatch.
- Record comparison uses basic matching rules and does not perform clinical reconciliation.
- Patient-reported information requires further review by a healthcare provider.
- The application does not write information back to the source EHR.
- Formal FHIR and IPS conformance testing has not been completed.
- Compatibility with other SMART Health Link viewers has not been established.

## Future Improvements

Future development could include improved document recognition, standardized clinical terminology, more advanced patient matching, integration with multiple healthcare organizations and a secure workflow for healthcare providers to review and reconcile patient-reported information.

## Technologies Used

- HTML, CSS and JavaScript
- SMART on FHIR
- HL7 FHIR R4
- International Patient Summary (IPS)
- SMART Health Links
- PDF.js
- Tesseract.js
- GitHub Pages

## Acknowledgments

This application was developed using the SMART-App starter project provided as part of the HL7 Break the Code credential program.

Original starter repository: https://github.com/samoanGuy7/Smart-App

AI-assisted tools were used to support application development, troubleshooting and documentation. I selected the application features and design, identified usability issues, made decisions about functionality, reviewed the implementation and tested the application using synthetic patient data.
