## Architectural Diagram
⏰ latest update: January 12th 2025 <br>
The diagram illustrates the structure of the system, breaking it into key components and detailing their interactions to ensure smooth functionality.

### Key elements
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

### Data Flow
* Users visit any of the website's URLs using their device (computer, tablet, mobile, etc.)
* The frontend (Reactjs + other libraries), which is run on nodejs, manages the routing and to the dynamic html pages.
* When necessary, The frontend forwards requests to the backend using the Django REST framework. This happens when the frontend requires dynamic information or services provided by the backend such as login and database access.
* The Django backend contains views, models, and templates to provide services to clients. <ins>**Note:**</ins> our application does not use Django templates because the html files are served by Reactjs.
* The backend fetches from and writes data to the PostgreSQL database hosted on Supabase.


![Arch Diag (1)](https://github.com/user-attachments/assets/00e95157-cbd3-466b-95a4-2e6d1d9662f0)

## Domain Model Diagram <br>
⏰ latest update: January 26th 2025 <br>
The domain model diagram represents the concepts/entities in our system and the relationships between them. It defines how we should model our system using code by defining attributes for entities, multiplicities in relationships, access authorization and part-whole relationships. Among other entities, our system tracks Users, Orders, Inventory, and Picklists (Inventory and Manufacturing). Some of the most important features of the diagram are described below.
* **Order_Parts**: This association class relates orders to the parts contained in them.
* **User**: This class defines the superclass for users of our system, this class is then extended to include Admin, Manager, Staff, and QA user types.
* **Orders, Inventory, and Reports**: These classes serve as catalogs or aggregates for their relevant concept. This model the persistent nature of data in our system.

![final_hq_hq](https://github.com/user-attachments/assets/7407db5f-54f9-4c6f-917d-2c11f985f0d8)

## ERD Diagram
⏰ latest update: April 9, 2025

![Warehouse ERD (2)](https://github.com/user-attachments/assets/09d11a3e-30fa-48ed-8893-c6164b956f82)

***


