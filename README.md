# Automated Village Rental & Visitor Management System

## Overview
This project is an automated management system designed for a village compound to track apartment rentals, manage visitor access, and maintain security. It allows apartment owners to register their renters via a bilingual (English/Arabic) WhatsApp chatbot. The system validates the renter's National ID using Optical Character Recognition (OCR), securely stores the data in Google Sheets/Drive, and provides the Village Manager with an automated Daily Report for gate security and a live analytics dashboard.

## System Architecture & Tech Stack

The system is broken down into four main components: Interface, Backend, Database/Storage, and Analytics.

*   **Backend & Hosting:**
    *   **Python:** The core logic of the chatbot and API integrations.
    *   **Railway:** Cloud hosting platform used to deploy and run the Python backend 24/7.
*   **User Interface (Chatbot):**
    *   **Meta WhatsApp Cloud API:** The official Meta API to send and receive WhatsApp messages securely.
*   **Data Validation:**
    *   **Google Cloud Vision API:** Used for OCR to read the Arabic names and 14-digit numbers from the uploaded National ID images to ensure they match the user's text input.
*   **Storage & Database:**
    *   **Google Sheets API:** Acts as the primary database. Stores owner credentials, renter records, and generates the "Daily Report".
    *   **Google Drive API:** Securely stores the uploaded front and back images of the National IDs, linked to the respective renter's record.
*   **Manager Dashboard:**
    *   **Looker Studio:** A visual analytics dashboard connected directly to the Google Sheets database to track occupancy and statistics in real-time.

## User Roles

1.  **Village Manager:** Oversees the system. Manages the authentication sheet (Apartment numbers and passwords), prints the "Daily Report" for security, and views the Looker Studio dashboard.
2.  **Apartment Owners:** Interact with the WhatsApp bot to authenticate and sequentially register their renters.
3.  **Gate Security:** Receives the printed "Daily Report" to verify arrivals, block expired stays, and trigger damage inspections.
4.  **Renters:** The subjects of the system whose data (Name, Phone, ID, Dates) is registered by the owners.

## Core Features & Workflows

### 1. Bilingual Authentication
*   The owner sends a message to the WhatsApp bot and selects their preferred language (English or Arabic).
*   The bot requests the Apartment Number and Password.
*   The Python backend checks these credentials against a secure "Authentication" tab in Google Sheets. If the password is correct and the account is active, access is granted.

### 2. Sequential Renter Registration
*   The authenticated owner is prompted to enter renter details one by one.
*   Data collected per renter: Full Name, Phone Number, Arrival Date, Departure Date, ID Front Image, and ID Back Image.
*   After one renter is successfully registered, the bot asks if the owner wants to register another renter for the same apartment.

### 3. Strict Automated ID Validation (OCR)
*   When the ID images are uploaded, the Google Cloud Vision API scans the images.
*   The system compares the extracted Name and 14-digit ID number against the text the owner typed.
*   **Mismatch Protocol:** If the data does not match, or the image is illegible, the registration is strictly rejected, and the owner is forced to re-enter the correct details.

### 4. Data Storage & Security Output
*   **Drive:** Validated ID images are saved to Google Drive.
*   **Sheets:** Renter data and image links are appended to the main database sheet.
*   **Daily Report:** A specific Google Sheet tab automatically filters and formats the day's arrivals and departures (Name, Apartment, Phone, Dates). The manager prints this text-only sheet daily for the gate security guards.

## Development & Deployment Phases

1.  **Environment Setup:** Configure Railway project, initialize GitHub repository, and set up environment variables for API keys.
2.  **Google Cloud Setup:** Generate Service Account credentials for Google Sheets, Google Drive, and Google Cloud Vision APIs.
3.  **Meta API Setup:** Create a Meta Developer App, configure the WhatsApp Cloud API, and set up Webhooks to receive messages.
4.  **Bot Logic Development:** Write the Python script to handle the conversational state machine (login -> language selection -> data collection -> OCR validation -> database entry).
5.  **Dashboard Creation:** Connect the final Google Sheet to Looker Studio and build the visualization charts.
