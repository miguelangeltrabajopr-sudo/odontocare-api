# OdontoCare API

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-REST_API-black?logo=flask&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-07405E?logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/ORM-SQLAlchemy-red)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

OdontoCare API is a backend REST API built with **Python**, **Flask**, **SQLAlchemy**, **SQLite** and **JWT authentication**.

The project simulates the backend system of a dental clinic network, allowing authenticated users to manage **patients**, **doctors**, **clinics** and **appointments** through JSON-based endpoints.

This project was developed as part of a **Python C1 final project**, focusing on REST API development, authentication, database persistence, modular architecture and Docker-based deployment.

---

## Main Features

- JWT-based authentication.
- User registration and login.
- CRUD operations for patients.
- CRUD operations for doctors.
- CRUD operations for clinics.
- CRUD operations for appointments.
- Appointment validation to avoid doctor scheduling conflicts.
- Modular Flask structure using Blueprints.
- SQLite database managed with SQLAlchemy.
- External Python client using `requests`.
- Initial CSV data loading script.
- Docker-ready configuration.

---

## Tech Stack

| Area | Technology |
|---|---|
| Language | Python |
| Backend Framework | Flask |
| ORM | SQLAlchemy |
| Authentication | Flask-JWT-Extended |
| Database | SQLite |
| External Client | Requests |
| Containerization | Docker |

---

## Project Architecture

```text
Client / External Script
        |
        v
Flask REST API
        |
        +-- Auth Blueprint
        |     +-- Register
        |     +-- Login
        |
        +-- Admin Blueprint
        |     +-- Patients CRUD
        |     +-- Doctors CRUD
        |     +-- Clinics CRUD
        |     +-- Appointments CRUD
        |
        v
SQLAlchemy ORM
        |
        v
SQLite Database
```

---

## Project Structure

```text
odontocare-api/
│
├── odontocare/
│   ├── app.py                  # Main Flask application
│   ├── extensions.py           # SQLAlchemy and JWT extensions
│   ├── cliente.py              # External API client example
│   │
│   ├── auth_bp/
│   │   ├── __init__.py
│   │   └── routes.py           # Authentication routes
│   │
│   ├── admin_bp/
│   │   ├── __init__.py
│   │   └── routes.py           # Admin, CRUD and appointment routes
│   │
│   ├── citas_bp/
│   │   └── __init__.py
│   │
│   ├── models/
│   │   ├── user.py
│   │   ├── patient.py
│   │   ├── doctor.py
│   │   ├── centro.py
│   │   └── cita.py
│   │
│   ├── config/
│   │   └── __init__.py
│   │
│   └── utils/
│       └── __init__.py
│
├── carga_inicial.py            # CSV data loading and API test script
├── datos.csv                   # Initial sample data
├── requirements.txt            # Project dependencies
├── Dockerfile                  # Docker image configuration
├── README.md
└── .gitignore
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/miguelangeldealba/odontocare-api.git
cd odontocare-api
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

Windows:

```bash
venv\Scripts\activate
```

macOS / Linux:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the API

```bash
python odontocare/app.py
```

The API will be available at:

```text
http://127.0.0.1:5000
```

---

## Docker Usage

### Build the image

```bash
docker build -t odontocare-api .
```

### Run the container

```bash
docker run -p 5000:5000 odontocare-api
```

The API will be available at:

```text
http://127.0.0.1:5000
```

---

## Authentication

Most administrative endpoints require a JWT token.

### Register a user

```http
POST /register
```

Example request:

```json
{
  "username": "admin",
  "password": "admin"
}
```

### Login

```http
POST /login
```

Example request:

```json
{
  "username": "admin",
  "password": "admin"
}
```

Example response:

```json
{
  "token": "jwt_access_token"
}
```

Use the token in protected endpoints:

```http
Authorization: Bearer jwt_access_token
```

---

## API Endpoints

### General

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| GET | `/` | No | API health check |

### Authentication

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/register` | No | Register a new user |
| POST | `/login` | No | Login and obtain JWT token |

### Users

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/admin/usuario` | Yes | Create a new user |

### Patients

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/admin/pacientes` | Yes | Create a patient |
| GET | `/admin/pacientes` | Yes | List all patients |
| GET | `/admin/pacientes/<id>` | Yes | Get patient by ID |
| PUT | `/admin/pacientes/<id>` | Yes | Update patient |
| DELETE | `/admin/pacientes/<id>` | Yes | Delete patient |

Example request:

```json
{
  "nombre": "Juan Pérez",
  "telefono": "666111222",
  "estado": "ACTIVO"
}
```

### Doctors

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/admin/doctores` | Yes | Create a doctor |
| GET | `/admin/doctores` | Yes | List all doctors |
| GET | `/admin/doctores/<id>` | Yes | Get doctor by ID |
| PUT | `/admin/doctores/<id>` | Yes | Update doctor |
| DELETE | `/admin/doctores/<id>` | Yes | Delete doctor |

Example request:

```json
{
  "nombre": "Carlos García",
  "especialidad": "Ortodoncia"
}
```

### Clinics

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/admin/centros` | Yes | Create a clinic |
| GET | `/admin/centros` | Yes | List all clinics |
| GET | `/admin/centros/<id>` | Yes | Get clinic by ID |
| PUT | `/admin/centros/<id>` | Yes | Update clinic |
| DELETE | `/admin/centros/<id>` | Yes | Delete clinic |

Example request:

```json
{
  "nombre": "Clínica Central",
  "direccion": "Calle Mayor 12"
}
```

### Appointments

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/admin/citas` | Yes | Create an appointment |
| GET | `/admin/citas` | Yes | List all appointments |
| GET | `/admin/citas/<id>` | Yes | Get appointment by ID |
| PUT | `/admin/citas/<id>` | Yes | Update appointment |
| DELETE | `/admin/citas/<id>` | Yes | Delete appointment |

Example request:

```json
{
  "paciente_id": 1,
  "doctor_id": 1,
  "centro_id": 1,
  "fecha": "2025-06-15",
  "motivo": "Limpieza dental",
  "estado": "PENDIENTE"
}
```

---

## Usage Examples

### Register a user

```bash
curl -X POST http://127.0.0.1:5000/register \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'
```

### Login

```bash
curl -X POST http://127.0.0.1:5000/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'
```

### Create a patient

```bash
curl -X POST http://127.0.0.1:5000/admin/pacientes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"nombre":"Juan Pérez","telefono":"666111222","estado":"ACTIVO"}'
```

### Create a doctor

```bash
curl -X POST http://127.0.0.1:5000/admin/doctores \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"nombre":"Carlos García","especialidad":"Ortodoncia"}'
```

### Create a clinic

```bash
curl -X POST http://127.0.0.1:5000/admin/centros \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"nombre":"Clínica Central","direccion":"Calle Mayor 12"}'
```

### Create an appointment

```bash
curl -X POST http://127.0.0.1:5000/admin/citas \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"paciente_id":1,"doctor_id":1,"centro_id":1,"fecha":"2025-06-15","motivo":"Limpieza dental","estado":"PENDIENTE"}'
```

---

## External Client Script

The project includes an external Python client script:

```bash
python odontocare/cliente.py
```

The client script demonstrates:

- Login request.
- JWT token extraction.
- Authenticated API request.
- Consumption of protected endpoints using `requests`.

---

## Initial Data Loading

The project includes a CSV loading script:

```bash
python carga_inicial.py
```

This script performs:

1. Login.
2. CSV reading from `datos.csv`.
3. Creation of patients.
4. Creation of doctors.
5. Creation of clinics.
6. Creation of a sample appointment.
7. Listing of appointments.

---

## Sample Data

The `datos.csv` file includes sample records for:

- Patients.
- Doctors.
- Clinics.

Example:

```csv
tipo,nombre,telefono,estado,especialidad,direccion
paciente,Juan Perez,666111222,ACTIVO,,
doctor,Carlos Garcia,,,Ortodoncia,
centro,Clinica Central,,,,Calle Mayor 12
```

---

## Screenshots

Recommended screenshots to add:

- API running in terminal.
- Successful `/login` request.
- Protected request using JWT.
- Patient creation response.
- Appointment creation response.
- Docker container running.

Suggested folder:

```text
docs/screenshots/
```

Example usage in README:

```md
![Login request](docs/screenshots/login.png)
```

---

## Project Status

Current version: **v1.0.0**

Implemented:

- Authentication.
- JWT protection.
- CRUD for patients.
- CRUD for doctors.
- CRUD for clinics.
- CRUD for appointments.
- SQLite persistence.
- Dockerfile.
- External client script.
- Initial CSV data loading.

---

## Security Notes

This project uses JWT authentication to protect administrative routes.

For educational purposes, the current implementation should be improved before production use. Recommended security improvements include:

- Password hashing.
- Environment variables for secret keys.
- Stronger request validation.
- Role-based authorization.
- Improved error handling.

---

## What I Learned

Through this project, I practiced:

- Building REST APIs with Flask.
- Structuring projects with Blueprints.
- Managing database models with SQLAlchemy.
- Implementing JWT authentication.
- Creating protected endpoints.
- Working with external Python clients.
- Loading data from CSV files.
- Preparing a backend project for Docker.

---

## Future Improvements

- Password hashing.
- Role-based authorization.
- Request validation.
- Improved error handling.
- Unit and integration tests.
- Swagger / OpenAPI documentation.
- Docker Compose support.
- Dedicated appointment blueprint.
- Pagination and filtering.
- Environment-based configuration.

---

## Author

**Miguel Ángel de Alba y Pérez**

- GitHub: [miguelangeldealba](https://github.com/miguelangeldealba)
- LinkedIn: [Miguel Ángel de Alba](https://www.linkedin.com/in/miguel-angel-de-alba-y-p%C3%A9rez)

---

## License

This project is licensed under the MIT License.
