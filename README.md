# FastAPI Doctor and Patient Management API

## Overview
This project is a REST API built with FastAPI to manage Doctors and Patients. It demonstrates modular design, data validation using Pydantic, and basic API development.

## Tech Stack
- Python 3.9+
- FastAPI
- Pydantic
- Uvicorn

## Project Structure
fastapi_doctor_patient/
- main.py (API routes)
- models.py (data validation)
- database.py (in-memory storage)
- README.md

## Setup

1. Create virtual environment  
   python -m venv venv  

2. Activate environment  
   Windows: venv\Scripts\activate  
   Mac/Linux: source venv/bin/activate  

3. Install dependencies  
   pip install fastapi uvicorn  

4. Run server  
   uvicorn main:app --reload  

5. Open API docs  
   http://127.0.0.1:8000/docs  

## API Endpoints

Doctors  
- POST /doctors  
- GET /doctors  
- GET /doctors/{doctor_id}  

Patients  
- POST /patients  
- GET /patients  

## Validation
- Email must be valid  
- Age must be greater than 0  

## Sample Request

POST /doctors
{
  "name": "Dr. Rao",
  "specialization": "Cardiology",
  "email": "rao@example.com"
}

POST /patients
{
  "name": "Shiny",
  "age": 25,
  "phone": "9876543210"
}

## Notes
- Uses in-memory storage (data resets on restart)  
- No update/delete APIs  
- No authentication implemented  