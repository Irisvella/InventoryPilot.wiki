

## Overall Architecture Design:
latest update: January 12th 2025
The diagram illustrates the structure of the system, breaking it into key components and detailing their interactions to ensure smooth functionality.

### Key Element:
Client:
* The user-facing layer, consisting of browser or mobile app interfaces.
* Handles user interactions such as requests for data or actions like form submissions.
* Secure communication is facilitated via HTTPS.

Frontend (React):
* Developed with React and javascript , styled using TailwindCSS.
* Acts as the intermediary between the user and the backend through REST API calls.
* Used Axios for streamlined error management and configuration of HTTP requests.

Backend (Django REST Framework):
* Business logic using Django and the Django REST Framework.
* Manages API requests, validates data, and interacts with the database via Django ORM.
* Additional responsibilities include user authentication, logging, and managing external service integrations.

Database Layer:
* Built on PostgreSQL and hosted on Supabase.
* Ensures secure data storage, real-time updates, and provides mechanisms for data backup and recovery.

### Data Flow:
* Users interact with the Client to send requests or retrieve information.
* The Frontend forwards these requests to the Backend via API calls.
* The Backend processes these requests, interacts with the Database, and responds with the required data.

![Arch Diag (1)](https://github.com/user-attachments/assets/00e95157-cbd3-466b-95a4-2e6d1d9662f0)

## Domain Model Diagram
latest update: January 9th 2025
![final_hq_hq](https://github.com/user-attachments/assets/7407db5f-54f9-4c6f-917d-2c11f985f0d8)

## ERD Diagram
latest update: December 28th 2024
![Warehouse ERD](https://github.com/user-attachments/assets/8d655314-7b6b-473c-8979-f9c93b96f35b)


